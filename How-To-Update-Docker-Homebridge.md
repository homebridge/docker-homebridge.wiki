# How to Update Docker Homebridge

This guide explains how to manually update the Homebridge Docker container to the latest version. The Homebridge Docker image does not update automatically, so you must pull the latest image and recreate the container. This guide assumes you set up docker-homebridge using the standard steps.

Each new image brings the latest Homebridge, Homebridge UI and Node.js versions that have been tested for Docker. If you update Homebridge, the Homebridge UI or Node.js from inside the container, those updates are replaced the next time you update the image.

## Prerequisites
- Docker and Docker Compose are installed. Docker Compose v2 uses the `docker compose` command (with a space). The old `docker-compose` command is no longer supported by Docker.
- You have a running Homebridge container set up as described in [Install Homebridge on Docker](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Docker).
- Back up your Homebridge storage folder (for example `./volumes/homebridge`) to prevent data loss. You can also make a backup from the Homebridge UI.

## Update Using Docker Compose
Follow these steps:

1. **Go to the folder that holds your `docker-compose.yml` file**:
   ```bash
   cd /path/to/your/folder
   ```
   Replace `/path/to/your/folder` with the folder that contains your `docker-compose.yml` file.

2. **Pull the latest image**:
   ```bash
   docker compose pull
   ```
   This downloads the latest `homebridge/homebridge:latest` image (or the tag set in your `docker-compose.yml`).

3. **Recreate and start the container**:
   ```bash
   docker compose up -d
   ```
   If a newer image was downloaded, this stops the existing container, recreates it with the new image, and starts it in the background.

4. **Optional: remove old images** to free up disk space:
   ```bash
   docker image prune
   ```

## Update Using Docker CLI (`docker run`)

If you started Homebridge with `docker run` instead of Docker Compose, pull the new image, remove the old container, then run the same `docker run` command you used before. Your settings are safe, because they are stored in the folder you mapped to `/homebridge`.

```bash
docker pull homebridge/homebridge:latest
docker stop homebridge
docker rm homebridge
# now run your original docker run command again
```

## Important Notes
- **Check the image tag**: Make sure your `docker-compose.yml` or `docker run` command uses `homebridge/homebridge:latest` for the latest stable version. You can also use a dated tag (for example `homebridge/homebridge:2026-10-30`) if you need to stay on one release. See [Image Variants](https://github.com/homebridge/docker-homebridge/wiki#image-variants) for all tags.
- **32-bit ARM devices**: Images are moving to Ubuntu 26.04, which drops 32-bit ARM (`arm32v7`). If your device runs a 32-bit operating system, move to a 64-bit operating system to keep getting updates.
- **Configuration changes**: Check the [Homebridge Docker README](https://github.com/homebridge/docker-homebridge) for any changes to settings or environment variables.
- **Troubleshooting**: If the container fails to start, check the logs with `docker compose logs -f` (or `docker logs homebridge`).
- **Automatic updates**: Tools like Watchtower that update containers automatically are not recommended. Use them at your own risk.

For more details, see the [Homebridge Docker GitHub repository](https://github.com/homebridge/docker-homebridge).
