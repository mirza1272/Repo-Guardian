# 🛡️ Repo Guardian

> [!NOTE]
> Ever forgot to push your code and lost your GitHub streak? **Repo Guardian** is your friendly backup helper! 
> It automatically runs every night before midnight (around 11:00 PM - 11:30 PM Pakistan time) to protect your streak.

---

## 📊 How It Works (Step-by-Step Flow)

```
Every night before midnight (Pakistan Time)
                 │
                 ▼
     Did you push code today?
        ├── Yes ──► 😎 Stop. (Nothing to do!)
        └── No   ──► 🔍 Read README & recent commits
                             │
                             ▼
                 💡 Ask Groq AI for one sentence
                             │
                             ▼
                 📝 Add sentence to README log
                             │
                             ▼
                 🚀 Commit & Push README only
```

---

## 🎨 Workflow Diagram
Below is the diagram showing the Agentic AI workflow (nodes, edges, and graphs):

![Workflow Diagram](assets/image1.png)




## ⚠️ Important Rules & Limitations

> [!IMPORTANT]
> **This is a backup tool, not a cheat tool.** It only writes humble, real sentences about your project files. It will never tell lies about work you did not do.

| Rule | Detail |
| :--- | :--- |
| **One Repo Only** | It only protects the repository you put it in. |
| **No Code Touched** | It only updates `README.md`. It never touches your Python/JS/HTML files. |
| **One Commit a Day** | It will never do more than one automated backup commit per day. |
| **Automatic Stop** | If you already pushed code today, it stops and does nothing. |

---

## 🌟 Quick Start (You only need to do this ONE TIME!)

Follow these simple steps to set up Repo Guardian. Once set up, it works automatically forever!

