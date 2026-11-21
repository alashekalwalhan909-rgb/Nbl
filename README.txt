TAC – The Auto Community Group · Website
=========================================
Files (keep them together in one folder):
  index.html     – the complete website (CSS + JS embedded)
  tac-film.mp4   – your homepage film, re-encoded for smooth scroll scrubbing
  content.json   – OPTIONAL: exported from the admin panel to publish edits to all visitors

Deploy on Netlify:
  1. Go to app.netlify.com → Add new site → Deploy manually.
  2. Drag this whole folder (not just index.html) onto the upload area.
  3. Done. To update later: Site → Deploys → drag the folder again.

Admin: click the TAC logo (top-left) 5 times quickly, enter the password.
Admin edits are saved in that browser only. To publish them for everyone:
Admin → Backup & publish → Export → rename the file to content.json →
put it in this folder → redeploy the folder on Netlify.
