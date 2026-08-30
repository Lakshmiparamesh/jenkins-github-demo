
---

## 1. Create the Script and Push to GitHub

### Install Git on EC2 (if not already installed)
```bash
sudo yum install -y git
git --version
```

### Configure Git identity
```bash
git config --global user.name "Lakshmi"
git config --global user.email "your-email@example.com"
```

### Create the script
```bash
mkdir jenkins-github-demo && cd jenkins-github-demo
cat >> build.sh
```
Paste the script content, then press **Ctrl+D** to save:
```bash
#!/bin/bash
echo "Build started at $(date)"
echo "Hello from Jenkins CI/CD pipeline"
echo "Build completed successfully"
```

### Push to GitHub
```bash
git init
git add build.sh
git commit -m "Add build script"
git branch -M main
git remote add origin https://github.com/Lakshmiparamesh/jenkins-github-demo.git
git push -u origin main
```

**Authentication note:** GitHub no longer accepts account passwords for git
operations over HTTPS. When prompted:
- Username: your GitHub username
- Password: a **Personal Access Token** (Settings → Developer settings →
  Personal access tokens → Tokens (classic) → Generate new token, scope: `repo`)


---

## 2. Install Required Jenkins Plugins

**Manage Jenkins → Plugins → Available plugins**, install:
- GitHub Integration Plugin (usually present by default)
- Email Extension Plugin (`email-ext`)

Restart Jenkins if prompted.

---

## 3. Connect Jenkins to GitHub

**Manage Jenkins → Credentials → System → Global credentials → Add Credentials**
- Kind: Username with password
- Username: GitHub username
- Password: the Personal Access Token
- ID: `github-creds`

---

## 4. Open Security Group for GitHub Webhook

GitHub's servers need to reach Jenkins over the internet to deliver webhook
events, so port 8080 needs to accept traffic beyond just your own IP.

EC2 → Security Group → Edit inbound rules → port 8080 rule → source: **Anywhere-IPv4** (`0.0.0.0/0`)

> Trade-off: this exposes the Jenkins UI to the whole internet, not just
> GitHub. Acceptable for a lab/portfolio project — keep Jenkins credentials
> strong. A more locked-down alternative is to scope the rule to GitHub's
> published webhook IP ranges (`https://api.github.com/meta` → `"hooks"`),
> though that list changes periodically.

---

## 5. Create the Jenkins Project

1. **New Item** → name (e.g. `github-auto-build`) → **Freestyle project** → OK
2. **Source Code Management** → Git
   - Repository URL: `https://github.com/Lakshmiparamesh/jenkins-github-demo.git`
   - Credentials: `github-creds`
   - Branch: `*/main`
3. **Build Triggers** → check **GitHub hook trigger for GITScm polling**
4. **Build Steps** → **Execute shell**:
   ```bash
   chmod +x build.sh
   ./build.sh
   ```
5. Save.

---

## 6. Set Up the GitHub Webhook

GitHub repo → **Settings → Webhooks → Add webhook**
- Payload URL: `http://<EC2-PUBLIC-IP>:8080/github-webhook/`
- Content type: `application/json`
- Trigger: Just the push event
- Active: checked

Confirm the initial ping shows a green checkmark under **Recent Deliveries**.

---

## 7. Configure Email Notifications

**Manage Jenkins → System → Extended E-mail Notification**
- SMTP server: e.g. `smtp.gmail.com`
- SMTP port: `465` (SSL) or `587` (TLS)
- Credentials: email address + an **app password** (Google Account → Security
  → App passwords — Gmail rejects plain account passwords for SMTP)
- Use SSL/TLS as appropriate
- Default Recipients: your email address

In the job: **Configure → Post-build Actions → Editable Email Notification**
- Recipients: your email
- Trigger: Always (or Success/Failure as preferred)
- Content, to include actual build output:
  ```
  Build: ${BUILD_NUMBER}
  Status: ${BUILD_STATUS}
  Console Output:
  ${BUILD_LOG, maxLines=100}
  ```

Test SMTP setup independently first via **Test configuration by sending test e-mail**
before troubleshooting the job itself — isolates SMTP issues from job/config issues.

---

## 8. Test End-to-End

```bash
echo "echo 'second commit test'" >> build.sh
git add build.sh
git commit -m "Test webhook trigger"
git push
```

Confirm:
1. A new build starts automatically on the Jenkins dashboard (no manual "Build Now")
2. Build completes successfully
3. Email arrives with the build output/console log

---