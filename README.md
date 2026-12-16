# St. Isidore Co-op Member Hub

This repository contains the standalone HTML member hub for St. Isidore Housing Co-operative.

## What's included in this update

- Existing searchable governing-document library and maintenance/member/board portal.
- A second **Ask AI a question** search field.
- Draft **Ethical conduct & confidentiality** clauses in the hub.
- This setup guide.

## Important: AI search needs a secure backend

The AI search interface is present but will not answer questions until a server endpoint is configured. The HTML expects:

- `COOP.aiEndpoint` to be an HTTPS endpoint.
- A `POST` JSON request: `{"question":"..."}`.
- A JSON response: `{"answer":"..."}`.
- The endpoint to call your chosen AI provider from the server, not from the browser.

**Never put an AI provider API key, secret, board code, or service credential in this HTML file or any public GitHub repository.** Store secrets in server-side environment variables or your hosting provider's secret manager. Configure CORS to allow only the deployed hub origin, apply rate limits, and avoid logging private member data. The current browser code sends only the text typed into the AI question box; members should not enter personal or confidential information.

The existing member/maintenance/board features also depend on a separately configured Google Apps Script backend (`COOP.appsScriptUrl`). Its implementation and deployment settings are not included in this HTML upload. The maintenance portal, member login, board actions, and document uploads therefore require that backend to be deployed and configured.

## Configure the hub

1. Open `St. Isidore Co-op Hub.html` in a code editor.
2. In the `COOP` settings object, set `appsScriptUrl` to the deployed Google Apps Script web app URL if that backend has been configured.
3. Set `aiEndpoint` to your secure HTTPS AI backend URL after you have deployed and tested it.
4. Replace the emergency maintenance placeholder with the co-op's approved contact details.
5. Test the hub using non-sensitive sample questions and test accounts before sharing it with members.

## Publish on GitHub Pages

1. Sign in at <https://github.com/>.
2. Select **New repository**. Name it `st-isidore-co-op-hub`.
3. Choose **Private** initially if the repository will contain internal documents or configuration. Do not commit private member records, financial records, board credentials, API keys, or confidential minutes. A GitHub Pages site is generally publicly accessible; do not assume a private repository makes the published website private.
4. Upload `St. Isidore Co-op Hub.html` and this `README.md`.
5. Rename the HTML file to `index.html` in the repository so GitHub Pages serves it as the home page.
6. Select **Settings → Pages**. Under the build/deployment section, choose **Deploy from a branch**, select the `main` branch and `/ (root)`, then save.
7. Wait for GitHub Pages to publish, then open the URL shown in **Settings → Pages**.
8. Test the public site in a private/incognito browser window. Confirm that no secrets or private member information are present.

## Before public launch

- Complete and secure the Apps Script backend; verify authentication and authorization on the server for every member and board action.
- Complete and secure the AI backend; validate input, enforce rate limits, and keep provider keys server-side.
- Decide whether the hub itself should be public. GitHub Pages is not suitable for confidential member-only content unless access is separately protected by a properly designed authentication layer.
- Review the ethics and confidentiality draft with the Board and qualified Alberta privacy/legal support, then formally approve it through the Co-operative's required process.
- Confirm document accuracy and replace any OCR text with official source documents where needed.
- Test mobile layout, accessibility, forms, privacy controls, and backup/recovery procedures.

## Draft policy notice

The ethics and confidentiality text in the hub is a proposed operating standard for review. It does not override the Co-operative's Articles, Bylaws, approved policies, or applicable Alberta law. It should not be treated as binding until formally reviewed and approved.
