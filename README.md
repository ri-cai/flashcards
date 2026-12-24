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

## Good to know

- **Adding, editing or deleting** a card on any device changes it everywhere at the next sync.
- **Getting deleted cards back** (easiest on a computer): on GitHub, open `flashcards-data`, click `cards.json`, then **History**. Open a version from before the deletion, view `cards.json` and click **Raw**, then save the page as `cards.json`. In the app, use **Import › Choose a file › Restore backup**. Restoring only adds cards back and never removes anything.
- **Clearing your browser's data or deleting the home-screen icon** only removes that device's copy. Connect GitHub again and everything comes back.
- **Lost or replaced the token?** Make a new one (step 4B), then **Settings › Sync with GitHub › Disconnect this device**, and connect with the new token. Your cards stay where they are.
- **Keep the token private.** Anyone who has it can read and change your cards.
- **Token stopped working after a long break?** GitHub removes tokens that go a whole year unused. Make a new one.
- **Copy on your computer** (Chrome or Edge): **Settings › Copy on this computer › Choose a file**, for example in Documents or OneDrive. The app keeps that file up to date.
- **Backups**: **Settings › Export a backup** any time. On iPhone, choose **Save to Files** to pick the folder.
- **Updating the app later**: in the `flashcards` repository, click **Add file › Upload files**, drop in the new `index.html`, and click **Commit changes**. Your cards aren't touched.
