# Texme Landing Page

Static, responsive landing page built with HTML, CSS and vanilla JavaScript.

## Files
- `index.html` — page structure and content
- `style.css` — responsive design, holographic effects and animations
- `script.js` — Arabic/English translation, mobile menu, scroll reveal and download handling
- `downloads.json` — platform-to-filename mapping used by the download buttons
- `assets/` — supplied Texme logo and app screenshots
- `downloads/` — place the actual platform builds here

## Add your application builds
Put each build in `downloads/` using the exact names below, or change the matching `file` value in `downloads.json`:

- Android: `Texme-Android.apk`
- iOS: `Texme-iOS.ipa`
- Windows: `Texme-Windows.exe`
- macOS: `Texme-macOS.dmg`
- Linux: `Texme-Linux.AppImage`

The app binaries were not part of the files supplied for this website-generation task, so the `downloads/` directory is intentionally left ready for them. The site checks that the mapped file exists before starting a download.

## Run locally
Because the page fetches `downloads.json` and checks build files, serve this folder through a local web server rather than opening `index.html` as a `file://` URL. For example:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Notes
- No web-app download option is shown.
- The page does not advertise voice messages, calls, or generic file attachments.
- iOS IPA installation/distribution has platform-specific requirements; a direct IPA download does not guarantee that iOS will install it.
