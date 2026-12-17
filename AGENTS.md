# Repository conventions

- Keep each application stack in its own descriptively named Compose YAML file at the repository root, unless it belongs to an existing subdirectory.
- Store persistent container data in bind mounts under `${DOCKER_DIRECTORY}/<application>/`; avoid new Docker named volumes. Use other host paths only when the application needs them.
- Connect services that need access from the shared reverse proxy to the existing external `home-net` network. Prefer `expose` over publishing host ports when access is through that network.
- Keep databases and other supporting services on a stack-specific network when practical; attach the application to both networks when needed.
- Follow the existing Compose style and use environment variables for deployment-specific settings and secrets. Do not commit real credentials.
- Include required dependencies, persistent storage, and health-based startup ordering where appropriate. Check the application's upstream documentation for image-specific paths and settings.
- Validate changed Compose files with `docker compose config`, supplying placeholder environment values as necessary. Do not start or modify running stacks unless requested.
