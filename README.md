# Push-to-Deploy on Huawei Cloud

A React + Express app with a **fully automated deployment pipeline**: every push to `main` builds the frontend, ships the code to a Huawei Cloud ECS server, restarts the API with PM2 and serves the new build through Nginx. No manual SSH, no FTP.

The app itself is deliberately small (a to-do list) so the focus stays on the pipeline and the server setup.

## How a deploy works

```
git push origin main
        │
        ▼
GitHub Actions (ubuntu-latest)
  1. Check out the code
  2. npm install + npm run build   →  client/dist
  3. SCP the project to the server →  /var/www/myapp
  4. SSH into the server:
       • npm install in /server
       • pm2 restart api-server  (or start it the first time)
       • replace /var/www/html with the new client/dist
       • restart Nginx
        │
        ▼
Huawei Cloud ECS
  Nginx  →  serves the React build
  PM2    →  keeps the Express API (port 5000) running
```

The workflow is in [.github/workflows/deploy.yml](.github/workflows/deploy.yml).

## Stack

| Layer | Tech |
|---|---|
| Frontend | React 19, Vite |
| Backend | Node.js, Express 5 (REST, in-memory store) |
| CI/CD | GitHub Actions, appleboy/scp-action, appleboy/ssh-action |
| Hosting | Huawei Cloud ECS (Linux), Nginx, PM2 |

## API

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/api/todos` | List to-dos |
| `POST` | `/api/todos` | Create `{ text }` |
| `PUT` | `/api/todos/:id` | Toggle `{ completed }` |
| `DELETE` | `/api/todos/:id` | Delete |

## Set up your own pipeline

1. Create an ECS instance on Huawei Cloud and install Node.js, PM2 and Nginx.
2. In the GitHub repo, go to **Settings → Secrets and variables → Actions** and add `HOST`, `USERNAME` and `PASSWORD`.
3. Push to `main`. The Actions tab shows each step live.

## Run it locally

```bash
cd server && npm install && npm run dev     # API on http://localhost:5000
cd client && npm install && npm run dev     # React on http://localhost:5173
```

## What I'd add next

- SSH key authentication instead of a password secret
- A health check after deploy, with automatic rollback if it fails
- A database in place of the in-memory store
- Build once and deploy only `client/dist` and `server/`, rather than copying the whole repo

---

Built by [Iruesiri Igho-Iggue](https://github.com/ighoiggueiruesiri) · [Portfolio](https://www.resourcexity.com/portfolio)
