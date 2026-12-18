# FlipCountdown download website

This is a self-contained static landing page. Open `dist/index.html` in a browser to preview it locally. The download button serves the included Windows app at `dist/download/FlipCountdown-1.0.19.exe`.

The page includes an SHA-256 checksum for the download. The Oswald font in `dist/assets` is distributed under the SIL Open Font License. Its license is included as `dist/assets/OFL.txt`.

The header and favicon use the provided flip-clock logo. `flipcountdown-logo.svg` crops the original PNG through an SVG viewBox, so the supplied image itself is preserved in `flipcountdown-logo-source.png`.

To publish with a static host, deploy the contents of `dist`. The hosting manifest is in `.openai/hosting.json`.

