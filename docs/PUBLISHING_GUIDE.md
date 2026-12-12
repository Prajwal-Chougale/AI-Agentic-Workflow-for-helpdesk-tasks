# Publishing this repo to GitHub

## Option A – Browser only (no tools needed)
1. Sign in at **github.com** → **+** (top right) → **New repository**.
2. **Repository name:** `ALIA-Agentic-Workflow`
   **Description:** copy it from the section *Repo "About" text* below.
   Choose **Public**. Do **not** tick "Add a README", because this folder already has one.
3. Click **Create repository** → on the empty repo page click **uploading an existing file**.
4. Unzip `ALIA-Agentic-Workflow.zip` on your PC. Open the `ALIA-Agentic-Workflow` folder, select **everything inside it** (README.md, LICENSE, docs, screenshots, test-cases), and drag it onto the GitHub page.
   - `.gitignore` is a hidden file. On Windows, turn on File Explorer → View → **Hidden items** so you can drag it too, or create it later with **Add file → Create new file**.
5. Commit message: `Initial commit – ALIA agentic workflow showcase` → **Commit changes**.
6. Refresh the page. The README should show the architecture diagram and all screenshots.

## Option B – Git command line
```bash
cd ALIA-Agentic-Workflow
git init
git add .
git commit -m "Initial commit - ALIA agentic workflow showcase"
git branch -M main
git remote add origin https://github.com/<your-username>/ALIA-Agentic-Workflow.git
git push -u origin main
```
If Git asks you to sign in, use the browser sign-in window or a **Personal Access Token**. Don't use your password.

## After publishing
- Click the **gear icon next to "About"** on the repo page → paste the description and topics below → tick *Releases / Packages* off → Save.
- Profile → **Customize your pins** → pin `ALIA-Agentic-Workflow`.
- Replace `[your-linkedin-url]` and `[@your-username]` at the bottom of README.md. Click the file → pencil icon → edit → **Commit changes**.

## Before you publish: redaction checklist
- [x] Environment ID, Run IDs and Workflow IDs are covered
- [x] Company name in the AI answers is covered
- [x] Email addresses are hidden
- [ ] Do a last visual check of every image yourself
- [ ] Get your manager's OK to share screenshots publicly (if in doubt, keep the repo **Private**)
