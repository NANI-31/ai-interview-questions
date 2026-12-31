# Docker — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What is the difference between a Docker image and a Docker container?

**Answer**  
A Docker image is an immutable, read-only template containing the application code, runtime, libraries, and configuration needed to run software. A container is a live, isolated running instance created from that image, with a thin writable layer on top. You can launch many independent containers from a single image without modifying the underlying image itself.

## 2. What happens under the hood when you run `docker run` on an image that is not stored locally?

**Answer**  
The Docker client sends a request to the Docker daemon, which checks its local image cache and pulls any missing layers from the configured registry (such as Docker Hub). After verifying and extracting the layers, the daemon creates a writable container layer, sets up namespaces and cgroups for isolation, attaches networking, and executes the image's default command.

## 3. How does Docker layer caching work, and how should you order instructions in a `Dockerfile` to speed up builds?

**Answer**  
Each `RUN`, `COPY`, and `ADD` instruction creates a cached filesystem layer; once a layer changes, Docker invalidates it and rebuilds every subsequent layer. Put rarely changing steps first (base image, OS packages, dependency manifests, install) and frequently changing application code last so routine code edits skip reinstalling dependencies.

```dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
```

## 4. What is the difference between `COPY` and `ADD` in a `Dockerfile`?

**Answer**  
`COPY` simply copies local files or directories into the image, making its behavior predictable and transparent. `ADD` does the same but also auto-extracts local tar archives and can fetch remote URLs. Prefer `COPY` by default, and reserve `ADD` strictly for local compressed archives you intentionally want unpacked during the build.

## 5. What is the difference between `CMD` and `ENTRYPOINT` in a `Dockerfile`?

**Answer**  
`ENTRYPOINT` defines the fixed executable a container runs, while `CMD` supplies default arguments to that executable or a default command when no `ENTRYPOINT` is set. Passing extra arguments to `docker run` overrides `CMD` completely, whereas they are appended to `ENTRYPOINT`. Always use the exec JSON form (`["uvicorn", ...]`) so signals reach the process properly.

## 6. How do multi-stage builds reduce Docker image size and improve security?

**Answer**  
Multi-stage builds use one stage with compilers, SDKs, or Node build tools to compile artifacts, then copy only the final runtime output into a clean, minimal final image. This discards build caches, source files, and dev dependencies, shrinking image size for faster pulls and sharply reducing the attack surface in production.

```dockerfile
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:1.27-alpine
COPY --from=build /app/dist /usr/share/nginx/html
```

## 7. What is the purpose of a `.dockerignore` file, and what should you put in it?

**Answer**  
`.dockerignore` excludes unnecessary or sensitive files from the build context sent to the Docker daemon before building. Without it, builds become slower, caches bust unnecessarily, and secrets can leak into image layers. Exclude `.git`, `.env`, `node_modules`, `__pycache__`, `.venv`, build artifacts, logs, and local datasets you do not need inside the image.

## 8. What is the difference between Docker bind mounts, named volumes, and `tmpfs` mounts?

**Answer**  
Named volumes are managed by Docker and are best for persistent database data or shared state across container restarts. Bind mounts map a specific host path directly into the container, making them ideal for local development live-reload. `tmpfs` mounts live purely in host memory and vanish on stop, fitting ephemeral sensitive data or fast scratch files.

## 9. How does container networking work across bridge, host, and `none` network drivers?

**Answer**  
The default `bridge` driver isolates containers on a private virtual network; custom user-defined bridge networks also enable automatic DNS resolution by service name. `host` removes network isolation so the container shares the host's IP and ports directly (faster, but higher port-conflict risk). `none` disables networking entirely for isolated batch or offline security workloads.

## 10. Why should you avoid running a containerized application as the `root` user, and how do you switch to a non-root user?

**Answer**  
Processes run as `root` inside a container by default, which dramatically increases blast radius if an attacker breaks out of the application or mounts a host path. Create a dedicated unprivileged user, ensure it owns only the directories it needs, and switch with `USER` before starting the app.

```dockerfile
RUN addgroup --system app && adduser --system --ingroup app app
WORKDIR /app
COPY --chown=app:app . .
USER app
```

## 11. How do you pass configuration and secrets safely to a Docker container without baking them into the image?

**Answer**  
Never hardcode API keys or credentials inside a `Dockerfile` or copy `.env` into image layers, because anyone with image access can inspect them. Inject non-sensitive config with runtime environment variables (`-e` or `--env-file`) and mount sensitive credentials via orchestrator secrets or Docker BuildKit `--mount=type=secret` during builds so nothing persists in image history.

