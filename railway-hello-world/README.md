
# Railway Hello World Starter (Node, Flask, Static)

This repository contains **three minimal "Hello World" apps** ready to deploy on **Railway** in two ways:
1) **Direct from GitHub** (Railway builds the app with Nixpacks automatically), or  
2) **From Docker Hub** (CI builds an image and pushes to Docker Hub; Railway pulls & runs it).

> Pick **ONE** app to start (Node or Flask or Static), commit, and deploy. You can add the others later.

---

## 0) Prerequisites

- GitHub account
- Docker Hub account
- Railway account (https://railway.app)
- Git installed locally (optional but recommended)
- Docker Desktop (optional, only if you want to build/run locally)

---

## 1) Choose your app

- `node-express/` — Node.js + Express, listens on `process.env.PORT` (default 3000).
- `python-flask/` — Python + Flask, listens on `PORT` (default 8000).
- `static-site/` — Nginx serves a static `index.html` on port 80 (Docker only).

Each app folder includes a `Dockerfile` suitable for Railway.  
If you deploy **directly from GitHub** (without Docker), Railway will use **Nixpacks** and detect the app automatically (Node/Flask).

---

## 2) Push to your GitHub

1. Create a new **GitHub repo** (public or private).
2. Copy the contents of this starter into your repo (or upload the ZIP).
3. Commit & push.

---

## 3) Optional: Set up Docker Hub CI (build & push image)

This repo includes `.github/workflows/dockerhub.yml`.  
It builds an image for the **Node** app by default (you can switch to Flask or Static editing the workflow).

### Configure GitHub Secrets
In your GitHub repo, go to **Settings → Secrets and variables → Actions** and add:
- `DOCKERHUB_USERNAME` — your Docker Hub username
- `DOCKERHUB_TOKEN` — a **Personal Access Token** (Docker Hub → Account Settings → Security → New Access Token)

The workflow tags the image as `docker.io/<username>/railway-hello-world:latest`.

> To build a different app, edit the `context:` and `file:` in the workflow to point to `python-flask` or `static-site`.

---

## 4) Deploy to Railway (two paths)

### A) Deploy **from GitHub** (easiest)
1. On Railway, click **New Project → Deploy from GitHub Repo**.
2. Connect your repo and select it.
3. Railway will detect the app (Node or Flask). If you have multiple apps, set the **Root Directory** to the one you want (e.g., `node-express`).
4. Deploy.
5. When the URL is ready, open it — you should see **Hello from Express** or **Hello from Flask**.

> For Flask auto-detection, root folder should contain `requirements.txt` and the app is booted by `python app.py`.  
> For Node auto-detection, root folder should contain `package.json` and start script `node app.js`.

### B) Deploy **from Docker Hub image**
1. Ensure the GitHub Action ran and your image exists on Docker Hub (e.g., `docker.io/USER/railway-hello-world:latest`).
2. On Railway, click **New Project → Deploy from Docker**.
3. Choose **Docker Hub** and paste the image name.
4. Set **PORT** environment variable if needed (Node/Flask pick it automatically; Nginx static uses port 80).
5. Deploy and open the generated URL.

---

## 5) Local test (optional)

### Node
```bash
cd node-express
npm install
npm start
# open http://localhost:3000
```

### Flask
```bash
cd python-flask
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python app.py
# open http://localhost:8000
```

### Docker (Node example)
```bash
cd node-express
docker build -t hello-node .
docker run -p 3000:3000 -e PORT=3000 hello-node
# open http://localhost:3000
```

---

## 6) What screenshots to capture for evidence

1. **GitHub repo home** showing files committed.
2. **GitHub Actions run** (if using Docker Hub CI) showing success.
3. **Docker Hub repository** with the image and tag `latest`.
4. **Railway project dashboard** (Overview tab) showing a successful deployment.
5. **Railway deploy logs** (last lines) showing the app listening on a port.
6. **Public URL** in a browser showing the "Hello World" message.
7. **Railway variables page** if you configured any (e.g., `PORT`).

Paste the **links** to your GitHub repo, Docker Hub image, and Railway URL into your homework/report.

---

## 7) Troubleshooting

- **Deployment fails / no port detected**
  - Ensure your app listens on the port from environment (`process.env.PORT` in Node, `os.environ.get("PORT")` in Flask).
- **404 or bad gateway**
  - Check app logs in Railway (Deployments tab → Logs).
- **CI can’t push to Docker Hub**
  - Check that `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` are set correctly. Re-run the workflow.
- **Multiple apps in one repo**
  - In Railway, set the **Root Directory** to the folder you want (e.g., `node-express`).

Good luck & have fun!
