# Tyndale Mobility Scoring

Phone app for AHDB mobility scoring on farm. It produces a branded PDF report for the client and a CSV for importing into TotalVet.

It installs to the phone's home screen like a normal app. Once it has been opened once, it also works with no signal.

## Putting it on GitHub (one-off, about 10 minutes)

1. Sign in at github.com, or create a free account.
2. Click **+** (top right) and choose **New repository**.
   - Name: `mobility-scoring`
   - Choose **Public**. The free plan only hosts websites from public repositories. No farm or client data is ever stored here, only the app itself.
   - Click **Create repository**.
3. On the next page, click **uploading an existing file**. Drag in **all the files from this folder**:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `icon-maskable-512.png`
   - `apple-touch-icon.png`
   - `README.md`

   Then click **Commit changes**.
4. Go to **Settings → Pages**. Under **Build and deployment**, set:
   - Source: **Deploy from a branch**
   - Branch: **main**, folder **/ (root)**

   Then click **Save**.
5. Wait a minute or two, then refresh the Pages screen. It will show the app's web address, which looks like
   `https://YOUR-USERNAME.github.io/mobility-scoring/`

Send that link to the vets.

## Installing on a phone

**iPhone (use Safari):** open the link, tap the **Share** button, then **Add to Home Screen**, then **Add**.

**Android (use Chrome):** open the link, tap the **⋮** menu, then **Install app** (or **Add to Home screen**).

The Tyndale icon then appears on the home screen. Open the app once while you have signal so it saves itself for offline use.

## Updating the app later

Upload the new `index.html` to the same repository, the same way as step 3 (it replaces the old one). If you were given a new `sw.js` too, upload that as well. Phones pick up the update the next time the app is opened with signal. Sometimes it takes a second open to appear.

## Important: where the scores are kept

- Scores are saved **on each phone only**. Nothing is sent to GitHub or anywhere else.
- Use **Settings → Download backup file** regularly. Use **Restore from backup file** to move scores to a new phone.
- Deleting the app from the home screen, or clearing Safari/Chrome website data, deletes the scores on that phone.
- Scores entered in the earlier claude.ai version are not carried over automatically. To move them, use Backup in the old version and Restore in the new one.
