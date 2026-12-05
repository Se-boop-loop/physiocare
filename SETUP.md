# PhysioCare Solo – Beginner Setup Guide

Time needed: about 30–40 minutes, one time only. Cost: ₹0.
You need: a laptop (easier than a phone for Parts 1–2), your iPhone, and a Google account (Gmail).
Do the parts in order. Take your time. Nothing here can break your patient data.

---
## PART 1 – Put the app online (GitHub Pages, free)

An iPhone can only install an app from a web address, so we put the files at a free address.
The files contain no patient data.

1. On your laptop go to **github.com** → **Sign up**. Use your email, pick a username (e.g. `drsnehal`), verify the email.
2. Click the **+** at top right → **New repository**.
3. Repository name: `physiocare`. Choose **Public** (needed for free hosting). Tick **Add a README file**. Click **Create repository**.
4. Click **Add file → Upload files**. Drag in these 5 files from this download: `index.html`, `manifest.json`, `sw.js`, `icon-180.png`, `icon-512.png`.
5. Scroll down, click **Commit changes**.
6. Click **Settings** (top tab) → **Pages** (left menu).
7. Under "Build and deployment", Source = **Deploy from a branch**. Branch = **main**, folder **/ (root)**. Click **Save**.
8. Wait 2 minutes, refresh the page. A box appears: "Your site is live at **https://drsnehal.github.io/physiocare/**". Open it. You should see PhysioCare.
9. Write down two things:
   - Your **full address**: `https://USERNAME.github.io/physiocare/`
   - Your **origin** (needed in Part 2): `https://USERNAME.github.io` (no `/physiocare`, no slash at the end)

---
## PART 2 – Allow Google Drive saving (one time)

1. Go to **console.cloud.google.com** and sign in with the Google account where you want the data stored. Accept the terms.
2. Top bar: click the project selector → **New project** → name `PhysioCare` → **Create**. Make sure it is selected.
3. Menu (☰) → **APIs & Services → Library**. Search **Google Drive API** → open → **Enable**.
4. Menu → **APIs & Services → OAuth consent screen** (may be called "Google Auth Platform").
   - Click **Get started**. App name: `PhysioCare`. User support email: yours. Next.
   - Audience: **External**. Next. Contact email: yours. Agree → **Create**.
5. Open **Audience** (left menu) → **Test users** → **Add users** → type your own Gmail address → **Save**.
   (Anyone not listed here, including you, would be blocked. Do not skip this.)
6. Open **Clients** (or **Credentials → Create credentials → OAuth client ID**) → **Create client**.
   - Application type: **Web application**. Name: `PhysioCare web`.
   - **Authorized JavaScript origins** → **Add URI** → paste your origin, e.g. `https://drsnehal.github.io`
   - Leave "Authorized redirect URIs" empty. Click **Create**.
7. A box shows your **Client ID** (long text ending in `.apps.googleusercontent.com`). Copy it and save it in your Notes app. You do not need the "client secret".

---
## PART 3 – Install on your iPhone

1. On the iPhone open **Safari** (it must be Safari) and go to your full address from Part 1.
2. Tap the **Share** button (square with arrow) → scroll → **Add to Home Screen** → **Add**.
3. **Close Safari. From now on only open PhysioCare from the home-screen icon.**
   Important: Safari and the home-screen app keep separate storage. Do not enter patient data in Safari first.
4. Open PhysioCare → tap **Backup** → paste the Client ID → tap **Connect Google Drive**.
5. Choose your Google account. You will see "Google hasn't verified this app". This is normal for your own private app:
   tap **Advanced → Go to PhysioCare (unsafe)** → **Continue/Allow** (it asks only for access to files this app creates).
6. The top-right text should say "Synced to Google Drive". In your Drive you will now find `physiocare-data.json`. Do not rename or edit it.

Each time you open the app, go to **Backup → Connect Google Drive / Sync now** once so changes keep syncing. Changes are always saved on the phone first.

---
## PART 4 – First-day checklist (use fake data to practise)

1. Patients → add a test patient (tick consent).
2. Appointments → book a visit. Try booking the same time again; you should get a conflict message.
3. Set status to Completed, then open the patient → **Record treatment**.
4. Payments → New invoice: "10-session package", Sessions 10, Price 6500 → Record payment 2000 → tap **Print** to see an invoice/receipt (use "Save as PDF" in the print screen).
5. Reports → check the month numbers.
6. Backup → **Export backup**. Then delete the test patient's data by restoring a blank backup, or tell me and I will give you a "clear data" button.

## Daily habits
- Use one device at a time. If the app asks "Drive has newer data", choose the Drive version unless you know this phone has newer entries.
- Export a backup once a week and keep it somewhere safe.
- Turn on 2-step verification: myaccount.google.com → Security.
- Messages open WhatsApp with the text ready; you press Send. Only message patients who consented.

## If something goes wrong
| Problem | Fix |
|---|---|
| Site shows 404 | Wait 2–5 minutes; check Pages settings and that `index.html` is in the main folder. |
| "origin_mismatch" | The origin in Part 2 step 6 is wrong. Must be exactly `https://USERNAME.github.io`, no slash, no path. |
| "Access blocked / not verified" | Add your Gmail under Test users (Part 2 step 5). |
| Sync fails after a while | The Google session expires about hourly. Backup → Sync now. |
| Updated files not showing | Close the app fully and reopen; if needed re-upload files on GitHub. |

## Use the same Google Client ID on every device (one time)
1. On GitHub open your `physiocare` repository → **Add file → Upload files** → upload the `config.json` file from this download.
2. Click `config.json` → the pencil (Edit) icon → change it to: `{"cid":"PASTE-YOUR-CLIENT-ID-HERE"}` (keep the quotes) → **Commit changes**.
3. Every phone or laptop that opens PhysioCare now picks up the ID by itself. No typing, and the ID never appears on screen.
(The Client ID is not a password; your PIN and Google sign-in protect the data.)
