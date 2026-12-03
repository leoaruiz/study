# Study: offline study app for iPad

A web app that installs to your iPad Home Screen and works with no internet once installed.

- **Two courses:** switch between FITSP Auditor and PA291 Certifying Officer at the top. Each has its own library, cards and progress.
- **Today:** your streak, daily goal, and one-tap **Quick 10** (the 10 cards you most need, about 5 minutes).
- **Library:** your study guides (.md) and course PDFs, stored on the iPad.
- **Flashcards:** built automatically from each guide's Self-check sections (or any `Q:` / `A:` lines). Cards you know come back after 1, 3, 7, 16, then 35 days; cards you miss come back right away.
- **Exam:** timed multiple choice (10 to 100 questions), with a score, a by-topic breakdown and a review of what you missed. Missed questions go back into your flashcards.
- **Match:** tap a question, then its answer, against the clock. Beat your best time.
- **Progress:** streak calendar, weak spots ranked by how often you miss them (with a Drill button), mastery per guide, daily goal setting, and progress backup/restore.
- **Pomodoro:** a 25-minute focus / 5-minute break timer in the top bar, with a chime.

## One-time setup (about 10 minutes)

### 1. Put it online with GitHub Pages (free)
1. Sign in at github.com and create a **New repository** named `study`. Choose **Public**, since free Pages needs that.
2. On the new repository's page, click **uploading an existing file**. Drag in **everything inside this folder** (not the folder itself): `index.html`, `sw.js`, `manifest.webmanifest`, and the `icons`, `vendor` and `materials` folders. Click **Commit changes**.
3. Go to **Settings → Pages**. Under *Branch*, pick `main` and `/ (root)`, then click **Save**.
4. After about a minute your app is live at `https://YOUR-USERNAME.github.io/study/`.

> The repo is public, so don't upload the course PDFs to it. Add those inside the app on the iPad (step 3 below), where they stay private on the device.

### 2. Install it on the iPad
1. Open that link in **Safari** on the iPad.
2. Tap **Share → Add to Home Screen → Add**.
3. Open **Study** from the Home Screen once while you're online. After that it works offline.

### 3. Add your materials (inside the Home Screen app)
Tap **+ Add files** and pick .md study guides or PDFs from the Files app. They're saved on the iPad for offline use.

To get files from your PC onto the iPad, use iCloud Drive, OneDrive or Google Drive (the Files app can see all three), or email them to yourself and save the attachments.

> Add files from inside the **Home Screen app**, not from a Safari tab. iPadOS keeps the two storage areas separate.

## Adding new study guides later
- **Quickest:** tap **+ Add files** in the app.
- **Or ship it with the app:** upload the .md file to the repository's `materials` folder (PA291 guides go in `materials/pa291/`) and add its path to that course's `files` list in `materials/index.json`. The app picks it up the next time it opens online.

### Writing exam questions in a guide
Any guide can include its own multiple-choice questions. Mark the right answer with `[x]`:

```
Q: Which document records the AO's decision?
- [ ] SSP
- [x] Authorization decision document
- [ ] SAR
Why: The decision document holds the decision, terms and conditions, and termination date.
```

If you change `index.html` or `sw.js`, bump `VERSION` at the top of `sw.js` so the iPad downloads the new version.
