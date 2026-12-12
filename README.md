# SolarWatch server

The SolarWatch server is the optional, always-on half of the [SolarWatch app](https://github.com/bwrk85/SolarWatch-releases). It runs in Docker on a computer or NAS at home that stays on. It reads your solar, battery, EV charger and car around the clock and keeps the history, and the app shows its data from anywhere.

You don't need it to use the app. It helps if you want:

- history with no gaps when your phone is off or away,
- local inverters (Modbus on your home Wi-Fi) that keep working while you're out,
- chargers that report over OCPP, which only the server can receive.
- a password-protected dashboard in your web browser, with the same House view, graphs and Help as the app.

## Set it up

Follow **[docs/DEPLOY.md](docs/DEPLOY.md)**. It covers installing Docker and Portainer on Linux or Windows, making the two keys, creating the stack from [docker-compose.yml](docker-compose.yml), reaching the server from outside your home, and loading your settings from the app.

The image is public, so no GitHub account or token is needed:

```
ghcr.io/bwrk85/solarwatch-server:latest
```

It runs on x86-64 (Intel or AMD) computers and needs about 512 MB of memory.

## Updates

New versions are listed under [Releases](../../releases). Once the server is set up, the app's **Settings → App updates** can update it for you through Portainer, and it adds anything new that a version needs in the stack. You can also redeploy the stack in Portainer with **Re-pull image** switched on.

## Files here

| File | What it is |
| --- | --- |
| `docker-compose.yml` | The stack to paste into Portainer. |
| `.env.example` | The environment variables, for running with plain `docker compose`. |
| `docs/DEPLOY.md` | The setup guide. |
| `docs/API.md` | The server's API, for the curious. |
| `deploy/compose-changes.json` | What each version adds to the stack, read by the app's updater. |

These files are copied here from each release, so they always match the newest image.
