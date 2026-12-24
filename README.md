# Flashcards: your own copy

Your flashcard app, running on your own free GitHub website. It opens like an app from your home screen, works without internet, and keeps your phone and computer in sync through a private GitHub repository.

## What's in this folder

| File | What it does |
|---|---|
| `index.html` | The app |
| `sw.js` | Lets the app open without internet |
| `manifest.webmanifest` and the four `.png` files | The app's name and home-screen icon |
| `README.md` | This guide |

## Step 1. Put the app online

Free, about 5 minutes, easiest on a computer.

1. Go to [github.com](https://github.com) and sign up for a free account. Your username will be part of your app's link.
2. Click **+** (top right), then **New repository**.
   - Repository name: `flashcards`
   - Choose **Public**. GitHub's free website hosting needs a public repository. Only the app goes here, never your cards.
   - Click **Create repository**.
3. On the next page, click the link **uploading an existing file**. Drag in every file from this folder, then click **Commit changes**.
4. Click **Settings** (top of the repository), then **Pages** in the left menu, under "Code and automation".
   Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose **main** and **/(root)**, and click **Save**.
5. Wait a minute or two, then refresh. The page shows your link, like `https://yourname.github.io/flashcards/`. That's your app.

## Step 2. Put it on your iPhone

1. Open your link in Safari or Edge.
2. Tap **Share**, then **Add to Home Screen**, then **Add**.

Open it from the new icon from now on.

## Step 3. Bring your cards over from the Claude version

1. In the Claude version: **Settings › Export a backup**. On iPhone, choose **Save to Files**.
2. In your new app: **Settings › Import cards or a backup › Choose a file**, pick the backup, then tap **Restore backup**.

Your decks, cards, progress and settings all come across.

## Step 4. Sync your phone and computer through GitHub

### A. Make a private repository for your cards

Click **+ › New repository**. Name it `flashcards-data`, choose **Private**, tick **Add a README file**, and click **Create repository**.

### B. Make an access token

This is a password that only the app uses, and it can only open `flashcards-data`.

1. Click your profile picture (top right), then **Settings › Developer settings** (bottom of the left menu) **› Personal access tokens › Fine-grained tokens › Generate new token**.
2. Token name: `Flashcards`. Expiration: **No expiration**.
3. Repository access: **Only select repositories**, then pick `flashcards-data`.
4. Under **Permissions › Repository permissions**, set **Contents** to **Read and write**.
5. Click **Generate token** and copy it. It starts with `github_pat_`. GitHub only shows it once, so also keep it in your notes or password manager.

### C. Connect each device

In the app: **Settings › Sync with GitHub**. Type `yourname/flashcards-data`, paste the token, and tap **Connect**.

Do this once on your phone and once on your computer.

## How syncing works

- The app saves to `cards.json` in `flashcards-data` when you open it, about 20 seconds after you stop studying, and when you leave it. While you study, it saves at least every 2 minutes. **Settings › Sync now** saves straight away.
- The home screen shows when it last synced.
- If both devices changed something, the changes are combined card by card. The newest answer wins for progress, and the newest edit wins for text.
- With no internet you can still study. It syncs the next time you're online.

## Writing cards

- **Maths keys:** while adding or editing a card, tap **∑ Keys**. The tabs are **Basics** (fractions, powers, roots, brackets, x̄, x̂, everyday symbols, cases and multi-line working), **Greek**, **Calculus**, **Stats** and **Extra**. Extra holds everything else in sections you scroll through: matrices, more symbols, more brackets and accents, sets and logic, analysis and optimisation (sup, inf, max, argmax…), more probability, more statistics and finance. To give a group its own tab, tick it in **Settings › Maths keys**; the choice syncs to your other devices. Each key goes where your cursor is and wraps itself in `$…$` when needed, and matrices and other big structures go on their own line. **next ›** jumps to the next box, cell by cell through a matrix, and then out of the formula.
- **Pictures:** tap **Picture** to take a photo or choose one. On a computer you can also paste a screenshot straight into a card. Pictures are shrunk to a sensible size and synced to an `images` folder in `flashcards-data`, so your other devices download them when they need them.

## Good to know

- **Adding, editing or deleting** a card on any device changes it everywhere at the next sync.
- **Getting deleted cards back:** **Settings › Recently deleted** lists the cards you deleted in the last 30 days, grouped by when you deleted them. Tick the ones you want and tap **Bring back**. They return with their progress, and nothing else changes. For something deleted longer ago, tap **Look in older versions on GitHub** on that page, pick a time, and tick the cards you want from that version.
- **Clearing your browser's data or deleting the home-screen icon** only removes that device's copy. Connect GitHub again and everything comes back.
- **Lost or replaced the token?** Make a new one (step 4B), then **Settings › Sync with GitHub › Disconnect this device**, and connect with the new token. Your cards stay where they are.
- **Keep the token private.** Anyone who has it can read and change your cards.
- **Token stopped working after a long break?** GitHub removes tokens that go a whole year unused. Make a new one.
- **Copy on your computer** (Chrome or Edge): **Settings › Copy on this computer › Choose a file**, for example in Documents or OneDrive. The app keeps that file up to date.
- **Backups**: **Settings › Export a backup** any time. On iPhone, choose **Save to Files** to pick the folder. Backups hold your cards and progress; pictures stay in your GitHub repository.
- **Updating the app later**: in your app's repository, click **Add file › Upload files**, drop in the new `index.html`, and click **Commit changes**. It replaces the old one, and your cards aren't touched. On iPhone, close and reopen the app to get the new version.
