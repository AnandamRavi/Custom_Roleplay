# Custom Roleplay

A workplace role-play scenario designer. This repository is separate from the original Articulation Role-play project.

## Project files

- `index.html` — GitHub Pages interface.
- `Code.gs` — Google Apps Script backend.
- `Bridge.html` — small Apps Script-hosted message bridge between GitHub Pages and the Apps Script backend.
- `Index.html` — retained Apps Script-hosted version of the scenario editor for fallback/testing.

## Intended architecture

GitHub Pages serves the public interface. Google Apps Script runs the scenario generation and refinement functions. Gemini and Groq API keys remain in Google Apps Script Script Properties and are never placed in this repository or the browser.

The GitHub Pages page communicates with Apps Script through a hidden Apps Script iframe. This avoids direct cross-origin fetch/CORS limitations and supports larger scenario payloads without putting them in URL parameters.

## Setup still required

1. In the separate Google Apps Script project named **Custom Roleplay**, replace `Code.gs` with this repository's `Code.gs`.
2. Create a new Apps Script HTML file named `Bridge` and paste the contents of `Bridge.html`.
3. Keep the existing `Index` HTML file. It is still used if the Apps Script web app is opened without the `bridge=1` parameter.
4. Deploy the Apps Script project as a new web app version, retaining the existing deployment URL and access settings (Execute as: Me; Who has access: Anyone).
5. Copy the deployed web app URL into `index.html`, replacing `PASTE_YOUR_APPS_SCRIPT_WEB_APP_URL_HERE`.
6. Publish this repository with GitHub Pages from the `main` branch and `/ (root)`.

## Important notes

- The Apps Script deployment URL must end in `/exec`, not `/dev`.
- The bridge accepts messages only from `https://anandamravi.github.io`.
- Never commit API keys, tokens, or secrets.
- The original `AnandamRavi/Articulation_Role_Play` repository is not part of this project and must remain untouched.

## Current status

- [x] Existing Scenario Editor v2 source reviewed.
- [x] GitHub Pages interface separated from Apps Script-specific calls.
- [x] Apps Script iframe bridge added to the source.
- [ ] Copy updated backend and Bridge HTML into the Custom Roleplay Apps Script project.
- [ ] Deploy updated Apps Script version.
- [ ] Add deployment URL to `index.html`.
- [ ] Enable GitHub Pages and test all scenario actions end-to-end.
- [ ] Develop the spoken role-play engine as a later stage.
