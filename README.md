# Mga Faqs Wishlist Tree 2026

One holographic Christmas tree for the whole group. Everyone hangs their wishes as ornaments, peeks at everyone else's, and claims gifts in secret.

Plain HTML, CSS and JavaScript in one file. No build step, no dependencies, no backend.

![The tree on desktop](assets/screenshot-desktop.png)

<img src="assets/screenshot-mobile.png" alt="The tree on a phone" width="280">

## Features

- **A living tree** drawn on canvas, with ornaments whose shape shows the category and whose colour shows the person
- **Wishes** with a picture, price range, link and note. Edit, remove and undo
- **Secret claims.** A claimed ornament gets a ribbon and a tick. Nobody is told who claimed it
- **Profile photos** next to each name (tap a face in the crew list to change it), small enough to travel in share links
- **Filters** for one friend, or unclaimed wishes only
- **Share links** that carry the tree inside the URL. Opening one merges it with what you already have
- **Shake the tree**, snow, confetti, and optional sound (off by default)
- **Mascots:** Bobble the ornament buddy, Sprig the tree spirit, Nab the gift goblin, and the Claude star on top
- Dark and light mode, keyboard support, screen reader labels, reduced motion support
- Separate phone layout: a tall tree you scroll, with labels under each ornament

## Run it locally

Double-click `index.html`. Share links only work for other people once the site is online. To serve it locally instead:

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

If your username or repo name differs, also update the four lines marked `(*)` near the top of `index.html`. Link previews need full URLs. Every other path is relative, so it works under any `/<repo>/` address.

`.nojekyll` tells Pages to publish the files as they are, without running Jekyll.

### Optional: do it all with the GitHub CLI

Needs [`gh`](https://cli.github.com) installed and signed in (`gh auth login`). Use this instead of steps 1 to 3.

```bash
git init && git add . && git commit -m "Hang the Mga Faqs Wishlist Tree 2026" && git branch -M main && gh repo create wishlist-tree-2026 --public --source=. --push && gh api -X POST "repos/{owner}/{repo}/pages" -f "source[branch]=main" -f "source[path]=/"
```

### Optional: deploy with GitHub Actions

Move `extras/pages.yml` to `.github/workflows/pages.yml` and set the Pages source to **GitHub Actions**. It lives in `extras/` so it doesn't run, or fail, while you use branch deployment.

## How sharing and claims work

There is no server. Each browser keeps its own copy of the tree, and links bring copies together.

- A link is a **snapshot**. After adding or claiming something, send a fresh link to the group.
- **Pictures:** an image link travels in the share link. An uploaded photo is too big for one, so use **Share → Send as a file**. Friends load it with **Share → Open a tree file**. Photos are shrunk and stripped of location data before saving, and one tree holds about 40 of them.
- Merging keeps the newest version of each wish. If two people claim the same wish, the earlier claim wins and the other person is told when they open the newer link.
- The tree and the links only ever say a wish is claimed. **Who** claimed it stays on the claimer's device.
- This is friendly secrecy, not security. People sharing one device can switch names, and posting a fresh link right after claiming is a hint in itself.
- Clearing browser data deletes the tree on that device. A share link doubles as a backup, but it doesn't restore which claims were yours.

## Customise

Everything is in `CONFIG` at the top of the script in `index.html`: group names, price ranges, categories and colours. Name changes there apply to fresh trees; use **Clear this tree** in the help menu to see them on a device that already has one.

First names in `CONFIG.crew` are public if the repo is public. For a blank start, set `crew: []`. The page asks search engines not to index it (`<meta name="robots" content="noindex">`).

## Add a real backend later

All reads and writes go through one small object, `Storage`. Replace its three methods and the rest of the app stays the same:

```js
const Storage = {
  async load() { return (await db.get("tree")) ?? null; },
  async save(state) {
    // Merge first so two people saving at once don't overwrite each other.
    const latest = await db.get("tree");
    await db.set("tree", latest ? Model.merge(Model.clean(latest), state) : state);
  },
  watch(fn) { db.onChange("tree", fn); }
};
```

`db` stands for whichever client you choose, such as Firebase or Supabase. For real use, do the merge in a transaction and add access rules.

## Files

```
index.html          the whole app
assets/             icons, link preview image, screenshots
extras/pages.yml    optional GitHub Actions workflow
.nojekyll           serve files as they are
LICENSE             MIT
```

**Icons:** browsers use the inline SVG favicon in `index.html`. `assets/favicon.png` is the fallback, and `assets/apple-touch-icon.png` is for iPhone home screens. To change the link preview, replace `assets/og-image.png` with another 1200×630 PNG.

## Credits

Designed and built with [Claude](https://claude.ai). The mascots are original characters, and the Claude star is not an official Anthropic logo. Fonts: Unbounded and Instrument Sans, from Google Fonts.
