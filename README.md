# Selèda — live demo

A complete, clickable demo of **Selèda** (ሰሌዳ) that runs on **GitHub Pages**. There is no server, database or build step: you upload the folder and it works.

| Page | What it is |
|---|---|
| `index.html` | Start page: choose Small school or Large school |
| `small/` | **Small school** edition: the essentials (students, classes, timetable, attendance, marks, report cards, homework, fees, notices, messages) and **6 one-tap demo accounts** |
| `large/` | **Large school** edition: every feature (adds school bus, library, salaries, spending, reports, activity log, ID checks, daily tasks, leave) and **18 one-tap demo accounts** |
| `school/` | Old address — sends visitors to `large/` |

The vendor dashboard (**Selèda Master**) is **not** part of this website. It is a separate private file, `Seleda-Master.html`, that you keep on your own computer.

Everything someone changes is saved **only in their own browser**. Each visitor starts with the same sample data, and each demo has a **Reset** button in the bar at the bottom.

## Put it online with GitHub Pages (5 minutes)

1. Sign in at [github.com](https://github.com). Click **+** → **New repository**.
2. Name it `seleda-demo`, choose **Public**, and click **Create repository**.
   On a free GitHub account, Pages works only with public repositories (see the note below).
3. On the new repository's page, click **uploading an existing file**. Drag in **everything inside** this folder: `index.html`, `favicon.svg`, `.nojekyll`, `LICENSE`, `README.md` and the `small`, `large` and `school` folders. Never upload `Seleda-Master.html`. Then click **Commit changes**.
   - `.nojekyll` is a hidden file. If you can't see it, it doesn't matter much, but upload it if you can.
   - Or use Git instead:
     ```bash
     cd seleda-demo
     git init && git add . && git commit -m "Selèda demo"
     git branch -M main
     git remote add origin https://github.com/YOUR-USERNAME/seleda-demo.git
     git push -u origin main
     ```
4. Open **Settings** → **Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, then click **Save**.
5. Wait 1–2 minutes and refresh the page. GitHub shows the address at the top of the Pages settings:
   `https://YOUR-USERNAME.github.io/seleda-demo/`

Share that link. It works on phones, tablets and computers.

### Your own address (optional)
To use an address like `demo.yourcompany.com`:
1. At your domain registrar, add a **CNAME** record named `demo` that points to `YOUR-USERNAME.github.io`.
2. In **Settings** → **Pages** → **Custom domain**, enter `demo.yourcompany.com` and click **Save**.
3. Tick **Enforce HTTPS** once it becomes available. This can take up to an hour.

## Keeping the code private
- **GitHub Free:** Pages works only from public repositories, so the files in this repository are visible to anyone.
- **GitHub Pro, Team or Enterprise:** Pages also works from a private repository, but the website itself is still public.
- **Free alternatives with a private repository:** Cloudflare Pages and Netlify both deploy from a private GitHub repository on their free plans. Connect the repository and leave the build command empty.

Whatever you choose, remember that a website's browser code can always be viewed by its visitors. This demo contains only browser code and the app's permission rules. It does **not** include the Selèda server, license signing, passwords or any real school's data.

## Using the demos
**Both editions.** Tap **Sign in**, then any role. Passwords are the role plus `123`, for example `teacher` / `teacher123`. Try Amharic and the Ethiopian calendar from the bar at the top. The two editions keep separate sample data.

**Small school** hides the modules a small school does not need and offers 6 roles: administrator, principal, teacher, student, parent and accountant. Hidden modules are also refused by the demo server, not only removed from the menu.

**Large school** has everything and all 18 roles.

**Help & support** in the school app only shows how to contact you. The demo has no connection to Selèda Master: no remote support sign-in, no key generator and no licence secrets in the page.

## Selèda Master (private)
`Seleda-Master.html` is a single file that works offline in Chrome or Edge. Keep it on your computer (or a USB stick), not on a website.
- A master password protects your licence **signing key**, which is stored encrypted.
- Record schools and requests, issue **Small** or **Large school** licence keys (`SLD3.…`), send them by WhatsApp, Telegram or email, attach payment receipts, upgrade Small to Large, and keep a help log.
- **Settings → School app & server** writes your public key and contact details into a Selèda `index.html` (its `SELEDA_CONFIG` block), and gives you a short licence-check script for the school server.
- Daily automatic backups (last 7 days), optional backup folder, CSV export.

## Updating the demo
Replace the files and commit. GitHub Pages republishes within a minute or two. Visitors who already used the demo keep their own saved changes until they press **Reset**.

---
Demo of Selèda 5.5.0 (Small school and Large school editions). All schools and people in the sample data are invented.
