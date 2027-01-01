# SolarWatch server add-on

This add-on runs the SolarWatch server inside Home Assistant, instead of as
its own Docker stack. It's the same server: it polls every source the
SolarWatch app supports (inverters, batteries, EV chargers and cars, plus Amber
prices as an optional extra) around the clock, keeps the history, and the phone app shows its data.

It needs Home Assistant OS or a Supervised install (the ones with **Settings >
Apps**), on a 64-bit Intel/AMD computer or a 64-bit ARM board such as a
Raspberry Pi 4 or 5.

## Installing

Home Assistant 2026.2 renamed add-ons to apps. These steps use the new names;
on older versions, read **Settings > Add-ons > Add-on Store** for **Settings >
Apps > Install app**.

1. In Home Assistant open **Settings > Apps**, press **Install app** at the
   bottom right, then the **⋮** menu at the top right > **Repositories**.
2. Add `https://github.com/bwrk85/SolarWatch-server-releases` and close the
   box. **SolarWatch server** appears in the store (refresh the page if not).
3. Open it and press **Install**.
4. On the **Configuration** tab, fill in:
   - **API key**: at least 24 random characters. The app sends it with every
     request. A password manager's generator is a good way to make one.
   - **Secret key**: at least 32 random characters, different from the API
     key. It encrypts the passwords and tokens the server stores. Keep a copy
     somewhere safe.
   - **Web password** (optional): only needed to open the dashboard outside
     Home Assistant, at `http://<Home Assistant's address>:8787`.
   - **Installer password** (optional, 12+ characters): unlocks the Installer
     section in the app and the dashboard, where server backups, restores,
     moving to a new machine and resetting the server live. Leave it blank to
     keep those off; you can add it here later.
   - **Log folder** (optional): where the log files are saved. Leave it blank to
     keep them inside the add-on. To read them from another computer through the
     Samba share add-on, use a folder under `/share`, such as
     `/share/solarwatch-logs`. For a NAS or Windows share, see
     [Logs on a network share](#logs-on-a-network-share).
   Press **Save**.
5. On the **Info** tab, turn on **Show in sidebar** and press **Start**. The
   **Log** tab should say `SolarWatch server ... on port 8080` and
   `Running as a Home Assistant add-on`. If it says a key is missing or too
   short, it also prints a freshly made one you can paste in.

If you leave a key empty, the add-on stops straight away and the Log tab says
which one, with a suggestion.

## Log folder

**Log folder** on the Configuration tab takes a folder, such as
`/share/solarwatch-logs`. Press **Save** and restart the add-on; the **Log**
tab's start-up line shows the folder in use. To read the files from another
computer, install the **Samba share** add-on and open the `share` folder. It
asks for the user name and password set on the Samba share add-on's own
Configuration tab.

### Logs on a network share

Log folder takes no `smb://` address or login. Let Home Assistant connect to
the share instead:

1. Open **Settings > System > Storage** and press **Add network storage**.
2. Give it a name such as `logs`, set **Usage** to **Share**, and enter the
   server, share name, user name and password.
3. Set the add-on's **Log folder** to `/share/logs` (the name from step 2), or
   a folder inside it, then **Save** and restart the add-on.

Home Assistant connects network storage so that only its administrator (root)
can write to it. In that case the add-on's server, which otherwise runs as an
ordinary user, keeps the right to ignore file permissions inside the add-on,
and the **Log** tab says so.

## Connecting the app

In the app open **Settings > SolarWatch server > Use a SolarWatch server**.
Enter the **Server address** `http://<Home Assistant's address>:8787` (for
example `http://homeassistant.local:8787` or `http://192.168.1.20:8787`) and
the **API key**, tap **Test connection**, then **Use SolarWatch server**. The
app sends its settings, logins and history to the server, and the server
takes over polling.

To use it away from home, put a Cloudflare tunnel in front of port 8787 as
described in the server's
[DEPLOY.md](https://github.com/bwrk85/SolarWatch-server-releases/blob/main/docs/DEPLOY.md)
(the Cloudflared add-on works too).

Port 8787 can be changed on the add-on's **Configuration** tab under
**Network**.

## The dashboard

Open **SolarWatch** in Home Assistant's sidebar. Home Assistant signs you in,
so there's no separate password there. It's the same read-only dashboard as
the server's web interface: the House view, graphs, EV charging, CSV download
and Help.

## Sensors for Home Assistant (MQTT)

The server can publish its live figures and energy totals to MQTT, and Home
Assistant adds them by itself as a device called **SolarWatch**.

1. Install the **Mosquitto broker** add-on (Settings > Apps > Install app)
   and start it, then add the **MQTT** integration when Home Assistant offers
   it (Settings > Devices & services).
2. Restart the SolarWatch server add-on so it picks up the broker.
3. In the app open **Settings > SolarWatch server > Home Assistant (MQTT)**,
   switch on **Publish to MQTT**, leave the broker blank (it uses Home
   Assistant's) and press **Save**. The status line should say **Connected**.
4. In Home Assistant open **Settings > Devices & services > MQTT > SolarWatch**
   to see the sensors.

For the Energy dashboard (Settings > Dashboards > Energy):

| Energy dashboard | SolarWatch sensor |
| --- | --- |
| Grid consumption | Grid import energy |
| Return to grid | Grid export energy |
| Solar production | Solar energy |
| Home battery: energy going in | Battery charge energy |
| Home battery: energy coming out | Battery discharge energy |
| Individual devices | EV charging energy |

The energy totals start at 0 the first time and only go up; Home Assistant
works out each hour's and day's share. Power figures are in watts (grid
positive when importing, battery positive when discharging, as in the app),
and also come split into import/export and charge/discharge.

### Reading your Home Assistant sensors

SolarWatch can also show power sensors you already have in Home Assistant,
such as a hot water system, pool pump or smart plug. Send each one to MQTT,
for example with MQTT Statestream in `configuration.yaml`:

```yaml
mqtt_statestream:
  base_topic: ha_states
  include:
    entities:
      - sensor.hot_water_power
```

Then in the app (Settings > SolarWatch server > Home Assistant (MQTT)) tap
**Add sensor** under **Read from Home Assistant**, enter a name, the topic
`ha_states/sensor/hot_water_power/state` and W or kW, and press **Save**.

## Updates

Home Assistant updates the add-on: when a new version is released it shows
up under **Settings > Updates** (or on the add-on's Info tab). The app's
**Update server** and **Remove old server images** controls are for the
Portainer stack, so the app hides them when its server is this add-on.

## EV chargers over OCPP

With **Settings > Installer > Car charging** switched on, the server can also pause and resume an OCPP charger (a charging limit of 0 A) following the car plan. It starts off and begins with a 7-day dry run.

Chargers that speak OCPP 1.6J connect to port 9000, which is off by default.
Set a port for **9000/tcp** under **Network** on the Configuration tab, then
point the charger at `ws://<Home Assistant's address>:<that port>/ocpp`.

## Local Modbus

Local Modbus allows one client at a time. If a Home Assistant integration
(SolarEdge Modbus, Sungrow, Huawei Solar and so on) already reads the same
inverter, the two will take turns failing. Use one or the other, or use
SolarWatch's MQTT sensors in place of that integration.

## Backups

Home Assistant's backups include the add-on's data (the database and
settings). The add-on is stopped for a moment while it's backed up, so the
database is copied whole. Home Assistant can keep its backups on a network
share, Google Drive or Home Assistant Cloud, and restoring one on a new Home
Assistant brings the add-on back as it was. Keep your secret key too: a
restored Home Assistant backup needs the same one.

The add-on can also back itself up on a schedule: **Installer > Scheduled
backups** in the app or the dashboard's Settings. Choose everything or
settings only, how often, how many to keep, and where: the add-on's data
folder (left out of Home Assistant's backups, which already hold the
database), your Google Drive, or a Windows/NAS file share. It's off until you switch it on; the app's **Help >
Scheduled server backups** has the Google Drive steps.

## Moving to or from another server

The app's full server backup moves everything (history, settings, stored
passwords, MQTT settings and energy totals) between any two SolarWatch
servers: a Portainer stack to this add-on, this add-on to a new Home
Assistant, or back to Portainer. The new server can have a different secret
key.

1. In the app, connected to the old server: **Settings > SolarWatch server >
   Installer**, unlock it with the installer password, then **Back up
   server**. Choose a passphrase and save the
   file on the phone (Google Drive and other cloud drives show up in the
   picker too) or on a Windows/NAS file share (**File share** sets it up).
2. Install and start this add-on with an **Installer password** set, then
   connect the app to it as above.
3. **Installer** (unlocked with this add-on's installer password) **> Restore
   server**, pick the backup and enter its
   passphrase. The add-on restarts by itself to finish.
4. Stop the old server so the two don't both poll the same devices or send the
   same sensors.

Restoring from the phone through a Cloudflare tunnel is limited to 100 MB on
Cloudflare's free plan; for a bigger backup, connect the app to Home
Assistant's home address (port 8787) or use the file share.
