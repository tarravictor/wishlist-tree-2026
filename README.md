# Mga Faqs Wishlist Tree 2026

One holographic Christmas tree for the whole group. Everyone hangs their wishes as ornaments, peeks at everyone else's, and claims gifts in secret.

Plain HTML, CSS and JavaScript in one file. No build step and no libraries. The shared tree lives in a free Firebase Realtime Database.

![The tree on desktop](assets/screenshot-desktop.png)

<img src="assets/screenshot-mobile.png" alt="The tree on a phone" width="280">

## Features

- **A living tree** drawn on canvas, with ornaments whose shape shows the category and whose colour shows the person
- **Wishes** with a picture, price range, link and note. Edit, remove and undo
- **Secret claims.** A claimed ornament gets a ribbon and a tick. Nobody is told who claimed it
- **Profile photos** next to each name (tap a face in the crew list to change it), small enough to travel in share links
- **Filters** for one friend, or unclaimed wishes only
- **Live for the whole group.** Wishes, claims and pictures show up on everyone's screen right away, and changes made offline are sent later
- **Group code.** Only people with the code or the invite link can see or edit the tree
- **Shake the tree**, snow, confetti, and optional sound (off by default)
- **Mascots:** Bobble the ornament buddy, Sprig the tree spirit, Nab the gift goblin, and the Claude star on top
- Dark and light mode, keyboard support, screen reader labels, reduced motion support
- Separate phone layout: a tall tree you scroll, with labels under each ornament

## Run it locally

Double-click `index.html`. To serve it locally instead:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy to GitHub Pages

1. Create an empty **public** repo named `wishlist-tree-2026` at <https://github.com/new>. Don't add a README, licence or .gitignore there.
2. In this folder, run the following. Replace `tarravictor` if your username is different.

   ```bash
   git init
   git add .
   git commit -m "Hang the Mga Faqs Wishlist Tree 2026"
   git branch -M main
   git remote add origin https://github.com/tarravictor/wishlist-tree-2026.git
   git push -u origin main
   ```

3. On GitHub, go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then **main** and **/ (root)**, then **Save**.
4. After a minute or two the site is at `https://tarravictor.github.io/wishlist-tree-2026/`.

If your username or repo name differs, also update the two lines marked `(*)` near the top of `index.html`. Link previews need full URLs. Every other path is relative, so it works under any `/<repo>/` address.

`.nojekyll` tells Pages to publish the files as they are, without running Jekyll.

### Optional: do it all with the GitHub CLI

Needs [`gh`](https://cli.github.com) installed and signed in (`gh auth login`). Use this instead of steps 1 to 3.

```bash
git init && git add . && git commit -m "Hang the Mga Faqs Wishlist Tree 2026" && git branch -M main && gh repo create wishlist-tree-2026 --public --source=. --push && gh api -X POST "repos/{owner}/{repo}/pages" -f "source[branch]=main" -f "source[path]=/"
```

### Optional: deploy with GitHub Actions

Move `extras/pages.yml` to `.github/workflows/pages.yml` and set the Pages source to **GitHub Actions**. It lives in `extras/` so it doesn't run, or fail, while you use branch deployment.

## How the live tree works

- Each group has one tree in the database, found only by its **group code**. The site address alone shows an empty tree and asks for the code.
- **Share** in the app gives an invite link, `…/wishlist-tree-2026/#join=<code>`, that joins in one tap. Anyone with it can edit the tree, so keep it inside the group. **Never commit the code to this repo.**
- If two people claim the same wish, the server accepts the first and tells the other person.
- The database only stores that a wish is claimed. **Who** claimed it stays on the claimer's device.
- This is friendly secrecy, not security. People sharing one device can switch names.
- Uploaded photos are shrunk and stripped of location data. One tree holds about 40.

### Setting up your own database

1. Create a project at <https://console.firebase.google.com> (the free Spark plan is enough).
2. Add a **Realtime Database** in locked mode. Under **Rules**, paste `database.rules.json` and publish.
3. Under **Data**, add `trees` → `<your code in lowercase, letters and digits only, 8 or more>` → `open` = `true`. Use a random code.
4. Put the database address in `CONFIG.live.url` in `index.html`.

To shut a group out, set its `open` to `false`. To change the code, create a new tree with the new code. Set `CONFIG.live` to `null` to go without a database; trees then stay on each device and are shared through links or files.

## Customise

Everything is in `CONFIG` at the top of the script in `index.html`: group names, price ranges, categories and colours. Name changes there apply to fresh trees; use **Clear this tree** in the help menu to see them on a device that already has one.

First names in `CONFIG.crew` are public if the repo is public. For a blank start, set `crew: []`. The page asks search engines not to index it (`<meta name="robots" content="noindex">`).

## Files

```
index.html          the whole app
assets/             icons, link preview image, screenshots
database.rules.json access rules for the Firebase database
extras/pages.yml    optional GitHub Actions workflow
.nojekyll           serve files as they are
LICENSE             MIT
```

**Icons:** browsers use the inline SVG favicon in `index.html`. `assets/favicon.png` is the fallback, and `assets/apple-touch-icon.png` is for iPhone home screens. To change the link preview, replace `assets/thumbnail.jpg` with another 1200×630 JPG.

## Credits

Designed and built with [Claude](https://claude.ai). The mascots are original characters, and the Claude star is not an official Anthropic logo. Fonts: Unbounded and Instrument Sans, from Google Fonts.
