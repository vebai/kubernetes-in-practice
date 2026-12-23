# Chapter 1 — Prepare an application for Kubernetes

[All chapters](../../README.md#choose-your-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

**Success criteria:** All three endpoints respond; configured user is `1001:1001`; the incorrect port fails and corrected mapping restores HTTP.

**Where to run:** Your local terminal, repository root initially then `flask-app/`. Keep the image when finished. Run commands individually and compare outputs before advancing. 

**Goal:** Build the Flask image once, prove its endpoints respond, verify that the application runs without root privileges, and diagnose a deliberately incorrect port mapping.

**Starting state:** Docker Engine/Desktop and `curl` are working. Follow the [setup guide](../../docs/SETUP.md) if needed. Run commands from your **local terminal**, from the repository root unless `cd` is shown.

## Build and observe

```bash
# Change working directory to flask-app.
cd flask-app
# Build the specified application image from the supplied build context and tag it.
docker build -t flask-app:v1.0.0 .
# Set the local host port for the Docker lab.
HOST_PORT=5050
# Start the Flask container in the background, mapping a loopback-only host port to container port 5000.
docker run -d --name flask-app -p "127.0.0.1:${HOST_PORT}:5000" \
  -e APP_VERSION=v1.0.0 flask-app:v1.0.0
# List lab Flask containers and their state/port mappings.
docker ps --filter name=flask-app
# Read the container's configured runtime user.
docker inspect --format '{{.Config.User}}' flask-app
# Send an HTTP request to the local lab endpoint; fail on HTTP errors.
curl --fail http://127.0.0.1:5050/
# Send an HTTP request to the local lab endpoint; fail on HTTP errors.
curl --fail http://127.0.0.1:5050/healthz
# Send an HTTP request to the local lab endpoint; fail on HTTP errors.
curl --fail http://127.0.0.1:5050/readyz
```

Expected: the container is `Up`, its configured user is `1001:1001`, `/healthz` returns `{"status":"alive"}`, and `/readyz` returns `{"status":"ready"}`.

## Break, diagnose, repair

Remove the lab container, then deliberately use an incorrect **container port** (`5001` rather than `5000`):

```bash
# Stop and remove only the named, verified lab container; retain the image.
docker rm -f flask-app
# Run the lab container with the deliberately wrong internal port (5001).
docker run -d --name flask-app -p 127.0.0.1:5050:5001 flask-app:v1.0.0
# Test the deliberate incorrect port mapping; failure is expected.
curl --fail http://127.0.0.1:5050/healthz   # expected to fail
# List lab Flask containers and their state/port mappings.
docker ps --filter name=flask-app
# Show published host-to-container ports.
docker port flask-app
# Read application stdout/stderr for the lab container.
docker logs flask-app
```

The app still listens on port 5000. Repair **only** the mapping:

```bash
# Stop and remove only the named, verified lab container; retain the image.
docker rm -f flask-app
# Start the Flask container in the background, mapping a loopback-only host port to container port 5000.
docker run -d --name flask-app -p 127.0.0.1:5050:5000 flask-app:v1.0.0
# Send an HTTP request to the local lab endpoint; fail on HTTP errors.
curl --fail http://127.0.0.1:5050/healthz
# Stop and remove only the named, verified lab container; retain the image.
docker rm -f flask-app
```

Run commands individually, allowing time for Gunicorn to start before HTTP checks. If a check fails unexpectedly, inspect `docker logs flask-app` before removing the container. **Keep** the `flask-app:v1.0.0` image for Chapter 2. A port in use or Docker permissions error should be diagnosed before retrying.

## Optional automated validation

From the repository root, follow the [validation guide](../../validation/README.md). The local harness uses separate, disposable validation profiles; it may require earlier automated chapters before this checkpoint.

```bash
# Run the specified validation chapter(s); stop at the first unexpected failure.
bash validation/run.sh 01
```

A PASS covers automated checks only. Do not use the harness against production.

**Next:** [Chapter 2](../chapter-02-local-cluster/README.md).
