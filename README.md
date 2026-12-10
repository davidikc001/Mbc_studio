# MBC Studio — Progressive Web App

MBC Studio is a browser-based slide publisher. The PWA files let you install it from a secure hosted website and open it in its own app window.

## Publish with GitHub Pages
1. Create a GitHub repository (for example, `mbc-studio`).
2. Upload all files and folders in this package to the repository root. Keep `index.html`, `manifest.webmanifest`, `sw.js`, and the `icons` folder together.
3. In the repository, open **Settings → Pages**.
4. Choose **Deploy from a branch**, select the `main` branch and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site. Open the HTTPS Pages address in Chrome on your Android phone.
6. In Chrome, open the menu and choose **Install app** or **Add to Home screen** (the wording varies). Launch MBC Studio from the new home-screen icon.

## Important notes
- A service worker and PWA installation require HTTPS or localhost. Opening `index.html` directly from your Downloads folder will still run the editor, but it will not enable PWA installation or offline shell caching.
- The first PNG export needs the html2canvas library to load from the CDN. Once it has loaded while online, the service worker can cache it for later use.
- Projects are stored in that browser's local storage. Use **Backup** regularly and keep the JSON backup somewhere safe. Browser data clearing can erase locally stored projects.
- GitHub Pages hosts the app; it does not turn a web app into an APK. This package installs as a Progressive Web App on Android.
