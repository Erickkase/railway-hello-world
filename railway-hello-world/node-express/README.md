
# Node Express Hello World

## Run locally
```bash
npm install
npm start
# http://localhost:3000
```

## Deploy to Railway (GitHub)
- Root directory: `node-express`
- Start command: `node app.js` (from package.json)
- Port: uses env `PORT` or 3000

## Docker
```bash
docker build -t hello-node .
docker run -p 3000:3000 -e PORT=3000 hello-node
```
