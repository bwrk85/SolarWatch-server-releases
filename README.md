# SolarWatch server

The SolarWatch server is the optional, always-on half of the [SolarWatch app](https://github.com/bwrk85/SolarWatch-releases). It runs in Docker on a computer or NAS at home that stays on. It reads your solar, battery, EV charger and car around the clock and keeps the history, and the app shows its data from anywhere.

You don't need it to use the app. It helps if you want:

- history with no gaps when your phone is off or away,
- your SolarEdge's history from before SolarWatch, imported when you ask and removable again,
- local inverters (Modbus on your home Wi-Fi) that keep working while you're out,
- chargers that report over OCPP, which only the server can receive.
- SolarWatch on an **iPhone, iPad** or any browser, with no app needed: a password-protected web interface with the same House view (which also shows blood moons, solar eclipses and the International Space Station when they can be seen from your home), graphs (with what was used overnight, from sunset to sunrise), Help and **Settings** as the app, which you can add to your home screen and open like an app, and which can show a QR code to connect the Android app on a phone or wall console without typing,
- the app on several phones, tablets or a wall console at once, all sharing the server's settings (a change on one shows up on the others within seconds), with the app's Console mode for a screen on the wall,
- a solar and home-use forecast for the next days, worked out every hour from Open-Meteo (or Solcast, if you add a free account), your panels and your history, allowing for hot and cold days, shown as a likely range, and checked against what really happened day by day on the Trends page (it only reads and advises),
- an Air con page for a Polyaire AirTouch 4 or 5, iZone, a Daikin Wi-Fi adapter, an ActronAir account, an LG ThinQ account, a Fujitsu FGLair login (experimental), a Mitsubishi Wi-Fi Control login or Sensibo controllers (AirTouch 4, iZone, Daikin, ActronAir, LG, Mitsubishi and Sensibo are untried, with no schedules or automatic control): turn the air conditioner and zones on or off and set temperatures, mode, fan speed and dampers, give zones your own names, see each zone and its temperature, see faults and what common Daikin and Samsung codes mean, temperature graphs and running time per day, on/off schedules, with rooms outside your comfortable range marked, what it has learned about the air conditioner, a guided test run and set-temperature suggestions (apart from what you tap, it only reads and suggests, unless you switch on its control of the set temperature, which is off by default; the controls are not yet tried on a real AirTouch),
- a Grid connection card: single or three phase (filled in from your devices where they say), your electricity network and its usual export limit,
- a Compare plans card: what a bill would have cost on another plan you enter, or pick from the plans retailers publish for your postcode (the ones Energy Made Easy shows), narrowed to single rate or time of use, with or without controlled load, with its rates filled in (time blocks, daily limits, feed-in tariff, supply charge), or with no solar or battery at all, with a best case showing what each plan could have made had the battery and car been run to suit it, and a ranking of the best plans at your postcode, on your own days or an estimated season or year (and, as an optional add-on, an estimate on Amber Electric),
- a notification when a SolarEdge goes offline (after a blackout, say), with its stale figure kept out of your totals and history,
- My saved plans: the plans you pick as yours and your own rates are kept, so you can try one and switch back;
- a battery plan: how long the battery lasts through the forecast, the paid imports to expect, and how much to top up in your free power window to avoid paying, with a phone notification and Home Assistant sensors, how much you could sell from the battery in your high feed-in windows (in a short full-power burst) and still refill free, and how to get your car charged by the time you leave (it only advises unless you switch on grid charging, or selling on a GoodWe or (experimental) Sungrow, which have a dry run first; with a Zappi it can also pause GoodWe, Sungrow, Huawei, SolarEdge, Fronius, Deye / Sunsynk, FoxESS, Sigenergy or SMA battery charging so the car gets the spare solar),
- Home Assistant: run it as a Home Assistant add-on with the dashboard in the sidebar, and get solar, home, battery, grid and EV sensors (with kWh totals for the Energy dashboard) over MQTT. It can read your own Home Assistant power sensors (hot water, pool pump, smart plugs) the other way, too.
- an easy move to new hardware: a full, passphrase-encrypted server backup that you save to your phone or a file share and restore on a new Portainer stack or the Home Assistant add-on (and back again).
- scheduled backups (off until you switch them on): everything or settings only, every day, week or month, kept in the server's data folder, your Google Drive or a file share.

## Set it up

**Settings → Find devices** (in the app or the web interface) searches your home network for inverters, chargers and air conditioners and sets up the ones you choose. If a device's address later changes, the server looks for it by serial number, air conditioners on your network included. It needs no change to the Docker stack.

Follow **[docs/DEPLOY.md](docs/DEPLOY.md)**. It covers installing Docker and Portainer on Linux or Windows, making the two keys, creating the stack from [docker-compose.yml](docker-compose.yml), reaching the server from outside your home, and loading your settings from the app.

The image is public, so no GitHub account or token is needed:

```
ghcr.io/bwrk85/solarwatch-server:latest
```

It runs on x86-64 (Intel or AMD) computers and on 64-bit ARM boards such as the Raspberry Pi 4 or 5 (with a 64-bit OS). The same image works on both: Docker picks the right one. It needs about 512 MB of memory.

## Home Assistant add-on

On Home Assistant OS or Supervised, add this repository in **Settings > Apps > Install app** (bottom right) **> ⋮** (top right) **> Repositories** (before Home Assistant 2026.2: **Settings > Add-ons > Add-on Store > ⋮ > Repositories**):

```
https://github.com/bwrk85/SolarWatch-server-releases
```

then install **SolarWatch server**. Its Documentation tab walks you through the rest. It runs the same image on 64-bit Intel/AMD and 64-bit ARM (Raspberry Pi 4 or 5), and Home Assistant updates it. For MQTT sensors from a Docker install, see [docs/DEPLOY.md](docs/DEPLOY.md#home-assistant-sensors-mqtt-optional).

## Moving to a new server

In the app, **Settings → Installer → Back up server** (or the web interface's **Settings → Installer**, both unlocked with the installer password, `SW_INSTALLER_PASSWORD`) saves everything the server has (history, settings and stored passwords) in one encrypted file, on your phone or on a Windows or NAS file share. Set up the new server (another Portainer stack or the Home Assistant add-on), give it an installer password too, connect the app to it, and tap **Restore server**. See [docs/DEPLOY.md](docs/DEPLOY.md#moving-to-a-new-server).

## Scheduled backups

**Installer → Scheduled backups** (app or web interface) has the server back itself up every day, week or month, everything or settings only, keeping the newest few, in its data folder (`/data/server-backups`), your Google Drive or a Windows/NAS file share. Off until you switch it on. See [docs/DEPLOY.md](docs/DEPLOY.md#backups).

The server measures your battery's usable capacity on quiet nights and notes it under **Settings → Energy and money → Battery and solar panels**, with a button to use it; you're alerted if your figure is more than 10% out.

With a SolarEdge cloud sign-in, open SolarEdge alerts show on the dashboard, gaps are filled from SolarEdge's history and you can see how many of its requests are left. **Settings → Sunrise and sunset → Skip inverter cloud checks overnight** stops asking inverter clouds after dark where there's no battery.

**Installer → Polling** (app or web interface) sets how often each source is read, for installers who want a local inverter read faster or a cloud service more gently. Every source has **Back to default**, so the usual pace never has to be remembered.

**Eco mode check (GoodWe):** Settings → GoodWe says whether a hybrid inverter is in Eco mode, which its own timed charge and discharge slots need. It reads over the home network and changes nothing.

**Schedules** (in the menu of the app and web interface) shows what SolarWatch has planned, is doing and has done for the battery and the car, what is set on a GoodWe's time slots (up to eight) (such as SEMS+ timed charge and discharge) or a Huawei's or Sungrow's periods, and a myenergi Zappi's boost timers. Planned items can be skipped, restored or deleted. A GoodWe's slots can be disabled, re-enabled or deleted with the installer password; Huawei and Sungrow periods and Zappi timers are shown only.

**Installer → Export limit** (app or web interface) shows the grid export limit your inverter holds, and can change it on GoodWe hybrid, Huawei and Sigenergy inverters, with a supervised test to find out a GoodWe's unit, never above the limit entered under Grid connection. It warns when the limit would hold back a discharge and, only if you allow it (ask each time, always or never), raises it to your Grid export limit for that time and puts it back. With another inverter set up, the primary's limit can't be set below 5% of the others' rating. It is new and not yet tried on real hardware.

**Installer → Automatic control** (app or web interface) is one place for everything SolarWatch can do by itself: charging the battery from the grid, selling from it, charging the car to plan and using spare solar for the car. Each has its own switch, showing Off, Dry run or Live; switching one on starts its dry run. You can also choose a charging priority: the usual order, the house battery or the car, which also fills both up in free power windows. A bill target (a bill of nothing, a set credit or a most-you'll-pay amount) holds selling to what gets you there. It starts as a 7-day dry run, and you can go live sooner once there are 7 full days of readings. If selling what's spare can't get there, it can optionally fill the battery from free power to sell (off by default). It can also optionally buy at your cheapest rate to avoid dearer power (off by default, live only after a 7-day dry run). It offers only the battery and charger you have set up, keeps one log for all four (with **Changes only** to hide all but what was changed, or would have been), and has **Put everything in dry run** and **Stop everything** buttons. **Help → Automatic control** has the steps.

**Charge the battery from the grid** lets the server charge a GoodWe, Sungrow SH or Huawei SUN2000 hybrid's battery, or a Tesla Powerwall, from the grid in the free windows the Battery plan picks, over your home network. Alpha ESS, Deye / Sunsynk, Fronius, FoxESS, Sigenergy, SMA (Sunny Boy Storage) and SolarEdge (StorEdge) batteries are supported too, as experimental: they have not been tried on real hardware. It starts off, begins with a 7-day dry run that only logs, reads and lists the inverter's time slots (up to eight) and writes only to the first empty one, keeps to limits you set, and switches itself off if anything looks wrong. **Stop** is always one tap away, also on the web dashboard.

**Car page**: with a car or an EV charger, the web interface and app show the car's charge, the charger, how much of each charge came from solar, the month's cost and recent charges, and keep an odometer record you can export as a CSV file with the charge history, ticking off the readings your fleet company already has.

**Charging by hand** (Zappi): the EV charging card (on the Car page) has Charge now (Fast), Eco+, Eco and Stop, with an optional end time or car charge level (with a SolarWatch server) after which automatic control takes over again.

**Charge the car to plan** lets the server tell a myenergi Zappi, an Easee, a Wallbox, an Evnex (experimental, unofficial), a Sigen AC or DC charger, experimentally an Ohme, a Fronius Wattpilot or a GoodWe EV charger, an OCPP 1.6J charger connected to the server, or a Tesla car itself (with your private key added to the car, only while plugged in at home), when to charge (all but the Zappi are paused and resumed, unless you switch on following spare solar), following the car plan: full speed in a free window or at the cheapest paid hours to reach the car's minimum by departure, and spare solar only otherwise (a Zappi rests Stopped when there is nothing to charge). It starts off, begins with a 7-day dry run that only logs, and Stop puts the charger back. It is new and hasn't been tried on real chargers or cars. With any of them but the Zappi (which is switched between Stopped and Eco+ instead) it can also follow spare solar (experimental): most are told how many amps to take, and an Ohme or Sigen DC charger is switched on and off.

## Updates

New versions are listed under [Releases](../../releases). Once the server is set up, the app's **Settings → App → App updates** can update it for you through Portainer, and it adds anything new that a version needs in the stack. You can also redeploy the stack in Portainer with **Re-pull image** switched on.

## Files here

| File | What it is |
| --- | --- |
| `docker-compose.yml` | The stack to paste into Portainer. |
| `.env.example` | The environment variables, for running with plain `docker compose`. |
| `docs/DEPLOY.md` | The setup guide. |
| `docs/API.md` | The server's API, for the curious. |
| `deploy/compose-changes.json` | What each version adds to the stack, read by the app's updater. |
| `repository.yaml`, `solarwatch_server/` | The Home Assistant add-on repository and the add-on. |

These files are copied here from each release, so they always match the newest image.
