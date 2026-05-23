# Deploying this site

This repository contains a static frontend in the `html/` folder and a small Node/Express server in `server/` that serves the frontend and exposes a simple API.

Quick local run

```
cd server
npm install
npm start
# open http://localhost:3000
```

Docker (build and run locally)

```
docker build -t scar-on-tt .
docker run -p 3000:3000 --env PORT=3000 --env DISCORD_WEBHOOK_URL=your_webhook_url scar-on-tt
```

Recommended hosts

- Railway (easy GitHub integration): push this repo to GitHub, create a new Railway project from the repo, set required environment variables (`DISCORD_WEBHOOK_URL`, optional `API_KEY`, `TIKTOK_CLIENT_KEY`, `TIKTOK_CLIENT_SECRET`, `TIKTOK_REDIRECT_URI`) in Railway, then deploy. Railway will provide a public URL you can share.
- Render / Fly / Render.com: similar process using the Dockerfile or direct Node deployment.
- If you do NOT need the Node server and only want the static `html/` site, you can use GitHub Pages or Netlify by publishing the `html/` folder.

What I added

- `Dockerfile` — builds the server + static site in a container.
- `.dockerignore` — keep image small.
- `README.md` — step-by-step deploy and run instructions.

If you want, I can:

- Create a GitHub repo and push these files (you'll need to authenticate).
- Walk through creating a Railway deployment and setting env vars and then return with the public URL.
- Or deploy to another provider you prefer.

Tell me which option you want me to complete and I will proceed.
