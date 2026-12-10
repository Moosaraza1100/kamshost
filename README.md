# Kamshost

Mobile-first frontend foundation for a Minecraft server hosting platform concept.

## Pages
- `index.html` — public landing page.
- `dashboard.html` — browser-local dashboard preview.
- `create-server.html` — Java/Bedrock configuration form saved in localStorage.

## Honest current state
These pages are frontend demos only. They do not create, start, stop, or host Minecraft servers. There is no connected server node, authentication, database, billing, console, live player count, or guaranteed ping. The setup form saves configuration only in the current browser.

## Deploy
Import this repository into Vercel as a static site (Framework Preset: Other; Build Command: blank; Output Directory: blank). The root `index.html` is the homepage.

## Production milestones
1. Connect the full Lovable application source and verify all routes/assets.
2. Add authentication and a database with private per-user records.
3. Provision Minecraft compute nodes and implement secure server lifecycle APIs.
4. Add console streaming, file storage, backups, monitoring, quotas and abuse controls.
5. Add billing only after infrastructure and support operations are ready.
