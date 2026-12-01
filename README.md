# Railway Telegram Link Controller

A Node.js + Express + Telegram Bot project configured for Railway deployment.

## Setup Steps
1. Create a new GitHub repository (e.g. `railway-tg-login-controller`).
2. Extract the ZIP archive and upload the contents (`server.js`, `package.json`, `railway.json`, `.gitignore`, `README.md`, and `public/index.html`) to the repository root.
3. Deploy the repository on Railway.
4. Generate a domain under **Settings > Networking** and set `PUBLIC_BASE_URL` in **Variables**.
5. Use `/start`, `/link`, `/slug <name>`, `/toggle`, and `/status` in Telegram.
