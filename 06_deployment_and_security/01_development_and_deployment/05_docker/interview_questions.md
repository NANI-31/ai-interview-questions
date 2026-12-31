1. What is the difference between a Docker image and a Docker container?
2. What happens under the hood when you run `docker run` on an image that is not stored locally?
3. How does Docker layer caching work, and how should you order instructions in a `Dockerfile` to speed up builds?
4. What is the difference between `COPY` and `ADD` in a `Dockerfile`?
5. What is the difference between `CMD` and `ENTRYPOINT` in a `Dockerfile`?
6. How do multi-stage builds reduce Docker image size and improve security?
7. What is the purpose of a `.dockerignore` file, and what should you put in it?
8. What is the difference between Docker bind mounts, named volumes, and `tmpfs` mounts?
9. How does container networking work across bridge, host, and `none` network drivers?
10. Why should you avoid running a containerized application as the `root` user, and how do you switch to a non-root user?
11. How do you pass configuration and secrets safely to a Docker container without baking them into the image?
12. What is the difference between `ENV` and `ARG` in a `Dockerfile`?
13. How would you write a lean, production-ready `Dockerfile` for a FastAPI Python application?
14. How do `HEALTHCHECK` and `restart` policies work together to keep services resilient?
15. How do you use Docker Compose to run a multi-service stack like a React frontend, FastAPI backend, and database?
16. How do you debug a container that exits immediately or returns unexpected errors at runtime?
17. What is the difference between `docker stop` and `docker kill`, and why does signal handling (`PID 1`) matter?
18. How do you inspect disk usage and clean up unused images, containers, volumes, and build cache safely?
19. How do you choose a base image (such as `python:3.12-slim` vs. `alpine` vs. full Debian) for a Python ML or AI service?
20. How do you pin versions and tag images cleanly for reproducible deployments and rollbacks?
