# Contact Locator

A private contact book that records exactly where each contact was saved (GPS), with a map, full edit history, mistake/restore, PDF + Excel reports and restorable `.contactbackup` files. All data stays in your browser (IndexedDB); nothing is uploaded.

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest`, `icon-192.png`, `icon-512.png` | Lets phones install it as an app |
| `sw.js` | Service worker (faster loading, works as installed app) |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |

## Publish on GitHub (beginner steps)
1. Create a free account at github.com and sign in.
2. Click **+** (top right) > **New repository**. Name it `contact-locator`, choose **Public**, click **Create repository**.
3. Click **uploading an existing file**. Unzip this project, drag **all files** (including `.nojekyll`) into the page, then click **Commit changes**.
4. Open **Settings > Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
5. Wait 1-2 minutes. Your link is `https://YOUR-USERNAME.github.io/contact-locator/`.

GitHub Pages is HTTPS, which phones require for GPS.

## Use on a phone
- **Android (Chrome):** open the link > menu (three dots) > *Install app* / *Add to Home screen*.
- **iPhone (Safari):** open the link > Share > *Add to Home Screen*.
- Allow **Location** when asked. If it is blocked, turn it on in browser/phone settings; the app retries by itself.

## Update later
Edit a file on GitHub (pencil icon) or upload the new file with the same name, then **Commit changes**. In `sw.js` change `contact-locator-v2` to `v3` so installed copies refresh.

## Important
- Data lives only in this browser on this device. Clearing browser data erases it, so use **Export backup** regularly.
- Phone calling and location prompts differ slightly between iPhone, Android and desktop browsers.
