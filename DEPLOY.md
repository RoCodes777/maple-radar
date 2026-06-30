# Deploying Maple Radar to a public URL

The repo is already initialized and committed locally on branch `main`.

## Option A — GitHub + Vercel (permanent, recommended)

### 1. Create an empty GitHub repo
Go to https://github.com/new and create a repo named `maple-radar`.
Do **not** add a README, .gitignore, or license (the repo already has them).

### 2. Push (run from `C:\Users\sroha\Business\maple-radar`)
Replace `<YOUR-GITHUB-USERNAME>`:

```sh
git remote add origin https://github.com/<YOUR-GITHUB-USERNAME>/maple-radar.git
git push -u origin main
```

The first push opens a GitHub sign-in window — approve it.

### 3. Import into Vercel
1. Go to https://vercel.com/new and sign in with GitHub.
2. Import the `maple-radar` repo.
3. Framework preset: **Next.js** (auto-detected).
4. Build command: `npm run build` · Output directory: leave blank.
5. Click **Deploy**.

You get a permanent URL like `https://maple-radar.vercel.app`.

## Option B — Netlify Drop (fastest, no GitHub)

Maple Radar is fundamentally a static app, so you can publish it instantly:

1. Go to https://app.netlify.com/drop
2. Drag the `maple-radar` folder onto the page.
3. It serves `index.html` immediately and returns a public URL.

(Sign in to keep the site permanent.)