## 12. What is the difference between `ENV` and `ARG` in a `Dockerfile`?

**Answer**  
`ARG` defines build-time variables available only during `docker build` (such as a Python version or build flag) and is gone once the image is built. `ENV` persists into the running container environment and can also be overridden at runtime with `-e`. Never pass secret keys via `ARG`, because values can still appear in `docker history`.

## 13. How would you write a lean, production-ready `Dockerfile` for a FastAPI Python application?

**Answer**  
Use a pinned slim base image, install dependencies before copying source code to maximize caching, disable pip caching and bytecode buffering, run as a non-root user, and expose the ASGI port. Start `uvicorn` in exec form bound to `0.0.0.0` so traffic from outside the container can reach it.

```dockerfile
FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt \
    && adduser --system --no-create-home app
COPY --chown=app:app . .
USER app
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

## 14. How do `HEALTHCHECK` and `restart` policies work together to keep services resilient?

**Answer**  
A `HEALTHCHECK` probes the application (for example, hitting `/health`) so Docker distinguishes a running process from a hung or broken one, marking it `healthy` or `unhealthy`. Note that `restart: unless-stopped` restarts crashed containers, not merely `unhealthy` ones — orchestrators (Kubernetes, Swarm) or Compose `depends_on: condition: service_healthy` act on health status.

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health')" || exit 1
```

## 15. How do you use Docker Compose to run a multi-service stack like a React frontend, FastAPI backend, and database?

**Answer**  
Define each service in `compose.yaml` with its build context or image, ports, environment variables, named volumes, and health checks. Compose automatically puts all services on one shared bridge network where the backend reaches Postgres at `db:5432` by service name, and `depends_on` waits for the database health check before starting the API.

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD:?set DB_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 5
  api:
    build: ./backend
    ports: ["8000:8000"]
    depends_on:
      db:
        condition: service_healthy
volumes:
  pgdata:
```

## 16. How do you debug a container that exits immediately or returns unexpected errors at runtime?

**Answer**  
Start by checking container exit codes and logs to see the exact startup failure, then inspect mounts, environment variables, and ports. If a container dies before you can attach, override its entrypoint with a shell to test commands interactively against the same image and environment.

```bash
docker ps -a
docker logs --tail=100 <container>
docker inspect <container> --format='{{json .State}}'
docker run --rm -it --entrypoint /bin/sh <image>
```

## 17. What is the difference between `docker stop` and `docker kill`, and why does signal handling (`PID 1`) matter?

**Answer**  
`docker stop` sends `SIGTERM` for graceful shutdown (letting servers finish in-flight requests and close DB connections) and falls back to `SIGKILL` after a grace period (default 10s), while `docker kill` sends `SIGKILL` immediately. Shell-form `CMD` wraps the app inside `/bin/sh -c`, swallowing `SIGTERM`; exec-form `CMD` or `--init` (`tini`) ensures clean signal forwarding.

## 18. How do you inspect disk usage and clean up unused images, containers, volumes, and build cache safely?

**Answer**  
Use `docker system df` first to see whether space is consumed by images, stopped containers, volumes, or build cache. Prune targeted categories instead of blindly running `docker system prune --volumes`, because removing volumes permanently deletes local database state.

```bash
docker system df
docker container prune
docker image prune
docker builder prune
```

## 19. How do you choose a base image (such as `python:3.12-slim` vs. `alpine` vs. full Debian) for a Python ML or AI service?

**Answer**  
For Python ML/AI workloads using NumPy, Pandas, PyTorch, or scikit-learn, `python:3.12-slim` (Debian-based `glibc`) is usually the best default because prebuilt wheels install cleanly and quickly. `alpine` (`musl` libc) is tiny for simple Go or static Node apps, but often forces slow source compilation and breaks binary Python wheels.

## 20. How do you pin versions and tag images cleanly for reproducible deployments and rollbacks?

**Answer**  
Avoid deploying `:latest` in production because it is mutable and hides which code version is actually running, making rollbacks error-prone. Pin base images to specific minor versions (or SHA-256 digests for strict immutability), and tag your own builds with the Git commit SHA or semantic version so any release can be reproduced or reverted deterministically.

```bash
docker build -t myapp/api:$(git rev-parse --short HEAD) .
```
