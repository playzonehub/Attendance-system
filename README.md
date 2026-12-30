# GitHub Pages + Google Sheets QR Attendance

## Setup Google Apps Script
1. Visit https://script.google.com and create a New project.
2. Replace `Code.gs` with the supplied file and Save.
3. Run `setup()` once. Approve Google permissions. The execution log shows the new Google Sheet URL.
4. Deploy → New deployment → Web app.
5. Execute as **Me**; Who has access **Anyone**. Deploy and copy the `/exec` URL.

## Connect GitHub Pages
1. In `index.html`, replace `PASTE_YOUR_APPS_SCRIPT_WEB_APP_URL_HERE` with the copied `/exec` URL.
2. Upload `index.html` to the root of a GitHub repository.
3. Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.

## Use
- Open the GitHub Pages website on the office display.
- Click **Open admin QR view** and show the QR.
- Employees scan with Google Lens, enter their ID/name, and check in or out.
- Every attendance record is written to the same Google Sheet.
- The QR token is HMAC-signed by Apps Script and rotates at midnight Asia/Kolkata. Old QR codes are rejected.
- Admin can download Excel from Google Sheets using File → Download → Microsoft Excel (.xlsx).

## Notes
- Apps Script is free within Google's quotas.
- The web app is public so employees can submit without signing into Google. Keep the Sheet private.
- This basic version does not verify employee identity against a staff directory. A QR can still be photographed and shared during the same day, so it is not proof of physical presence.
- If you edit Code.gs after deployment, use Deploy → Manage deployments → Edit → New version → Deploy.
