# Selèda — live demo

A complete, clickable demo of **Selèda** (ሰሌዳ) that runs on **GitHub Pages**. There is no server, database or build step: you upload the folder and it works.

| Page | What it is |
|---|---|
| `index.html` | Start page with links to both demos |
| `school/` | The school app with a sample school (Addis Hope Academy) and **18 one-tap demo accounts** |
| `master/` | **Selèda Master**, the vendor dashboard, with six sample schools, license keys, help tickets, servers and updates |

Everything someone changes is saved **only in their own browser**. Each visitor starts with the same sample data, and each demo has a **Reset** button in the bar at the bottom.

## Put it online with GitHub Pages (5 minutes)

1. Sign in at [github.com](https://github.com). Click **+** → **New repository**.
2. Name it `seleda-demo`, choose **Public**, and click **Create repository**.
   On a free GitHub account, Pages works only with public repositories (see the note below).
3. On the new repository's page, click **uploading an existing file**. Drag in **everything inside** this folder: `index.html`, `favicon.svg`, `.nojekyll`, `LICENSE`, `README.md` and the `school` and `master` folders. Then click **Commit changes**.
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
**School app.** Tap **Open the school app**, then **Sign in**, then any role. Passwords are the role plus `123`, for example `teacher` / `teacher123`. Try Amharic and the Ethiopian calendar from the bar at the top.

**Selèda Master.** You start signed in as the owner; after signing out, any password works. Things to try:
- Reply to the open ticket #1042. The school answers back after about 10 seconds.
- Make a license key. Demo keys look real but won't activate a real school.
- On **Servers**, click **Open as support** for Addis Hope Academy. The school app opens, signed in as *Selèda Support* with a red banner.
- Approve or block the duplicate server, send a notice, or publish a new version.

**What only works on the real server:** backup files, license activation, real 2-step sign-in codes, and connecting real schools. The demo explains this wherever it comes up.

## Updating the demo
Replace the files and commit. GitHub Pages republishes within a minute or two. Visitors who already used the demo keep their own saved changes until they press **Reset**.

---
Demo of Selèda 5.4.0 and Selèda Master 1.1.0. All schools and people in the sample data are invented.
