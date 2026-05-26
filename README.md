# Home Assistant VNC Kiosk

Firefox running in Docker, accessible via VNC — designed for viewing Home Assistant on a tablet or any VNC client. Tested on Raspberry Pi 5 (ARM64).

The idea: run the browser on a more powerful machine (e.g. Pi 5) and connect to it remotely from a low-power tablet, instead of running the browser on the tablet itself.

## Requirements

- Docker + Docker Compose
- VNC client (e.g. [AVNC](https://github.com/gujjwal00/avnc) on Android, RealVNC Viewer on desktop)
- Home Assistant running somewhere on your network

## Setup

```bash
git clone https://github.com/YOUR_USERNAME/ha-kiosk
cd ha-kiosk

cp .env.example .env
# edit .env with your HA URL and VNC password

docker compose up -d
```

## Configuration

Edit `.env`:

| Variable         | Description                        | Default              |
|------------------|------------------------------------|----------------------|
| `HA_URL`         | Your Home Assistant URL            | —                    |
| `VNC_PASSWORD`   | VNC connection password            | —                    |
| `DISPLAY_WIDTH`  | Browser resolution width           | `1024`               |
| `DISPLAY_HEIGHT` | Browser resolution height          | `600`                |
| `TZ`             | Timezone                           | `Europe/Warsaw`      |

Match `DISPLAY_WIDTH` x `DISPLAY_HEIGHT` to your tablet's screen resolution for best results.

## Connecting

| Method          | Address                        |
|-----------------|--------------------------------|
| VNC client      | `YOUR_HOST_IP:5900`            |
| Browser (noVNC) | `http://YOUR_HOST_IP:5800`     |

## What's included

- **Kiosk mode** — no address bar, no browser UI
- **Dark mode** — forced via Firefox preference (`prefers-color-scheme: dark`)
- **Memory cache** — 512 MB in-memory cache for faster page loads
- **Software WebRender** — stable rendering on ARM without GPU acceleration
- **4 GB shared memory** — prevents Firefox crashes under load

## Performance (Raspberry Pi 5)

Tested with Home Assistant dashboard:

| Browser  | CPU idle | Notes                          |
|----------|----------|--------------------------------|
| Firefox  | ~113%*   | Recommended                    |
| Chromium | ~257%*   | Better rendering, too expensive|

*On a 4-core CPU — Firefox uses ~28% of total capacity at idle.

## Managing the container

```bash
docker compose up -d      # start
docker compose down       # stop
docker compose restart    # restart
docker compose logs -f    # logs
```

## Notes

- Chromium (`jlesage/chromium`) was tested but uses ~2.5x more CPU at idle on ARM
- `shm_size: 4g` is important — Firefox crashes with less shared memory under load
- If VNC window doesn't fit your screen, enable "fit to window" / "scale" in your VNC client
