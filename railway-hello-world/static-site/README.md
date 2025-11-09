
# Static Site (Nginx)

This folder shows how to serve a static `index.html` with Nginx.

## Docker
```bash
docker build -t hello-static .
docker run -p 8080:80 hello-static
# http://localhost:8080
```

> Deploy to Railway via **Docker Hub** (recommended for static Nginx).
