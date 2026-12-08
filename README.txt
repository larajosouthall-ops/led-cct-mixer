LED CCT Mixer — iPhone install package

Files:
- index.html: the calculator
- manifest.webmanifest: Home Screen app metadata
- sw.js: offline cache
- icon-192.png and icon-512.png: app icons

IMPORTANT: To install as a standalone Home Screen web app on iPhone, these files need to be hosted at an HTTPS address. A downloaded HTML file alone can be opened in Safari, but it does not provide the full installable/offline PWA experience.

Simple setup:
1. Upload the contents of this folder to an HTTPS static host (for example, a GitHub Pages site).
2. Open the resulting https:// address in Safari on your iPhone.
3. Tap Share → Add to Home Screen.
4. Keep “Open as Web App” enabled if that option appears, then tap Add.

After the first successful load, the service worker caches the calculator for offline use.
