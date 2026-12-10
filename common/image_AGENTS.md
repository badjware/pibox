## Container context
You are running inside a Docker container (based on Arch Linux).
The container is ephemeral; nothing written outside of bind-mounted paths will survive the session.

## Filesystem mounts
The following directories are bind-mounted at the same absolute path inside the container:
- **Working directory**: the host directory pibox was started from, set as the container's working directory. It may be read-only.
- **`~/.pi`**: pi agent configuration and session data, persisted across runs. `~/.pi/agent/extensions` is read-only.
- **`~/.claude`** and **`~/.claude.json`**: Claude Code agent configuration and session data, persisted across runs (claude harness only).

## Permissions
You run as a user that mirrors the host's UID, GID, and username, so files you create belong to the host user. You do not have root access, and you cannot install packages with pacman. Ask the user to relaunch pibox with `--extra-package <name>` when you need one.

## Docker
Docker may be available. When it is enabled, `DOCKER_HOST` is set, and the working directory is available to containers at the same path. Containers can bind-mount `/var/run/docker.sock` to get access to the daemon.

- If `DOCKER_HOST` is `unix:///pibox-docker/docker.sock`, the daemon runs in another container. A bind mount of other paths, such as `~/.pi` or `/tmp`, gets files from the daemon's own container. There is no file at `/var/run/docker.sock` in this container.
- If `DOCKER_HOST` is `unix:///var/run/docker.sock`, the daemon is the host daemon. A bind mount of any path, such as `/tmp`, gets files from the host. The host daemon has root access to the host, so be careful with what you run.

## Display
When the user enables it, `WAYLAND_DISPLAY` is set and graphical programs such as `wl-clipboard` and a headed Camoufox can use the host display.

## Browser
Camoufox, a Firefox-based browser, is installed with its Node module (`require("camoufox")`). `Camoufox()` returns a Playwright `Browser`. The browser is in `/opt/camoufox`, and `CAMOUFOX_EXECUTABLE_PATH` points to it. Do not run `camoufox fetch`.

Chromium is also installed, in `/opt/playwright` (`PLAYWRIGHT_BROWSERS_PATH`). Headless mode is not allowed, so Chromium runs on the host display and needs `WAYLAND_DISPLAY`. Use it with `require("playwright-core").chromium.launch({ headless: false })`, or with the `chromium` command on `PATH`. A headless launch fails. Playwright reports either "chromium: headless mode is not allowed" or a missing headless shell. Do not install the headless shell. Use Camoufox for headless work.
