# Secret Santa (static site)

- `index.html`  – employee login + reveal
- `admin.html`  – admin: upload Excel, run draw, download files (open at /admin)
- `assignments.json` – encrypted draw data (replace after each draw, then redeploy)

## Deploy
1. Change `ADMIN_PASSWORD` at the top of the script in `admin.html`.
2. Push to GitHub and import in Vercel (Framework: Other, no build command), or run `vercel --prod`.

## Run the draw
1. Open `/admin`, log in, upload the Excel file.
2. Click Generate, download `assignments.json` + credentials file.
3. Replace `assignments.json` in the project, redeploy.
4. Send each employee their Employee ID + Access Code.