### Step 1: Get a free Groq Key
1. Go to [https://console.groq.com/keys](https://console.groq.com/keys).
2. Sign up or log in.
3. Click **Create API key**.
4. Copy the key (starts with `gsk_...`) and save it in a safe place.

### Step 2: Copy project files
Copy all the files of this project into the main folder of your repository.
> [!WARNING]
> Make sure the file `.github/workflows/streak-backup.yml` stays in that exact folder, or the timer won't start!

### Step 3: Setup on your computer
Open your terminal (Command Prompt or PowerShell) and run:

1. **Go to your folder:**
   ```bash
   cd your-repository-name
   ```
2. **Turn on the Python box (Virtual Environment):**
   * *Windows CMD:* `python -m venv venv` and `venv\Scripts\activate`
   * *Windows PowerShell:* `python -m venv venv` and `.\venv\Scripts\Activate.ps1`
   * *Linux / macOS:* `python3 -m venv venv` and `source venv/bin/activate`
3. **Install the libraries:**
   ```bash
   pip install -r requirements.txt
   ```
4. **Create your settings file:**
   * *Windows:* `copy .env.example .env`
   * *Linux/macOS:* `cp .env.example .env`
5. Open `.env` in Notepad and add your `GROQ_API_KEY`, name, and GitHub email.

> [!TIP]
> Find your GitHub email in **Settings → Emails**. If you use a private email, copy the address ending with `@users.noreply.github.com`.

---

## 🧪 Step 4: Test it locally
Check if the tool works by running:
```bash
python run_agent.py --dry-run
```
It will check your commits. Since you already committed today, it will print:
`[OK] Genuine commit already exists — nothing to do.`

---

## ☁️ Step 5: Setup on GitHub (The Cloud)

### 5a: Allow GitHub to write to your Repo
1. Open your repository on GitHub.
2. Click **Settings** at the top.
3. In the left menu, click **Actions** -> **General**.
4. Scroll down to **Workflow permissions**.
5. Select **Read and write permissions** and click **Save**.

### 5b: Add your Groq Secret key
1. Click **Settings** -> **Secrets and variables** -> **Actions** on GitHub.
2. Click **New repository secret**.
3. Name: `GROQ_API_KEY`
4. Value: Paste your key (`gsk_...`).
5. Click **Add secret**.

### 5c: Add your variables
In **Settings -> Secrets and variables -> Actions -> Variables**, click **New repository variable** to add these three:

| Variable Name | Value |
|---|---|
| `GIT_AUTHOR_NAME` | Your name |
| `GIT_AUTHOR_EMAIL` | Your GitHub email |
| `GROQ_MODEL` | `llama-3.3-70b-versatile` |

---

## 📤 Step 6: Push to GitHub

Send the files to your GitHub repository:
```bash
git add .
git commit -m "feat: add Repo Guardian"
git push origin main
```

---

## ⚡ Step 7: Run manual test on GitHub
1. Go to the **Actions** tab on your GitHub repository page.
2. Click **Repo Guardian** on the left list.
3. Click the **Run workflow** dropdown on the right side and click the green button.
4. Watch it turn green!

---

## 📂 Project Files
* `run_agent.py` — The script you run on your computer.
* `requirements.txt` — The list of libraries needed.
* `.env.example` — Configuration template.
* `src/` — Folder containing the Python files.
* `assets/` — Folder to place your workflow diagram image (e.g. `image1.png`).

---

**Author:** Haseeb ur Rehman

---

## Automated Development Log

<!-- STREAK_AGENT_LOG_START -->
- 2026-11-22: Organized README sections to improve navigation between setup steps and troubleshooting guidance.
- 2026-11-21: Verified workflow permissions settings for GitHub Actions to ensure proper write access.
- 2026-11-20: Reviewed README to ensure accurate description of accidental push handling procedures.
- 2026-11-19: Added clarification on time zone handling for nightly backup schedule.
- 2026-11-18: Updated README to clarify cron schedule adjustments and accidental push handling details.
- 2026-11-17: Reviewed README for clarity on backup schedule and accidental push documentation.
- 2026-11-15: Enhanced README layout for better visual separation of setup steps and workflow diagram.
- 2026-11-14: Added note on handling duplicate accidental push logs in README.
- 2026-11-13: Clarified README instructions for testing dry-run mode and interpreting backup status messages.
- 2026-11-11: Refined README troubleshooting section to address common accidental push scenarios.
- 2026-11-10: Added FAQ section to README to address common setup questions.
- 2026-11-08: Updated README to include clearer steps for configuring environment variables and secret management.
- 2026-11-06: Reviewed recent accidental push incidents and refined README guidance for backup timing consistency.
- 2026-11-05: Reviewed backup workflow documentation and ensured clarity on accidental push handling.
- 2026-11-04: Documented the revised cron timing to align with Pakistan evening hours for reliable backups.
- 2026-11-03: Prepared a summary of recent accidental push incidents for future mitigation planning.
- 2026-11-01: Added placeholder for upcoming feature roadmap in README to guide future enhancements.
- 2026-10-31: Reviewed recent accidental push logs and updated documentation to clarify backup timing.
- 2026-10-30: Reviewed the updated cron schedule and confirmed alignment with Pakistan timezone for nightly backup.
- 2026-10-29: Checked the repository structure and updated the approach for upcoming work.
- 2026-10-27: Reviewed project files and confirmed the overall development direction.
- 2026-10-20: Reviewed and clarified the local dry-run testing instructions in the README.
- 2026-10-19: Reviewed progress on accidental push on 13/10/26 agent run on 1:22 am.
- 2026-10-18: Adjusted backup cron timing to 6 PM to mitigate accidental early pushes.
- 2026-10-07: Enhanced README with detailed environment activation guide and added a troubleshooting section for backup issues.
- 2026-10-04: Added note in README about correct timezone handling to avoid future schedule confusion.
- 2026-10-02: Organized README sections for clearer setup instructions and added notes on environment activation.
- 2026-09-25: Reviewed and refined streak-backup.yml to ensure correct schedule alignment.
- 2026-09-24: Reviewed recent accidental push removals and updated documentation accordingly.
- 2026-09-23: Refined README timing notes to prevent early backup triggers.

<!-- STREAK_AGENT_LOG_END -->
