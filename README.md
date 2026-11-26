# Dockerized CI/CD Pipeline with Jenkins

A complete CI/CD environment that runs entirely in Docker containers.
Jenkins and a private Docker registry are started with Docker Compose.
On every run the pipeline tests, builds, pushes and deploys a Flask app.

## Architecture

GitHub -> Jenkins (container) -> build image -> private registry (container) -> deployed app (container) -> smoke test

## Tech stack
Jenkins, Docker, Docker Compose, Docker Registry, Git/GitHub, Shell, Python (Flask, pytest), Linux

## Pipeline stages
1. **Checkout** - pull code from GitHub
2. **Test** - run pytest inside a virtual environment
3. **Build Image** - build a Docker image tagged with the build number and `latest`
4. **Push** - push both tags to the private registry (`localhost:5001`)
5. **Deploy** - replace the running container with the new image
6. **Smoke Test** - `curl` the `/health` endpoint

If any stage fails, the pipeline stops and nothing is deployed.

## Run it
```bash
docker compose up -d --build
docker logs jenkins          # copy the initial admin password
```
1. Open http://localhost:8080, install suggested plugins, create an admin user.
2. New Item -> Pipeline -> "Pipeline script from SCM" -> Git -> this repo -> branch `main` -> `Jenkinsfile`.
3. Build Triggers -> Poll SCM -> `H/5 * * * *` (optional).
4. Build Now, then open http://localhost:5000.

## Check the registry
```bash
curl http://localhost:5001/v2/flask-demo/tags/list
```

## Rollback
```bash
docker rm -f flask-app
docker run -d --name flask-app -p 5000:5000 localhost:5001/flask-demo:<older-build-number>
```

## Screenshots
Add your screenshots here (green pipeline, failed test run, registry tags, running app).

## Security note
Mounting the Docker socket and running Jenkins as root is for local learning only.
For production use an authenticated registry, a non-root Jenkins and separate build agents.
