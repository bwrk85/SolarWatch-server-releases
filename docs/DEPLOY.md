# Deploying the SolarWatch server

This guide runs the server in Docker, managed with Portainer, and makes it
reachable for the app through a Cloudflare tunnel, so no router ports are
opened. Once Docker and Portainer are running, it takes about 20 minutes.

**Running Home Assistant OS?** You can install the server as a Home Assistant
add-on instead and skip Docker and Portainer: see
[Home Assistant add-on](#home-assistant-add-on). To get SolarWatch's figures
into Home Assistant from a Docker install, see
[Home Assistant sensors (MQTT)](#home-assistant-sensors-mqtt-optional).

## What you need

- **A computer that stays on**, with an x86-64 (Intel or AMD) or 64-bit ARM
  processor: a Linux PC or server, a mini PC, a NAS that runs Docker, a
  Windows PC, or a Raspberry Pi 4 or 5 running a 64-bit OS. The same image
  works on all of them: Docker pulls the right version by itself.
  The server needs about 512 MB of memory and a little disk space. For a box
  that only runs Docker, Portainer, the server and cloudflared, 2 GB of memory
  is enough and 4 GB is comfortable. On a Raspberry Pi, use an SSD (USB or
  NVMe) rather than an SD card: the database is written every few seconds,
  which wears SD cards out.
- **Docker** with **Portainer CE** to manage it. [Step 0](#0-set-up-docker-and-portainer)
  shows how to install both on Linux or Windows. Plain `docker compose`
  works too if you prefer the command line.
- **A Cloudflare account with a domain**, to reach the server from outside
  your home without opening router ports. Optional: at home the app can use
  the server's local address.

What you end up with:

```
SolarWatch app ──HTTPS──▶ Cloudflare (Access checks the service token)
                              │  tunnel
                              ▼
               cloudflared container on your Docker host
                              │  http, inside your network
                              ▼
               solarwatch-server container :8080 ──▶ your inverters, batteries and
                       │                              chargers on your home network,
                       ▼                              and their cloud accounts
             data folder (database, logs, backups)
```

In this guide, **your Docker host** is the computer running Docker, and
**its address** is its IP address on your home network, such as
`192.168.1.10` (`ip addr` on Linux, `ipconfig` on Windows, or your router's
list of devices).

## 0. Set up Docker and Portainer

Skip this if you already have Docker and Portainer running.

### On Linux

These steps suit Ubuntu, Debian and most other distributions.
On a Raspberry Pi 4 or 5, install **Raspberry Pi OS Lite (64-bit)** with
Raspberry Pi Imager (the 32-bit OS won't run the server), boot it from an
SSD if you can, then follow the same steps.

1. Install Docker with its official script, then let your user run it:

   ```sh
   curl -fsSL https://get.docker.com | sudo sh
   sudo usermod -aG docker $USER
   ```

   Log out and back in, then check it with `docker run --rm hello-world`.
   Docker starts by itself after a reboot.

2. Start Portainer CE:

   ```sh
   docker volume create portainer_data
   docker run -d --name portainer --restart=always \
     -p 9443:9443 \
     -v /var/run/docker.sock:/var/run/docker.sock \
     -v portainer_data:/data \
     portainer/portainer-ce:lts
   ```

3. Open `https://<your Docker host's address>:9443` in a browser, accept the
   self-signed certificate warning, and create the admin user within a few
   minutes of starting it (Portainer stops waiting after that; run
   `docker restart portainer` if it does). Choose **Get Started** to manage
   the local Docker.

On a NAS, use its own app centre or package manager to install Docker
(often called Container Manager or Container Station), then start Portainer
from its SSH prompt as in step 2, or install it from the app centre if offered.

### On Windows

1. Install **Docker Desktop** from [docker.com](https://www.docker.com/products/docker-desktop/).
   Let it use WSL 2 when asked (it installs it if needed), then restart.
2. Open Docker Desktop, finish its first-run steps, and in **Settings >
   General** switch on **Start Docker Desktop when you sign in**, so the
   server comes back after a reboot. The server only runs while you're
   signed in and the PC is awake, so set Windows not to sleep.
3. Start Portainer CE from PowerShell:

   ```powershell
   docker volume create portainer_data
   docker run -d --name portainer --restart=always -p 9443:9443 `
     -v /var/run/docker.sock:/var/run/docker.sock `
     -v portainer_data:/data portainer/portainer-ce:lts
   ```

4. Open `https://localhost:9443`, accept the certificate warning and create
   the admin user, as for Linux.
5. Create a folder for the server's data, such as `C:\solarwatch`. In step 5
   you'll write it as `C:/solarwatch` in the compose file.

If Windows Firewall asks about Docker, allow it on private networks, so the
app and your devices can reach the server from your home network.

## 1. Make the two keys

The server needs two random values. Make them on any computer with
`openssl rand -base64 33`, or in a password manager (32+ characters, letters
and digits). Store both in your password manager.

| Name | What it's for |
| --- | --- |
| `SW_API_KEY` | The app sends it with every request. If it leaks, change it and update the app. |
| `SW_SECRET_KEY` | Encrypts the passwords, API keys and tokens the server stores. **Keep it safe**: without it the stored passwords can't be read and must be entered again. Never change it on a running server. |

If you start the server without them, its log says what's missing and prints
a freshly generated value you can use.

## 2. Create the data folder

Pick a folder on your Docker host for the server's database, logs and
backups, for example `/opt/solarwatch` on Linux or `C:\solarwatch` on
Windows, and create it. Include it in whatever backs up that computer.

On Linux the container runs as an ordinary user, not root: user `1000` and
group `1000` unless you set `PUID` and `PGID` (the first user on most Linux
systems is 1000). To use your own account, run `id` and use the `uid` and
`gid` numbers it shows. If you get it wrong nothing breaks: the container
fixes the folder's ownership to whatever `PUID`/`PGID` say when it starts.
On Windows you can leave these alone.

## 3. The server image

The server image is public: `ghcr.io/bwrk85/solarwatch-server:latest`. Docker
and Portainer pull it without any account or token, so there's nothing to do
in this step. The compose file already names it.

## 4. Get the compose file ready

Open [`docker-compose.yml`](../docker-compose.yml) and change the lines
marked **CHANGE ME**:

| Line | Change it to |
| --- | --- |
| `- /opt/solarwatch:/data` | the folder from step 2, left of the colon, such as `C:/solarwatch` on Windows. Leave `:/data`. |
| `- "8787:8080"` | only if port 8787 is already used on your Docker host: change the number left of the colon. |

### About the `${...}` entries

Some values in the file look like `${SW_API_KEY}` or `${TZ:-UTC}`. Docker
fills these in from the stack's **Environment variables** in Portainer (or
a `.env` file next to the compose file when using the command line).
`${TZ:-UTC}` means "use `UTC` if `TZ` isn't set". Adding the same name under
the compose file's own `environment:` section does **not** fill them in.

Keeping the keys in Portainer's Environment variables rather than in the
compose text means they don't end up in a copy you paste or share, and the
in-app updater can add new variables there. If you'd rather keep everything
in the text, replace a whole `${...}` with its value, and never commit or
share that copy.

## 5. Create the stack

In Portainer: **Stacks > Add stack**.

1. Name: `solarwatch`.
2. Build method: **Web editor**, and paste in your edited compose file.
3. Under **Environment variables**, add:

   | Name | Value |
   | --- | --- |
   | `SW_API_KEY` | from step 1 |
   | `SW_SECRET_KEY` | from step 1 |
   | `TZ` | your time zone, for example `Australia/Sydney` (`UTC` if left out) |
   | `PUID` / `PGID` | optional, from step 2 |
   | `SW_LOG_LEVEL` | optional: `ERROR`, `WARN`, `INFO` (default), `DEBUG` or `TRACE`; see [Logs](#logs) |
   | `SW_LOG_DIR` | optional: where the logs are saved (default `/data/logs`); see [Keeping logs somewhere else](#keeping-logs-somewhere-else) |

4. **Deploy the stack.** Open the container's logs: you should see
   `SolarWatch server x.y.z on port 8080` and `Starting pollers: nothing set up yet`.

Check it from a computer at home: `http://<your Docker host's address>:8787/health`
should show `{"ok":true,...}`.

**Trying it at home first?** You can stop here: steps 6 and 7 (Cloudflare) are
only for reaching the server from outside your home. In the app, open
Settings > SolarWatch server and enter `http://<your Docker host's address>:8787`
(for example `http://192.168.1.10:8787`) with your API key, then tap
**Test connection**. Plain `http://` is fine on your home network; the app
shows a warning if an `http://` address points somewhere on the internet.
App versions up to 0.6.0 refuse plain `http://` with "CLEARTEXT communication
… not permitted": update the app, or use the web interface in a browser at the
same address until then.

**Without Portainer:** put the edited `docker-compose.yml` and a `.env` file
(copied from [`.env.example`](../.env.example), with your keys) in one folder,
and run `docker compose up -d`.

## 6. Point the Cloudflare tunnel at it

In the Cloudflare dashboard: **Zero Trust > Networks > Tunnels**, open your
tunnel and add a **public hostname** (newer dashboards call it a
**published application route**):

- Subdomain: for example `solarwatch`, on your domain.
- Service type **HTTP**, URL:
  - `solarwatch-server:8080` if your cloudflared container is on the
    `solarwatch` Docker network (in Portainer: **Containers > cloudflared >
    Connected networks > Join network > solarwatch**). This is the tidiest:
    you can then remove the `ports:` lines from the stack.
  - otherwise `<your Docker host's address>:8787`.

Leave TLS to Cloudflare; the server itself speaks plain HTTP inside your network.
Open `https://solarwatch.<your domain>/health` to check.

## 7. Lock the hostname down with Cloudflare Access (recommended)

This stops anything but the app from even reaching the server. Cloudflare
moves these pages around, so both the older and newer menu names are given.

1. **Create a service token.** Zero Trust > **Access > Service Auth > Service
   Tokens** (newer dashboards: **Access controls > Service credentials >
   Service Tokens**) > **Create Service Token**. Name it `SolarWatch app` and
   pick a duration (a year is the default).
2. **Copy the Client ID and Client Secret straight away.** The secret is
   shown only once, right after the token is created. If you lose it,
   refresh the token on the same page (or create a new one) and enter the
   new secret in the app.
3. **Create the Access application.** Zero Trust > **Access > Applications**
   (newer: **Access controls > Applications**) > **Add an application >
   Self-hosted**, with the `solarwatch.<your domain>` hostname.
4. **Add a Service Auth policy.** On that application, add a policy whose
   **Action is Service Auth** (not Allow) and include the `SolarWatch app`
   service token. Without it, Cloudflare answers the app with its login page,
   which the app reports as "The server answered with a web page". (To use
   the web interface in a browser as well, add a second policy as described
   under [Web interface](#web-interface-optional) below.)
5. **In the app:** Settings > SolarWatch server > switch on **Cloudflare Zero
   Trust (Access)** and enter the client ID and secret. The app sends them as
   the `CF-Access-Client-Id` and `CF-Access-Client-Secret` headers, and its API
   key as `X-Api-Key`.

Optionally, have the server double-check that requests really came through
Access. Add these to the stack's environment variables and redeploy:

| Name | Where to find it |
| --- | --- |
| `SW_CF_ACCESS_TEAM_DOMAIN` | Zero Trust > **Settings > Team name and domain**, for example `yourteam.cloudflareaccess.com`. Enter it **without** `https://`. |
| `SW_CF_ACCESS_AUD` | Open the Access application > **Additional settings > AUD tag**. It's a 64-character code. It is **not** the Application ID shown under Application details (a shorter value with dashes). |

With these set, a request without a valid Access token is refused even if it
has the right API key, for example from inside your network on port 8787.
`SW_CF_ACCESS_WEB=false` (optional) takes the web dashboard out of this check;
see [Web interface](#web-interface-optional).

| The app says | What it means |
| --- | --- |
| The server answered with a web page | Access didn't accept the token: check the Service Auth policy (step 4 above) and the ID and secret in the app. |
| Cloudflare Access refused the request | The client ID or secret is wrong, or the token expired or was revoked. |
| Cloudflare Access token is for another application | `SW_CF_ACCESS_AUD` is wrong: use the AUD tag from Additional settings, not the Application ID. |
| Cloudflare Access token is for another team | `SW_CF_ACCESS_TEAM_DOMAIN` is wrong: use `yourteam.cloudflareaccess.com`, no `https://`. |
| Missing Cloudflare Access token | The request didn't go through Cloudflare (for example port 8787 at home) while the server checks Access. Use the Cloudflare address. |

## Web interface (optional)

The server can show a dashboard in your browser: the app's animated House
view (or the Flow or Overview choice) with live figures and the battery on
its **Home** page, the car and charger on **Car**, graphs by day, 3 days, week or month (power as lines, columns
or bars, with EV and Battery %) and what was used overnight, from sunset to
sunrise, on **Trends**, how each source
is doing and a CSV download of your history on **Details**, and all of the
app's Help topics (in folding sections, with search by brand, model or keyword). Its **Settings** page has the same settings as the app's
Settings tab (every system, the SolarEdge and Tesla sign-ins, tariffs,
location, Home Assistant (MQTT), log levels, and the Installer section), so
you can set the server up and run it without the Android app, for example
from an iPhone. Every app connected to the server picks up a change within
seconds. Passwords, keys and tokens are never sent to the browser, only
whether they're set.

To connect the Android app on a phone, tablet or wall console without typing
the API key, open **Settings > Server > Share connection with an app**, enter
the web password (and the app's Cloudflare Access client ID and secret if you
use Access), press **Show QR code**, and tap **Scan QR code** in the app. The
code holds the API key, so only show it to your own devices; it hides itself
after two minutes. A phone that's already connected can show the same code
(Settings > SolarWatch server > Share connection).

Logs, settings backups, the full data export and import, and server updates
still need the app's API key. Anyone with the web password can change the
settings, so treat it like the API key. To keep the browser to reading only,
set `SW_WEB_READ_ONLY` to `true` in the stack (and the
`SW_WEB_READ_ONLY: ${SW_WEB_READ_ONLY:-false}` line in the compose file, which
an in-app server update adds for you): the Settings page then disappears.

### Add it to your home screen

The web interface installs like an app and opens full screen with its own
icon. Nothing is stored on the phone besides the sign-in.

- **iPhone or iPad:** open the address in **Safari**, tap **Share**, then
  **Add to Home Screen**. The home screen app has its own sign-in, separate
  from Safari's, so sign in once more there.
- **Android:** open it in **Chrome** and tap **Install** when the page offers
  it, or **⋮ > Add to Home screen**.

Behind Cloudflare Access, sign in to Cloudflare in the browser first; the app
icon then opens straight to SolarWatch until the Access session ends.

The House view is a photograph of one house. It fades between dawn, day, dusk
and night pictures, with each reading (Selling, Solar, Buying, EV, Battery,
Home) in a bordered card and the energy flows moving along the cables. On a
narrow screen it switches to a taller portrait picture with the cards over its
top and bottom. The time of day follows the sun at the location saved in the
app's settings (Settings > App > Sunrise and sunset): dawn from first light
(the sun 6 degrees below the horizon) to sunrise, day until sunset, dusk until
last light, then night, with the Milky Way, the moon in its real phase and the car's lights
and lamps on in the dark. It only shows what you have: without an EV charger the car, the wall charger, and the EV card and line are left out, and without a battery the battery under the inverter, its card and its line are too. The location itself isn't sent to the browser, only
the time of day (`sky.phase`) and the moon's phase. Without a location, night
is guessed from the solar output. It needs nothing extra in the stack: its
pictures are inside the image.

The House view also shows blood moons (total lunar eclipses), solar eclipses
and the International Space Station when they can be seen from the saved
location, with a label giving the times (in the server's time zone). Eclipses
are worked out by the server itself. For the space station it downloads the
orbit from CelesTrak (celestrak.org; free, no account) at most twice a day,
keeps it in the data folder (`iss.tle`) and sends nothing about you, so the
Docker host needs outbound HTTPS to `celestrak.org`; without it there is just
no space station label.

The server still asks Open-Meteo (open-meteo.com), a free service with no
account or key, about every 20 minutes for the weather at the saved location,
sending only the rough location (2 decimal places, about a kilometre), so the
Docker host needs internet access for it. The weather is in `/api/v1/live`'s
`sky` and feeds the forecast below.

The solar forecast also uses Open-Meteo. Solcast can be switched off and on in the same card (`solcastEnabled`) without removing the key; both forecasts are kept in the history either way. If you add a free Solcast account
(Settings → Energy and money → Solcast (optional): the API key from
toolkit.solcast.com.au and up to two rooftop site IDs; tap "Test Solcast" there to check them before you save), the server also needs
internet access to api.solcast.com.au. It asks about every 6 hours per site, within
the free plan's 10 requests a UTC day (the count is kept in the data volume, so
restarts don't spend more), and the API key is stored encrypted like the other
passwords. Nothing else in the stack changes: no new variables, ports or volumes.

**Browse plans** (on the web Settings page: Energy and money → Compare plans → Compare with another plan → Browse plans from Energy Made Easy, and Pick my plan from Energy Made Easy under Grid purchase rates and Solar feed-in tariff) needs no account or key. The server reads the government's public energy plan data: the register of retailers from `api.cdr.gov.au`, then the retailer's plans from the Energy Made Easy feed at `cdr.energymadeeasy.gov.au` (which serves nearly all of them), falling back to the retailer's own `public.cdr.…` address from the register for the few it doesn't, so it needs outbound HTTPS to those hosts while someone is browsing; lists are kept in memory for 10 minutes. Entering a postcode asks every retailer for its plan list (some tens of megabytes of downloads the first time, then cached for 6 hours), and picking a retailer reads each of its plans sold there (kept for the day). All retailers reads every plan sold at the postcode, well over a thousand small requests, over a few minutes in the background. No new variables, ports or volumes. The Android app does the same lookups from the phone.

**Show best case** in the Compare plans card needs no account, key, variable, port or volume: the server works it out from its own readings, which takes some seconds of processor time for a quarter or a year. **Find the best plans at my postcode** needs outbound HTTPS to the government's plan services (the same ones the plan browser uses) and can keep all but one of its processor cores busy for a minute or more (longer for a whole year); the app in server mode asks the server to do this too. Estimating a season also needs your location and solar panels in Settings and outbound HTTPS to `archive-api.open-meteo.com`, which is sent the location rounded to about a kilometre and the panels' tilt and direction. No new variables, ports or volumes.

**Amber (simulated)** in the Compare plans card (Settings → Energy and money → Compare plans → Try Amber without signing up → Also show Amber (simulated)) needs no account or key. The server downloads AEMO's public wholesale price file for your region (one CSV a month from `www.aemo.com.au`, kept in memory for 30 minutes), so it needs outbound HTTPS to `www.aemo.com.au` (and `aemo.com.au`, which redirects to it) only while that card is open. No new variables, ports or volumes.

### Turn it on

1. Pick a password of at least 12 characters (a few random words work well).
   It must not be the same as `SW_API_KEY`.
2. In Portainer, open the stack and add an environment variable
   `SW_WEB_PASSWORD` with that password, then **Update the stack**. If your
   compose file doesn't have the `SW_WEB_PASSWORD: ${SW_WEB_PASSWORD:-}` line
   under `environment:` yet, add it too (an in-app server update adds it for
   you).
3. Open `http://<your Docker host's address>:8787` at home, or
   `https://solarwatch.<your domain>` through Cloudflare, and sign in.

A sign-in lasts 30 days in that browser (to change that, add `SW_WEB_SESSION_DAYS: 7`, or another number of days, under `environment:`),
or until you press **Sign out**. Changing the password signs every browser
out. Ten wrong passwords in ten minutes from one address block that address
for ten minutes.

### Let your browser through Cloudflare Access

If you followed step 7, Cloudflare only lets the app's service token through,
so a browser gets "Forbidden" from Cloudflare. Add a second way in for people,
on the same Access application, so the app keeps working exactly as it does:

1. **Choose how you'll prove who you are.** Zero Trust > **Settings >
   Authentication** (newer dashboards: **Integrations > Identity providers**).
   **One-time PIN** is there already: Cloudflare emails you a code. You can add
   Google, GitHub or others instead.
2. **Add an Allow policy.** Open the SolarWatch Access application >
   **Policies > Add a policy**. Name it `People`, set **Action** to **Allow**,
   and under **Include** pick **Emails** and enter your email address (and
   anyone else's who should see the dashboard). Keep the existing Service Auth
   policy as it is.
3. **Optional: stay signed in longer.** On the application, **Session
   Duration** sets how often Cloudflare asks again (for example 1 month).

Now a browser is asked to sign in to Cloudflare first, then gets SolarWatch's
own password page: two locks. The app is unaffected, because its service
token still matches the Service Auth policy.

If you set `SW_CF_ACCESS_TEAM_DOMAIN` and `SW_CF_ACCESS_AUD` (step 7), the
web pages check the Access token too, so at home on port 8787 you'll see
"Cloudflare Access is required". Use the Cloudflare address, or remove those
two variables if you want the web interface at home without Cloudflare.

Pressing **Sign out** ends the SolarWatch sign-in and, when the dashboard is
behind Access, your Cloudflare session on that browser too.

### Or leave the dashboard out of Cloudflare Access

If you'd rather not sign in to Cloudflare to see the dashboard, set
`SW_CF_ACCESS_WEB` to `false` in the stack and redeploy. The pages and their
web-password sign-in then no longer need the Access token, but anything sent
with the API key (the app) still does. Then in Cloudflare, on the SolarWatch
Access application:

1. Keep the **Service Auth** policy for the `SolarWatch app` token, and make
   sure it is **first** in the list, so the app's requests get an Access token.
2. Add a **Bypass** policy below it, **Include: Everyone**, so browsers reach
   the dashboard without Cloudflare's sign-in. (Or delete the `People` Allow
   policy, which is no longer needed.)

The web password becomes the only lock on the dashboard, so make it long
(at least 12 characters; ten wrong tries block an address for ten minutes).
The API stays locked: a request with the API key but no Access token is
refused. Because the dashboard no longer goes through Access, **Sign out** only
ends the SolarWatch sign-in.

Don't use a Bypass policy *without* the web password set and a strong
password: anyone on the internet could then try passwords on the dashboard.

### Web interface problems

| What you see | What to do |
| --- | --- |
| "The web interface is off" | `SW_WEB_PASSWORD` isn't set in the container. Add it to the stack's environment variables *and* the `SW_WEB_PASSWORD: ${SW_WEB_PASSWORD:-}` line to the compose file, then update the stack. |
| The container won't start: `SW_WEB_PASSWORD is too short` | Use at least 12 characters. |
| A Cloudflare "Forbidden" or "access denied" page | Your email isn't in the Allow policy (above), or you signed in to Cloudflare with a different address. |
| "Cloudflare Access is required" | The server checks Access tokens and you came in without Cloudflare (for example port 8787). Use the Cloudflare address. |
| "Wrong password" | Check `SW_WEB_PASSWORD` in Portainer. It's case-sensitive and spaces count. |
| "Too many wrong passwords" | Ten wrong tries in ten minutes from your address. Wait ten minutes. |
| "You were signed out" | The sign-in ran out, you signed out elsewhere, or the password changed. Sign in again. |
| No Settings link | `SW_WEB_READ_ONLY` is `true`. Set it to `false` (or remove it) and update the stack. |
| Settings: "This needs the API key" | That action (logs, settings backups, server updates) is only in the app. |
| Installer: "The Installer section is off on this server" | Set `SW_INSTALLER_PASSWORD` (see [Installer section](#installer-section-optional)) and update the stack. |
| Installer: "That isn't the installer password" | Check `SW_INSTALLER_PASSWORD` in Portainer; it's case-sensitive. Ten wrong tries in ten minutes block your address for ten minutes. |
| The container won't start: `SW_INSTALLER_PASSWORD is too short` or `must be different` | Use at least 12 characters, different from `SW_API_KEY` and `SW_WEB_PASSWORD`. |
| Settings: Use this device's location does nothing | Browsers only share a location over https. Use the Cloudflare address, or type the latitude and longitude. |
| No Install or Add to Home Screen | On an iPhone it must be Safari. On Android, use Chrome's **⋮ > Add to Home screen**. |

## Installer section (optional)

Full server backups and restores, the file share they use, loading an app
backup, deleting a settings backup, how often each source is polled and resetting
the server can replace or wipe everything for every device. They sit in an **Installer** section, in the
app (**Settings > SolarWatch server > Installer**) and in the web interface
(**Settings > Installer**), behind a separate installer password. Anyone with
the app's API key or the web password can still use and set up SolarWatch, but
can't do these without it.

**Set it:** add `SW_INSTALLER_PASSWORD` under the stack's **Environment
variables** in Portainer (at least 12 characters, different from
`SW_API_KEY` and `SW_WEB_PASSWORD`), make sure the compose file has the
`SW_INSTALLER_PASSWORD: ${SW_INSTALLER_PASSWORD:-}` line (an in-app server
update adds it for you), and **Update the stack**. On the Home Assistant
add-on, fill in **Installer password** on its Configuration tab and restart
it. Without it, the Installer section says it's off and how to turn it on.

**Use it:** open Installer, enter the password and tap **Unlock**. An unlock
lasts 30 minutes on that device or browser (the app forgets it when it closes;
a browser tab forgets it when the tab closes). **Lock** ends it sooner.

**Export limit** (Settings > Installer > Export limit) shows the grid export limit each inverter holds, readable
without the password. With it, the limit can be changed or put back on a GoodWe hybrid, Huawei or Sigenergy, never
above the Grid export limit entered under Grid connection. It needs no new environment variable or port. Only a manual
press changes it, and it has not yet been tried on real hardware. Where a GoodWe's unit isn't known, a supervised
test started here switches a limit on briefly; if the server loses the inverter meanwhile, it keeps trying to switch
it off, including after a restart, so keep the server running and able to reach the inverter.

When the limit would hold back a discharge (selling, or a GoodWe's own discharge slot) the server warns, and if
allowed raises it to the Grid export limit for that time, then puts it back (GoodWe hybrid with a confirmed unit,
Huawei, Sigenergy). The inverter has no timer for this: if the server dies while the limit is raised, it stays
raised until the server is running again. Stop the container normally so it can put it back.

**Grid charging** lets the server charge the battery from the grid in the free
windows the Battery plan picks, to your tariff's own minutes, and stops once a
free daily allowance is nearly used up. It works with a GoodWe hybrid (ET, EH, BT,
BH or ESA) that the server reads over the home network (Settings → GoodWe:
Home Wi-Fi), or a Sungrow SH hybrid read over Modbus TCP (Settings → Sungrow;
an SG string inverter has no battery). Pick the inverter in the Grid charging
section; changing it switches control off and starts its own dry run. A Sungrow
has no timed slot, so the server starts a forced charge and stops it at the end of
the window, and sets the Sungrow's own maximum charge to the target in the
meantime, so it stops there even if the server goes away; the mode and limit are
put back afterwards. It only starts when the Sungrow is in self-consumption mode.
Set the battery's maximum charge rate in Settings so the power can be worked out,
and choose whether the Sungrow's charge power register is in watts (most models)
or percent (some SH…RT models). A Huawei SUN2000 with a LUNA2000 battery (Settings → Huawei, with the battery ticked, Modbus TCP on and allowing changes) is handled the same way, with a forcible charge to the target that the server starts and stops; it leaves the battery alone in third-party dispatch mode or when a forcible charge is already on. A Tesla Powerwall (Settings → Tesla account, signed in again so Tesla grants the permission to change Powerwall settings, with charging from the grid allowed in the Tesla app) has no timed charge, so the server raises the backup reserve to the target for the window and puts it back; if the server stops mid-charge the reserve stays raised until it starts again. The Huawei and Tesla controls have not been tried on real hardware.

Seven more are **experimental**: none has been tried on real hardware, so run the
dry run and watch the first charge. All of them put the settings they changed back
at the end of the window or when the battery reaches the target.

| Battery | What it uses | Before you switch it on | If the server stops mid-charge |
|---|---|---|---|
| Alpha ESS | AlphaCloud: one of the two grid charging periods | Developer ID, secret and serial in Settings | The period repeats daily in the same window until the server restores it |
| Deye / Sunsynk | Solarman logger: the window is laid over the six Time of Use slots | Time of Use on for every day; two neighbouring slots the same | The slot repeats daily until restored |
| Fronius GEN24 | Modbus TCP, SunSpec storage model | Modbus TCP and control over Modbus on; grid charging of the battery allowed; battery ticked in Settings | The inverter's revert timer drops it if the firmware has one; otherwise it stays until restored |
| FoxESS | FoxESS Cloud: one of the two force charge periods | FoxESS API key in Settings; Mode Scheduler off | The period repeats daily until restored |
| Sigenergy | Modbus TCP remote EMS, command charging | Modbus TCP with remote control allowed | Stays on; it stops at the charge cut-off level where the firmware has one |
| SMA Sunny Boy Storage (not Sunny Island) | Modbus TCP battery controls, rewritten every minute (they can't be read back) | Modbus TCP on; "SMA battery inverter" ticked; no other energy manager | The inverter takes the battery back by itself |
| SolarEdge StorEdge | Modbus TCP remote control | Modbus TCP on | The command times out and the inverter returns to its default mode |

The Alpha ESS, FoxESS and Deye / Sunsynk periods repeat daily, so a server that
stays off would leave the battery charging at that time every day, even when it
isn't free. Fronius, Sigenergy, SMA and SolarEdge need the battery's maximum charge rate set in
Settings. The GoodWe notes below apply to a GoodWe.

Selling from a FoxESS or Alpha ESS battery goes over the home network, not the
cloud: a FoxESS needs to be read locally (port 502), and an Alpha ESS needs its
address under Settings → Alpha ESS and Modbus TCP switched on (port 502, unit
85). A Deye / Sunsynk is sold from through its Solarman logger.
 and it needs the battery size, rates with a free window and a
forecast so the plan works. While the dry run or grid charging is on, the server reads the
inverter's time slots (up to eight) (what SEMS+ calls TOU or Eco mode) every minute
and lists them, marking the one it set itself; a slot you add, change or remove in
SEMS+ is noticed and logged. It writes only to the first empty slot, never to one
you use, and leaves a planned window alone if a slot of yours already charges then.
The inverter's clock must agree with the server's `TZ`. It starts **Off**. **Start dry run** logs what
it would do for 7 days and writes nothing; only then does **Switch on** work
(the API has a `skipDryRun` option for installers who know what they're doing).
Limits: highest battery level, highest share of the inverter's power, the
inverter's rating in kW and the most changes a day. Every command is read back;
a write that isn't kept, a changed clock or another controller changing the
group makes it switch itself off. **Stop** (here, in the app and on the web
dashboard) switches it off and clears the window straight away. No new
environment variables, ports or volumes: the settings are kept in the database
(schema 6 adds the `control_log` table) and are in server backups.

**Polling** lists every source that is set up with how often it is read. Type
a number of seconds and **Save** to change one, for example to read a local
inverter faster or a cloud service more gently. Each source shows its usual
pace and has **Back to default**, so nobody has to remember it. The fastest
allowed is half the usual pace for sources read every 30 seconds or slower
(5 seconds for the rest), and the slowest is an hour. It takes effect at once.
SolarEdge's **Faster live power while watching** still applies on top: it reads
every 15 seconds while someone is viewing, and a rate-limit pause from
SolarEdge still holds it at a minute or slower. The custom paces are kept with
the server's data, are in server backups, and **Reset server** puts them back to
the defaults.

**Reset server** puts every setting back to how a new server starts and
forgets what was learned from the sources, then restarts the server. Tick
**Also erase all history** to clear the readings too. MQTT, Portainer, file
share, scheduled backup and logging settings are kept. You type RESET to
confirm; make a server backup first.

**Forgotten it?** It isn't stored anywhere else. Look it up or set a new one
in Portainer (**Stacks > solarwatch > Environment variables >
SW_INSTALLER_PASSWORD**, then **Update the stack**) or on the add-on's
Configuration tab. Whoever can change the stack can always reset it.

When a device is using a server, restoring an app settings backup on it also
asks for Installer to be unlocked, as it replaces the server's settings for
every device.

## 8. Give the server your settings

The easiest way is the app itself: in SolarWatch open **Settings > SolarWatch
server**, enter the address (`https://solarwatch.<your domain>`), the API key
and the Access client ID and secret, tap **Test connection**, then **Use
SolarWatch server**. That sends your settings and history to the server and
hands polling over to it. Switching it off copies everything back.

Without the Android app (on an iPhone, say), turn on the
[web interface](#web-interface-optional), sign in and fill in **Settings**
there, then press **Save**.

More devices can use the same server: on each Android phone, tablet or wall
console, enter the same address and API key and tap **Use SolarWatch server**.
Because the server already has settings, the device takes them (and the
history) and sends nothing, so adding a device can't overwrite the server. Keep server mode on for every
device: two devices polling the same accounts by themselves keep signing each
other out.

For a tablet or wall panel that stays on the wall, then turn on **Settings →
App → Console mode** in the app on that device. The setting is kept on that
device only, so it doesn't change anyone's phone, and the server needs no
change for it.

Or, without the app, use the app's settings backup:

1. In the app: **Settings > SolarWatch server > Back up and restore > Back up
   settings**, choose a passphrase and save the file on the phone.
2. Send that file to the server. Loading a backup replaces every setting, so
   it needs an installer unlock (see [Installer section](#installer-section-optional)):
   unlock first, then add the token to the request:

```sh
TOKEN=$(curl -s -X POST https://solarwatch.<your domain>/api/v1/installer/unlock \
  -H "X-Api-Key: $SW_API_KEY" \
  -H "CF-Access-Client-Id: $CF_ID" -H "CF-Access-Client-Secret: $CF_SECRET" \
  -H "Content-Type: application/json" -d '{"password": "your installer password"}' | jq -r .token)
```

```sh
curl -X POST https://solarwatch.<your domain>/api/v1/settings/import-backup \
  -H "X-Api-Key: $SW_API_KEY" \
  -H "CF-Access-Client-Id: $CF_ID" -H "CF-Access-Client-Secret: $CF_SECRET" \
  -H "X-SolarWatch-Installer: $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"file\": $(jq -Rs . < SolarWatch-backup.json), \"passphrase\": \"your passphrase\"}"
```

The server starts polling straight away. Check
`GET /api/v1/live`: each source under `sources` should show a `lastSuccess`
time and no `lastError`. 

**SolarEdge cloud sign-in:** the backup includes the app's SolarEdge sign-in,
and the server keeps it refreshed. Don't let the phone and the server both
use it at once: each refresh replaces the token the other one holds. If the
sign-in is lost, start a new one with `POST /api/v1/solaredge/sign-in`, open
the returned URL in a browser, approve, then send the address the browser
ends up on (it won't load; copy it from the address bar) to
`POST /api/v1/solaredge/sign-in/complete` as `{"redirect": "..."}`.

### Find devices instead of typing addresses

In the app or the web interface, **Settings → Find devices** has the server
search your home network and set up what you choose. It needs no change to
your stack: it asks each address in turn, which works from Docker's bridge
network. Enter your home network (such as `192.168.1.0/24`) if it isn't filled
in; the container's own `172.x` network is not the one to use. The computer
running Docker must be able to reach the devices (see Troubleshooting,
"Checking the server can reach a device").

### When a device's address changes

It's still best to reserve each device's address in your router. If one does
change, the server notices after about 10 minutes of failed readings (30 if
nothing else answers either), searches the old address's network for the same
serial number, and either updates the address itself (inverters, Wall
Connectors and air conditioners it only reads) or asks under **Settings → Find
devices** (anything with a password, or a battery or air conditioner it controls
or schedules). It never changes an address while it is in the middle of
controlling a battery or charger. FoxESS, GoodWe DT/ES and the GoodWe EV charger
aren't followed.

Air conditioners followed are AirTouch 5 and 4, iZone and Daikin's own Wi-Fi
adapters. AirTouch and iZone are recognised by the ID in their reply to a UDP
question (ports 49005, 49004 and 12107), sent to one address at a time, so the
Docker bridge network needs no change. This hasn't been tried against real
consoles: if yours isn't followed, reserve its address in your router.

## Air conditioner: AirTouch, iZone, Daikin, Sensibo, ActronAir, LG, Mitsubishi or Fujitsu (optional)

In **Settings → Air conditioning → Air conditioner**, switch it on, choose AirTouch 4, AirTouch 5, iZone, Daikin (BRP069) or Daikin AirBase (BRP15B61) and enter
the console's, bridge's or adapter's IP address (give it a fixed address in your router). The server connects to it on TCP port 9005 (AirTouch 4: 9004; iZone and Daikin: 80) once a minute (every 2 seconds for 10 seconds after something is switched or set), reads it and hangs up. The
container only needs to reach your home network, so no new ports, volumes or variables. The **Air con** page
(shown once an AirTouch is set up) reads it and sends what you tap there, with no installer password, and draws graphs from the readings the server has kept (`SW_SAMPLE_RETENTION_DAYS` limits how far back they are kept; the graphs show up to 30 days). Its schedules need the server to be running at their times (set `SW_TIMEZONE`, which they follow), and don't run on a restored or migrated server until the air conditioner has been turned on and off from the page there, so two servers never drive one console; `SW_WEB_READ_ONLY`
stops the web page changing it. On its own the server only reads the
air conditioner unless **Installer → Air conditioner** is switched on, which needs `SW_INSTALLER_PASSWORD`. The console
has no timer of its own: stopping the container puts a moved set temperature back, but if the machine loses power or
the network while one is moved, set it on the console yourself.

For Sensibo, enter your API key (from home.sensibo.com/me/api) instead of an address; the server asks `home.sensibo.com`
over HTTPS every two minutes, so it needs outbound internet access. The key is stored encrypted with the other passwords.

For ActronAir, tap **Sign in to ActronAir** and approve on ActronAir's page; no address or password is entered. The
server then asks `nimbus.actronair.com.au` (or `que.actronair.com.au`) over HTTPS every two minutes. The sign-in token is
stored encrypted with the other passwords. SolarWatch uses the sign-in ActronAir offers Home Assistant, which ActronAir
could change or withdraw. After restoring a backup or migrating, you may need to sign in again.

For LG, enter your two-letter country code and a ThinQ access token (from connect-pat.lgthinq.com); the server asks
LG's `api-kic`, `api-aic` or `api-eic.lgthinq.com` over HTTPS every three minutes. The token is stored encrypted with the
other passwords.

For Mitsubishi Electric (Australia and New Zealand), enter your Wi-Fi Control app email and password; the server asks
`api.melview.net` over HTTPS every two minutes. The password is stored encrypted with the other passwords. Mitsubishi
publishes no interface for this, so it could stop working.

A Fujitsu that uses the anywAiR app is a rebranded Sensibo: choose Sensibo for it. Fujitsu FGLair is **experimental**: enter your FGLair email and password; the server asks `user-field.aylanetworks.com` and
`ads-field.aylanetworks.com` (Europe: the `-eu` hosts) over HTTPS every two minutes. It identifies itself with the FGLair
app's own sign-in codes, which Fujitsu did not issue to SolarWatch and could change or block.

AirTouch 4, iZone, Daikin, Sensibo, ActronAir, LG, Mitsubishi and Fujitsu haven't been tried on real equipment: they can be read and controlled from the Air con page, but have no
schedules and no automatic control.

The history stays in the server's database, and what is learned from it is worked out from there. If a meter or smart
plug measures the air conditioner's own power, add it as a sensor under Home Assistant (MQTT) and enter its name in
**Power sensor for the air conditioner**.

## EV chargers with OCPP (optional)

Chargers that speak OCPP 1.6J can report to the server instead of (or as
well as reading a charger some other way). The server listens for them on
port 9000 inside the container (`SW_OCPP_PORT`; set it to `0` to turn this
off).

1. Uncomment the `"9000:9000"` line under `ports:` in
   the stack and redeploy. Keep this port on your home network: don't route
   it through the Cloudflare tunnel, because OCPP chargers can't send the API
   key.
2. In the charger's settings, set the OCPP server to
   `ws://<your Docker host's address>:9000/ocpp` and the version to OCPP 1.6J. The charger
   adds its own ID to the end.
3. In the app, switch on **Other chargers with OCPP** and save. The log shows
   `Charger <id> connected` when the charger reaches the server.

The server accepts every charger and RFID tag and asks the charger for meter
values every 10 seconds. On its own it only watches. If you switch on **Car
charging** (Settings > Installer, behind the installer password, with a 7-day
dry run first) and choose the OCPP charger, it also sends the charger a
charging limit of 0 A to pause it and clears that limit to resume, following
the car plan. Not every charger honours charging limits; if one refuses, the
control switches itself off. A Zappi changed by hand is instead left alone
until the car is unplugged, and it rests Stopped when there is nothing to
charge. A Zappi needs no extra port: its mode is set
through the myenergi cloud with the hub serial number and API key already in
Settings. An Easee, Wallbox or Evnex charger needs no extra port either: it is paused
and resumed through its maker's cloud with the account already in Settings.
A Sigen or GoodWe EV charger is paused and resumed over Modbus TCP, and a Wattpilot over its local WebSocket, on the same ports used to read them (GoodWe and Wattpilot control is experimental); an Ohme is controlled through its cloud (experimental). Spare solar for the car pauses a FoxESS by its max charge current (Modbus TCP, port 502), a Sigenergy by remote EMS with a 0 kW charge limit (its Modbus port; the house isn't run from the battery meanwhile, and if the server dies while paused this lasts until it is back or remote EMS is switched off in mySigen) and an SMA Sunny Boy Storage by its write-only charge limit, rewritten every minute. Following spare solar also changes the charger's current setting over the same connection (a Wattpilot's amps, a GoodWe's charge mode and power, a Sigen AC charger's output current, or the cloud setting of an Easee, Wallbox or Evnex) and puts it back afterwards. Car charging control sends nothing to any other service, except for a Tesla car: its start, stop and charging amps commands go through Tesla's Fleet API, signed with the private key you pasted into Settings (held like the other secrets). The car's location is asked for to check it is at home and is kept in memory only.

## Home Assistant add-on

On Home Assistant OS or a Supervised install (the ones with an app store under
**Settings > Apps**; before Home Assistant 2026.2 apps were called add-ons),
the server can run as an add-on instead of a Docker stack. It's the same
image and the same server, on 64-bit Intel/AMD or 64-bit ARM (Raspberry Pi 4
or 5). The add-on's Documentation tab has the full guide; in short:

1. **Settings > Apps**, press **Install app** (bottom right), then the **⋮**
   menu (top right) **> Repositories**. Add
   `https://github.com/bwrk85/SolarWatch-server-releases`, close the box and
   refresh; **SolarWatch server** appears in the store. On Home Assistant
   older than 2026.2 the path is **Settings > Add-ons > Add-on Store > ⋮ >
   Repositories**.
2. Install **SolarWatch server**. On its **Configuration** tab set the
   **API key** (24+ random characters) and **Secret key** (32+), and
   optionally a **Web password** for opening the dashboard outside Home
   Assistant and an **Installer password** for the Installer section. Save, turn on **Show in sidebar** and **Start**.
3. In the app, **Settings > SolarWatch server > Use a SolarWatch server**:
   server address `http://<Home Assistant's address>:8787`, the API key,
   **Test connection**, then **Use SolarWatch server**.

Differences from the Docker stack:

- The dashboard opens from **SolarWatch** in Home Assistant's sidebar, and
  Home Assistant signs you in. The web password is only for port 8787.
- Home Assistant updates the add-on (Settings > Updates). The app's
  **Update server** and **Remove old server images** controls are for
  Portainer, so the app hides them for an add-on.
- The data lives in the add-on's own folder and is part of Home Assistant's
  backups (the add-on stops for a moment while it's backed up).
- OCPP chargers need a port set for **9000/tcp** under **Network** on the
  add-on's Configuration tab; it's off to start with.
- If the Mosquitto broker add-on is installed, the server uses it for MQTT
  without any broker details (restart the SolarWatch add-on after installing
  Mosquitto).
- Environment variables other than the four options (API key, secret key,
  web password, log level) aren't available; the defaults apply.

## Home Assistant sensors (MQTT, optional)

The server can publish its live figures and energy totals to an MQTT broker,
and Home Assistant adds them by itself (MQTT discovery) as a device called
**SolarWatch**: solar, home, grid import and export, battery power and
level, EV charging, self-powered share, the battery plan (paid imports expected, advised top-up, how long the battery lasts) and kWh totals for the Energy
dashboard. It's off until you switch it on.

1. You need an MQTT broker that Home Assistant uses, usually the **Mosquitto
   broker** add-on with the **MQTT** integration. For the add-on, make a Home
   Assistant user for SolarWatch (Settings > People > Users) and use its name
   and password below.
2. In the app, open **Settings > SolarWatch server > Home Assistant (MQTT)**,
   switch on **Publish to MQTT**, enter the broker's address (your Home
   Assistant's address for the Mosquitto add-on), port `1883`, and the user
   name and password, and tap **Save**. For the SolarWatch add-on, or when
   the stack sets `SW_MQTT_HOST`, leave the broker blank.
3. The status line under the switch says **Connected** and how many sensors
   were sent. In Home Assistant they're under **Settings > Devices & services
   > MQTT > SolarWatch**.
4. For the Energy dashboard (**Settings > Dashboards > Energy**) pick *Grid
   import energy* for grid consumption, *Grid export energy* for return to
   grid, *Solar energy* for solar production, *Battery charge energy* and
   *Battery discharge energy* for the home battery, and *EV charging energy*
   as an individual device.

The energy totals start at 0 and only go up; Home Assistant works out each
hour's and day's share from them. They're kept in the server's database, so a
restart doesn't reset them. The topics and sensors are listed in
[API.md](API.md#home-assistant-mqtt).

**Reading Home Assistant sensors.** It works the other way too: the server can
read power sensors you already have in Home Assistant (a hot water system,
pool pump, smart plug or separate CT clamp) from the same broker, show them on
the app's Home page and the web dashboard, and keep one reading a minute.
Publishing must be on. Make Home Assistant send each sensor to MQTT, for
example with MQTT Statestream in `configuration.yaml`:

```yaml
mqtt_statestream:
  base_topic: ha_states
  include:
    entities:
      - sensor.hot_water_power
```

Then add it under **Read from Home Assistant** in the same Settings card (or
the web Settings page, Server > Home Assistant (MQTT)): a name, the topic
(`ha_states/sensor/hot_water_power/state` here) and W or kW. Devices that talk
MQTT themselves (Shelly, Tasmota, Zigbee2MQTT) can be read straight from their
own power topic. A message can be a plain number or JSON with a `value`,
`state` or `power` field. Nothing new is needed in the stack.

Instead of typing topics, tap **Find sensors on the broker** there and add the
ones you want. It lists sensors announced with Home Assistant discovery and
ones sent by Statestream; add `publish_attributes: true` under
`mqtt_statestream` so their units are sent too. **Find broker** looks for the
broker on your home network.

**If it doesn't connect:** the status line gives the reason. *Nothing
answered* means the address or port is wrong, the broker isn't running, or
the container can't reach it (from inside a container, `localhost` is the
container itself: use the computer's address). *Refused the username or
password* means the login is wrong; for the Mosquitto add-on use a Home
Assistant user, not the broker's own options. If the sensors don't appear in
Home Assistant, check the MQTT integration is set up and its discovery is on.

## Updating

New versions are published as the `latest` image, and their notes are on the
[releases page](https://github.com/bwrk85/SolarWatch-server-releases/releases).
Update the server either from the app or in Portainer. The database is kept and upgraded in place either way.
(The Home Assistant add-on is updated by Home Assistant instead, under
Settings > Updates.)

**From the app (works away from home).** The app's **Settings > App
updates** shows the server's version next to the newest release and has an
**Update server** button. The app asks the server, and the server asks
Portainer on your home network to redeploy its own stack with the image
pulled again, keeping the stack's compose file and environment variables as
they are. Portainer doesn't need to be reachable through the tunnel. Set it
up once:

1. In Portainer: click your user name > **My account > Access tokens > Add
   access token**. Name it `SolarWatch server` and copy the token (`ptr_...`).
   Use an administrator, or a user allowed to change this stack.
2. In the app: **Settings > App updates > SolarWatch server > Set up
   Portainer**. Enter Portainer's address *as the container reaches it*, such
   as `https://<your Docker host's address>:9443` (turn on **Self-signed certificate**) or
   `http://<your Docker host's address>:9000`. `localhost` won't work: inside the container
   that's the container itself. If Portainer shares a Docker network with the
   server, `https://portainer:9443` works too.
3. Paste the token, tap **Find stacks**, pick this stack and tap **Save**. The
   details are stored encrypted in the database (with `SW_SECRET_KEY`); the
   token is never sent back to the app.

When the app and the server both have updates, one pop-up in the app offers both,
with a tick box for each so either can be left out. The app updates the server
first and waits until the new container is running and answering on the new
version (not for the health check in the compose file to finish), then installs
its own update. Once the new
container is healthy, the server deletes old SolarWatch server images from your Docker
host: every untagged one that no container uses, which also clears any left by
earlier updates. It checks this each time it starts. Turn this off in the app under
**Settings > App updates > SolarWatch server > Remove old server images** if you'd rather keep them. Keep the
health check in the stack: without it the app only waits for the server to
answer.

When a release needs something new in the stack, such as an environment
variable, a port or a volume, the in-app update adds it. It inserts the new
lines into the stack's compose file inside the right section, and adds any new
stack variables, without changing or removing any of your own lines. The app
shows what will be added first, and asks you before updating when something
clashes, for example a port that's already taken on your Docker host. The previous
compose file and variables are saved in `compose-backups` in the data folder,
so you can paste them back in Portainer if you need to. A stack deployed from
Git can't be changed this way: the app lists what to add to your repository.

Keep the stack's image on `:latest` (the default), or pulling again won't move
it to a new version. The first server version with this feature has to be
installed the old way, below.

**In Portainer.** Open the stack and press **Update the stack** with
**Re-pull image** turned on.

## Health check and automatic restarts

The image has a built-in health check, repeated in `docker-compose.yml` so
it's easy to see. Every 60 seconds Docker runs, inside the container:

```
curl -fsS -o /dev/null http://127.0.0.1:8080/health
```

Three failures in a row (after a 60-second grace period while Java starts)
mark the container **unhealthy** in Portainer.

- It asks the server directly, not the public `https://solarwatch...`
  address. Going through the public address would make the container look
  broken whenever the internet, the tunnel or Cloudflare Access has a
  problem, and Access would block it anyway.
- It checks the server is up and answering. It deliberately doesn't fail
  when a solar service (SEMS+, SolarEdge and so on) is down, because
  restarting the container wouldn't fix that. Use the app's Details tab, or
  `GET /api/v1/live`, to see each source's state.
- The image has `curl` but not `wget`, so a `wget` check always fails to
  run. Write the test as above, and make sure it ends in a failure exit code
  when the request fails: a test like `... && exit 1 || exit 0` is backwards
  and reports healthy when the server is down.

**Restarting automatically when unhealthy:** Docker only marks the container
unhealthy; it doesn't restart it (`restart: unless-stopped` covers crashes,
not hangs). To restart it automatically, run an autoheal container once on
your Docker host, for example as its own Portainer stack:

```yaml
services:
  autoheal:
    image: willfarrell/autoheal:latest
    container_name: autoheal
    restart: unless-stopped
    environment:
      AUTOHEAL_CONTAINER_LABEL: autoheal
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
```

Then uncomment the `labels: - autoheal=true` lines in the SolarWatch stack
and update it. Without autoheal running, that label does nothing. Autoheal
gets control of Docker through the socket, so only use an image you trust.

## Logs

The server writes two logs into `logs/` in the data folder
(for example `/opt/solarwatch/logs`):

- `server.log`: what the server does. At `INFO` it has start-ups, settings
  changes (names only, never values), sources failing and recovering, and
  every failed call to a device or cloud service with the error it sent back.
  `DEBUG` adds every call with its status, time and size, each source's
  reading time, and stack traces. `TRACE` adds the headers and contents of each
  call and every balanced reading.
- `app.log`: the SolarWatch app's activity log, which the app sends in every
  minute while a server is set up. In app-only mode the app keeps no log.

Choose both levels in the app (**Settings > SolarWatch server > Logs > Logging
options and logs**), which
can also show and copy the newest lines. The chosen levels are kept in the
database and outlast restarts and updates; until one is chosen the server uses
`SW_LOG_LEVEL`. Passwords, keys, tokens and most of each email address are
replaced with `***` before anything is written.

Each log rolls over daily and at 10 MB, older files are gzipped
(`server.2026-12-11.0.log.gz`), and files older than `SW_LOG_KEEP_DAYS`
(default 14) or beyond `SW_LOG_MAX_MB` (default 100, per log) are deleted, so
the logs can't fill the volume. The server's log also still goes to the
container's own log in Portainer.

### Keeping logs somewhere else

By default the logs are in `logs/` in the data folder (`/data/logs` inside the
container). To keep them somewhere you can reach more easily, such as a network
file share, set `SW_LOG_DIR` to a folder **inside the container** and mount the
place you want it to appear:

1. Add a volume to the stack, for example `- /mnt/nas/solarwatch-logs:/logs`
   (the left side is the folder or mounted share on the machine running
   Docker; the right side is where the container sees it). The share must
   already be mounted on that machine.
2. Add the environment variable `SW_LOG_DIR` with the value `/logs`.
3. Redeploy. The server's start-up line and **Settings > SolarWatch server >
   Logs** show the folder in use.

The folder is created if it doesn't exist, and the server's user (`PUID`/`PGID`)
must be able to write to it. If a share doesn't allow changing owners, set its
permissions on the share itself (for an SMB/CIFS mount, add
`uid=1000,gid=1000` to the mount options). If the folder can't be written, the
server still runs and logs to the console only; the line `Logs go to the
console only, not files` says so. Logs already written in `logs/` in the data
folder are not moved; copy them across if you want them.

**Home Assistant add-on:** set **Log folder** on the add-on's Configuration
tab to a folder under `/share`, such as `/share/solarwatch-logs`. Home
Assistant's shared folder is visible from the Samba share and SSH add-ons, so
you can read the logs from another computer. Leave it blank to keep them inside
the add-on. For a NAS or Windows share, add it under **Settings > System >
Storage > Add network storage** with usage **Share** (its user name and
password go there), then set Log folder to `/share/<its name>`. Network storage
can only be written by root, so the add-on's server then keeps the right to
ignore file permissions inside the add-on.

## Backups

To move to another machine (or keep a copy away from this one), use a
[full server backup](#moving-to-a-new-server). Everything lives in `solarwatch.db` in the data folder (plus its `-wal`
and `-shm` files while running). Include the folder in your computer's backups.
For a copy you can move anywhere, `GET /api/v1/export` downloads all history
and settings (passwords masked unless you add `?secrets=true`), and
`POST /api/v1/import?settings=true` loads it into a fresh server. Both
`secrets=true` and `settings=true` need an installer unlock (see
[docs/API.md](API.md#installer-section)).

**App settings backups:** in the app, **Settings > SolarWatch server > Back up
and restore** can
send a backup to the server instead of saving it on the phone. These land in
`backups` in the data folder as ordinary `.json` files, so you can see and
copy them like any other file, and your backups pick them up with the rest
of the folder. They're protected by
the passphrase chosen in the app, not by `SW_SECRET_KEY`, so they can also be
restored on a phone straight from the file.

**Scheduled backups:** in the Installer section (app: **Settings > SolarWatch
server > Installer > Scheduled backups**; web interface: **Settings >
Installer**), the server can make a full server backup by itself every day,
week or month, either everything or settings only, and keep the newest few.
They're off until you switch them on, and need no stack changes. They go to:

- **The data folder:** `server-backups` inside it (`/data/server-backups` in
  the container), so your computer's backups of the folder pick them up.
  On their own they don't survive losing the disk.
- **Google Drive:** make a free OAuth client in Google Cloud once (enable the
  Google Drive API, set the OAuth consent screen to External and publish it
  to *In production* so the sign-in doesn't expire after 7 days, then create
  an OAuth client of type *TVs and Limited Input devices*). Paste its client
  ID and secret, tap **Connect Google Drive**, and enter the code shown at
  google.com/device. The server only gets the `drive.file` scope, so it sees
  only the files it made, in a "SolarWatch backups" folder. The server needs
  outbound HTTPS to `oauth2.googleapis.com` and `www.googleapis.com`.
- **The file share** set up for moving servers.

Each is an ordinary `.swbackup` protected by the passphrase you choose, and
restores from **Show backups** or like any other server backup. A
settings-only restore keeps the history already on the server. A full backup
needs about the database's size in free space in the data folder while it's
made.

Keep `SW_SECRET_KEY` with your backups (in your password manager, not in the
same folder): the stored passwords in the database can't be read without it.
(A full server backup, below, doesn't need it.)

## Moving to a new server

A **full server backup** moves everything to another machine in one file:
the whole database (every reading, roll-up and source history point), the
settings with their passwords, keys and sign-ins, what the server has learned
(battery size, SolarEdge ratio), the Home Assistant MQTT settings and energy
totals, the file share details and the app's settings backups. It works in any
direction:

| From | To |
| --- | --- |
| Portainer (or plain Docker) | a new Portainer stack, or the Home Assistant add-on |
| Home Assistant add-on | a new Home Assistant, or a Portainer stack |

The file is encrypted with a passphrase you choose (AES-256-GCM, key from
PBKDF2-HMAC-SHA256), so it's safe to keep on a phone, a NAS or a cloud drive.
The new server doesn't need the old `SW_SECRET_KEY` (or the add-on's
`secret_key`): the stored passwords are encrypted again with the new server's
key as they're restored. The database snapshot is taken with SQLite's own
backup (`VACUUM INTO`), so the server keeps running while it's made.

**Steps**

1. In the app, while it's connected to the old server: **Settings >
   SolarWatch server > Installer**, unlock it with the installer password,
   then **Back up server** (the web interface's **Settings > Installer** has
   the same buttons). Choose a
   passphrase (at least 8 characters; write it down) and where it goes:
   - **A file on this phone.** Android's file picker also offers Google Drive,
     OneDrive or Dropbox if their apps are installed, which makes a free
     off-box copy (Google Drive has 15 GB free). The file is encrypted, so a
     cloud drive is fine.
   - **The file share.** A Windows or NAS share (SMB 2 or 3) that both the old
     and the new server can reach. Set it up first with **File share**: the
     share's address like `\\192.168.1.5\backups\solarwatch`, and a user
     that can write there (leave the user blank for a guest share). The server
     writes the file itself, so nothing large passes through the phone.
2. Set up the new server: a new stack ([steps 1 to 5](#1-make-the-two-keys)) or
   the [Home Assistant add-on](#home-assistant-add-on). It can have new keys.
   Give it an [installer password](#installer-section-optional) too: restoring
   needs one.
3. In the app, enter the new server's address and API key under **Use a
   SolarWatch server** and tap **Test connection**.
4. **Installer** (unlocked with the new server's installer password) **>
   Restore server**, pick the file on the phone (or,
   after entering the same **File share** details, the backup on the share),
   and enter its passphrase. The server checks the file, swaps in the restored
   database and restarts by itself within a few seconds. The database it
   replaced is kept in `before-restore` in the data folder until the next
   restore.
5. Stop the old server (or its add-on) so the two don't both poll the same
   devices or publish the same Home Assistant sensors. If the app was
   connected through a different address, point it at the new one.

**What isn't carried over:** the Portainer connection used for updates (it
belongs to the old machine; set it again under **Settings > App updates** if
the new server runs in Portainer), the stack's environment variables (API
key, web password, time zone, `SW_*` settings) and the add-on's
Configuration tab, which you set on the new server, and logs.

**Big databases and Cloudflare:** a restore from the phone uploads the whole
file. Cloudflare's free plan accepts at most 100 MB in one request, so for a
bigger backup restore over your home network (connect the app to the server's
home address) or from the file share.

**Home Assistant's own backups** also work for add-on to add-on moves:
Home Assistant backs up the add-on with its data (stopping it for a moment so
the database is copied whole), and can keep backups on a network share,
Google Drive or Home Assistant Cloud. Restore the backup on the new Home
Assistant, add-on included. The full server backup above is the way to move
between Home Assistant and Portainer.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| Container stops at once, log says `SW_API_KEY is not set` (or `SW_SECRET_KEY`) | Add the variable to the stack and redeploy. The log line includes a value you can use. |
| Log says `SW_SECRET_KEY has changed since this data volume was set up` | Put the original key back. If it's lost, stop the stack, move `solarwatch.db` aside, start again and re-import your settings and history from an export. |
| Log says `Logs go to the console only, not files` | The container can't write the log folder (`logs/` in the data folder, or `SW_LOG_DIR`). Fix `PUID`/`PGID` (step 2), or the permissions on the share you mounted. |
| `permission denied` on `/data` | Set `PUID`/`PGID` to the owner of the folder (step 2) and redeploy. |
| Portainer can't pull the image (`unauthorized` or `denied`) | Check the image line reads `ghcr.io/bwrk85/solarwatch-server:latest`, all in lower case. If you added a ghcr.io registry in Portainer with an expired token, remove it: the image needs no login. |
| Container shows **unhealthy** | Open its logs. Check the stack still has the health check above (pointing at `127.0.0.1:8080`, using `curl`). If the log shows the server running, test from your Docker host with `curl http://localhost:8787/health`. |
| `https://solarwatch.../health` gives a Cloudflare error 502 | The tunnel can't reach the container: check the service URL in step 6, and that cloudflared is on the `solarwatch` network if you used the container name. |
| The app gets a Cloudflare Access error | See the table at the end of step 7. |
| Update server in the app says it can't reach Portainer (`Network error calling ...`) | Use your Docker host's address, not `localhost`, and the right port. On the Docker host, `docker exec solarwatch-server curl -k https://<its address>:9443/api/system/status` should answer. |
| The app shows only `Server error (HTTP 502)` for an update or Portainer action | Server 0.8.10 or older behind Cloudflare: Cloudflare hides the reason. Point the app at the server's home address for a moment to see it, or update the stack in Portainer with **Re-pull image** on; newer servers send the reason through. |
| Update server says `Failed to parse server certificates` | Portainer's certificate has a blank name, which the server can't read even with **Self-signed certificate** on. Make one with a name (`openssl req -x509 -newkey rsa:2048 -nodes -days 1825 -keyout portainer.key -out portainer.crt -subj "/CN=192.168.1.10" -addext "subjectAltName=IP:192.168.1.10"`, with Portainer's address) and upload it in Portainer under **Settings → General → SSL certificate**. Or, with both on one Docker host, run `docker network connect solarwatch portainer` and use `http://portainer:9000` with self-signed off (not with **Force HTTPS only**; repeat after recreating Portainer). |
| Update server says `Portainer refused the access token` | The token was deleted or mistyped. Make a new one (Updating, step 1) and save it in the app. |
| Update server says the image hadn't changed | The new image isn't on ghcr.io yet (the Build image run is still going or failed), or the stack's image isn't `:latest`. |
| The web interface doesn't open or won't sign in | See [Web interface problems](#web-interface-problems). |
| `401 Wrong API key` | The key in the app doesn't match `SW_API_KEY`. |
| `429 Too many wrong keys` | Ten wrong keys in ten minutes from one address. Wait ten minutes. |
| A source shows `Paused until hh:mm so the account isn't locked` | The service refused the sign-in. Fix the password in the settings (that lifts the pause), or `POST /api/v1/refresh` to try again now. |
| SolarEdge local or Sungrow/Sigenergy/FoxESS Modbus unreachable | Your Docker host must reach the inverter's IP on your network (test with `nc -vz <ip> 1502` from the Docker host), and only one Modbus client can be connected. In server mode the phone never connects to inverters itself, so turn off anything else reading it (Home Assistant, for example). |
| Tesla Wall Connector doesn't answer | Your Docker host must reach it on HTTP port 80 (test with `curl http://<ip>/api/1/vitals` from the Docker host). Only the Gen 3 (Wi-Fi) model can be read. |
| Fronius Wattpilot doesn't answer | Your Docker host must reach it on HTTP port 80 (it uses a WebSocket at `ws://<ip>/ws`). "Turned down the password" means the password set in the Solar.wattpilot app is wrong. |
| Ohme, Easee, Wallbox or Evnex shows a sign-in error | These are read through each brand's cloud with the app's own login, so your Docker host needs internet access. Check the login in the brand's app; Wallbox also needs the charger's serial number, and Evnex accounts with two-step sign-in aren't supported. A GoodWe EV charger (HCA) is read over the home network: switch Modbus TCP on in the SolarGo app, and note it accepts only two Modbus connections at once. They're read every 30 s (Ohme, Easee, Evnex) or 60 s (Wallbox). |
| Amber prices show a token error | The token comes from app.amber.com.au → Developers and is shown once; make a new one if needed. Prices are read every 5 minutes, and your Docker host needs internet access. |
| OCPP charger never connects | Map the OCPP port in the stack (`"9000:9000"`) and set the charger's OCPP server to `ws://<your Docker host's address>:9000/ocpp` with OCPP 1.6J. The log shows `Charger <id> connected` when it works. `SW_OCPP_PORT=0` turns the endpoint off. |
| Sigen DC or AC charger doesn't answer | It's read through the Sigenergy address at the inverter's device address (DC, usually 1) or the AC charger's own address set in mySigen (1-246). Sigenergy allows only a few Modbus connections, so read it from the server or the phone, not both. |
| Enphase doesn't answer | Your Docker host must reach the IQ Gateway on HTTPS port 443 (test with `curl -k https://<ip>/info` from the Docker host). "Refused the token": tokens last a year; get a new one from entrez.enphaseenergy.com. |
| Deye / Sunsynk (Solarman logger) doesn't answer | Your Docker host must reach the logger on TCP port 8899 (test with `nc -vz <ip> 8899` from the Docker host), and the logger serial must be the logger's own (on the stick's label), not the inverter's. |
| Huawei doesn't answer | Modbus TCP must be switched on in FusionSolar (SDongle → Modbus TCP → Enable (unrestricted)). The SDongle allows only one Modbus client, so read it from the server or the phone, not both. |
| SMA doesn't answer | Modbus TCP must be switched on in the inverter's web page (Device parameters → External communication → Modbus → TCP server), and the device address is 3 unless changed. |
| Alpha ESS refuses the key | The developer ID and secret come from open.alphaess.com, and the system has to be added there with its serial and check code. AlphaCloud allows one call every 10 seconds per system. |
| Tesla car charging does nothing | Choose Tesla car as the Car charger under Installer → Automatic control and read its log. It needs the private key pasted under Settings → Tesla account, a fresh Tesla sign-in (for the charging and location permissions), the key added to the car at `https://tesla.com/_ak/<domain>`, a saved home location, and the car plugged in within 200 m of it. |
| Tesla Fleet API says the app isn't registered | Tesla fetches `https://<domain>/.well-known/appspecific/com.tesla.3p.public-key.pem` when you tap Register with Tesla. The server serves the key pasted in Settings there without the API key; with Cloudflare Access, add a Bypass policy for that path. |
| Fronius doesn't answer | Your Docker host must reach the inverter on HTTP port 80 (test with `curl http://<ip>/solar_api/v1/GetPowerFlowRealtimeData.fcgi` from the Docker host). On a GEN24, switch on Solar API in its web page under Communication. |
| GoodWe on the home network doesn't answer | Your Docker host must reach the inverter's dongle on UDP port 8899 (or TCP 502 if you chose Modbus TCP). Docker's default bridge network is fine for this. Newer Wi-Fi/LAN Kit 2.0 dongles and ESA inverters often only answer Modbus TCP, and it must be switched on first in the SolarGo app (connect over Bluetooth, then the communication settings). `Connected to …, but it sent no Modbus answer` means the network is fine and Modbus TCP is off, or another app holds the connection. Check the inverter type matches the model. See [Checking the server can reach a device](#checking-the-server-can-reach-a-device). |

### Checking the server can reach a device

Devices read on your home network (inverters, dongles, chargers) are reached
from inside the container. Its log says which kind of failure it is:

- `Could not reach <ip>:<port> (nothing answered …)` or `(no route to host)`:
  the packets aren't getting there. Check the address and the routes below.
- `Could not reach <ip>:<port> (Connection refused)`: something is at that
  address but the port is closed. Modbus TCP is off or on another port.
- `Connected to <ip>:<port>, but it sent no Modbus answer`: the network is
  fine. The device needs Modbus TCP switched on, a different device address
  (unit ID), or another app is holding its only connection.

To test from the container itself (replace the address and port; the image
has `bash` and `curl` but not `nc` or `ping`):

```sh
# TCP: prints "open" if the port accepts a connection
docker exec solarwatch-server bash -c 'timeout 5 bash -c "</dev/tcp/192.168.1.50/502" && echo open || echo closed'
# The same from the Docker host, to compare
nc -vz 192.168.1.50 502
```

If the host reaches the device but the container doesn't, a Docker network is
probably using the same addresses as your home network, so Docker sends that
traffic to its own network instead of your router. Docker hands out
172.17.0.0/16 to 172.31.0.0/16 and then 192.168.x.0/20 ranges, so this
mostly bites home networks in 172.16.0.0/12 or 192.168.x.x. On the Docker
host:

```sh
ip route get 192.168.1.50          # should leave by your LAN interface (eth0, enp…), not br-… or docker0
ip route | grep -E 'docker0|br-'   # the ranges Docker networks use
docker network inspect solarwatch --format '{{range .IPAM.Config}}{{.Subnet}}{{end}}'
```

To fix a clash, either:

- Remove or recreate the clashing Docker network (`docker network ls`, then
  `docker network inspect <name>`), and stop Docker reusing that range by
  setting `default-address-pools` in `/etc/docker/daemon.json`, for example
  `{"default-address-pools":[{"base":"10.200.0.0/16","size":24}]}`, then
  restart Docker and recreate the stacks; or
- Run the server on the host's network: in the stack replace `ports:` and
  `networks:` with `network_mode: host`. The server then answers on port 8080
  of the host (set `SW_PORT` to change it), and cloudflared has to reach it at
  the host's address instead of by container name.
