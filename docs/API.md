# SolarWatch server API (v1)

Every `/api/v1` request needs the API key, as `X-Api-Key: <key>` (preferred,
since Cloudflare Access can use `Authorization` itself) or
`Authorization: Bearer <key>`. Through Cloudflare Access, also send
`CF-Access-Client-Id` and `CF-Access-Client-Secret`. (The web interface's
read-only calls are the one exception; see [Web interface](#web-interface).)

Conventions: times are epoch milliseconds (UTC); `from`/`to` also accept ISO
times like `2026-12-11T00:00:00Z`. Days are ISO dates in the server's time
zone. Power in watts, energy in kWh, money in dollars. Grid positive =
importing, battery positive = discharging. Errors come back as
`{"error": "plain words"}` with a 4xx/5xx status. When something the server relies on fails (Portainer, a plan register), the status is 424, not 502, because Cloudflare replaces the body of a 502 with its own page.

## Status

| Method and path | What it does |
| --- | --- |
| `GET /health` | No key needed. `{"ok":true}` when the server is up. |
| `GET /api/v1/info` | Version, time zone, earliest and latest reading, row counts, last roll-up time, `cloudflareAccessCheck`, and `homeAssistantAddon` (true when running as a Home Assistant add-on, which Home Assistant updates rather than Portainer). |
| `GET /api/v1/live` | The latest balance (`snapshot`, whose `pvTodayKWh` is today's solar integrated from the stored readings, the same total as the graphs and Trends, not the inverters' own daily counters, and whose `boughtTodayKWh`, `soldTodayKWh`, `chargedTodayKWh` and `dischargedTodayKWh` are the grid and home battery energy so far today, worked out the same way; which also has `layout`: `inverters`, `hasSolar`, `hasBattery`, `hasEvCharger`, and `plug`: whether a car is plugged in, in words, and, with a Zappi, `evMode` (`Eco`, `Eco+`, `Fast` or `Stopped`) and `evAddedKWh`: energy added to the car this session), `sky` (`night`, `phase`: the time of day the House shows, `night`, `dawn` (first light, the sun 6° below the horizon, to sunrise), `day` or `dusk` (sunset to last light), `dayFraction` from 0 at sunrise to 1 at sunset, `moonPhase` from 0 new through 0.25 first quarter, 0.5 full and 0.75 last quarter, `moonName` such as `Waxing gibbous`, `south` (south of the equator, where a waxing moon is lit on the left), `located`, and `weather`: the forecast from Open-Meteo, or null without a location or forecast, with `label`, `condition` (`CLEAR`, `PARTLY_CLOUDY`, `CLOUDY`, `OVERCAST`, `FOG`, `DRIZZLE`, `RAIN`, `SNOW` or `THUNDERSTORM`), `cloudCoverPct`, `code` (WMO), `at`, and what the House view draws: `clouds` 0 to 7, and `grey`, `rain`, `snow` and `fog` from 0 to 1, and `lightning`; all worked out from the saved location, which isn't sent; and `events`: eclipses, blood moons and space station passes seen from the saved location that are being announced or happening, the first being the one the House labels, each with `kind` (`solar_eclipse`, `blood_moon` or `iss`), `start` and `end` (ms), `partial` and `label`), each source's status (`sources`: `enabled`, `lastSuccess`, `lastError`, `detail`), each source's last reading (`readings`, keyed by source such as `GOODWE`, `ZAPPI`, `WALL_CONNECTOR`, `SIGEN_DC_CHARGER`, `SIGEN_AC_CHARGER`, `WATTPILOT`, `OCPP_CHARGER`, `OHME`, `EASEE`, `WALLBOX`, `TESLA_FLEET`, `TESLA_CAR`, `VEHICLE` (car charge estimate) or `AMBER` (prices: `buyCents`, `sellCents`, `descriptor`, `spike` and `renewablesPct` in `detail`); a car's reading has `socPct` and `rangeKm`, `charging`, `pluggedIn`, `chargingW` and `name` in `detail`, and `full_in_min` in `raw` while it's charging and the car's battery size is known (the minutes to full at the average charging power of the last 30 minutes, or the current power when the Zappi is in Fast mode); an EV charger's reading has `evW`, `plug` and `sessionKWh` in `detail`), and `wire`: the same readings in the app's exact format (core `ServerWire`), which the app's server mode uses. `battery` (null until the battery's usable capacity is set in Battery and solar panels, or when the battery's charge isn't known) has `usableKWh`, `reservePct`, `storedKWh`, `aboveReserveKWh`, `toFullKWh`, `minutesToReserve` and `minutesToFull` at the current rate (null when that isn't happening) and `summary` in words. `alerts` lists the alerts that are on now, each with `kind` (`PAYING_FOR_GRID`: more than 150 W bought from the grid for 5 minutes at a price above zero, from Amber's live price or the purchase rates; `BATTERY_AT_RESERVE`: the battery at or within 1% of its reserve for 5 minutes; `SOLAREDGE_OFFLINE`: the SolarEdge has stopped reporting in daylight, `since` being its last good figure, cleared after two good readings; while it looks stale it is left out of `snapshot` and `wire`, whose `solarEdgeOffline` says it is offline and `solarEdgeOutages` lists the outages as `fromMs-toMs;…` (no `toMs` while it's still off); `TOP_UP_ADVISED`: the battery plan says it will run short and buying power in a free window beforehand would avoid paying, with the advice in `text`, staying on for 30 minutes after the advice stops; `BATTERY_CAPACITY`: at least three nights measure the battery more than 10% from `batteryUsableKWh` (see `/api/v1/battery/capacity`), off again under 8%; `since` is when it first was; `ALLOWANCE_LOW`: a free window's daily allowance has under 1 kWh left or will be gone within 30 minutes at the present draw; `ALLOWANCE_EXCEEDED`: the allowance has run out and the house is still importing at the over-allowance rate; both come and go as the allowance does, with no hold), `title`, `text` in words and `since` (ms); an alert stays on until it has been clear for 15 minutes, and `since` stays the same while it's on. They're in `wire` too, for the app's notifications. `actions` lists what the battery and car charging control did in the last 24 hours (oldest first, at most 30), each with `id` (only grows, so a device can remember the last one it showed), `category` (`BATTERY`, `EV`, `PROBLEMS` or `DRY_RUN`), `title`, `text` in words and `at` (ms); plain information lines in the control log aren't included. While a dry run action is on, `dryActive` is true in `wire`, and `upcoming` there lists the stop warnings still to come (same shape as `actions`; `at` is when to show it, 5 minutes before the action ends), so the app can set a phone alarm. When a warning comes due it also appears in `actions` as a `DRY_RUN` line. The app and the web page turn new ones into notifications, for the kinds the person has switched on; the choice is kept on each phone or browser, not on the server. Also in `wire`. `extras` lists the Home Assistant sensors read over MQTT that sent something in the last 10 minutes: `name`, `watts` and `at` (ms), also inside `wire`. `settingsRevision` (also inside `wire`) is a short fingerprint of the settings that changes whenever any setting does; the app copies the settings again when it changes, so a change made on the web or another device reaches every app within seconds. Updated every 10 s. With the setting `solarEdgeFastMode` on (the default), the SolarEdge website's live power is read every 15 s for 45 s after each call to this endpoint, and once a minute otherwise or for an hour after SolarEdge asks to slow down. Add `?idle=1` (the web page does while its tab is hidden) to read without counting as someone watching. |
| `POST /api/v1/refresh` | Restarts every poller and lifts any pause after a refused sign-in. |
| `POST /api/v1/solcast/test` | Body `{apiKey, siteIds}`: asks Solcast for each rooftop site with the key and site IDs sent (blank ones use the saved ones; nothing is saved) and answers `{ok, message}`, or an error saying what Solcast refused (wrong key, unknown site ID, requests used up). Spends one of the day's 10 free requests per site. |

## Web interface

With `SW_WEB_PASSWORD` set, the server also serves a web interface for
browsers: a dashboard, a Settings page and Help. Without it, these pages
answer 404 with a note saying how to turn it on. When the server checks
Cloudflare Access, the pages need the Access token too (unless `SW_CF_ACCESS_WEB=false`, which lets the pages and the calls made with a web sign-in through without it; calls with the API key still need it). `POST /logout` also redirects to `/cdn-cgi/access/logout` when the request came through Cloudflare Access, ending that session too.

| Method and path | What it does |
| --- | --- |
| `GET /` | The dashboard; redirects to `/login` when not signed in. |
| `GET /settings` | The Settings page; redirects to `/login` when not signed in, 404 when `SW_WEB_READ_ONLY` is on. |
| `GET /help` | The app's Help topics, in the app's folding sections with search; redirects to `/login` when not signed in. |
| `GET /login` | The sign-in page. |
| `POST /login` | Form field `password`. On success sets the `sw_session` cookie (`HttpOnly`, `SameSite=Strict`, `Secure` over HTTPS) and redirects to `/`. Wrong passwords count towards a block of 10 in 10 minutes per address, kept apart from wrong API keys. A post whose `Origin` is another site is refused. |
| `POST /logout` | Ends the sign-in and redirects to `/login`. |
| `GET /web/app.js`, `/web/house.js`, `/web/house-photo.js` (and its pictures, `/web/house-photo-<name>.webp` and `.jpg`), `/web/help.js`, `/web/settings.js`, `/web/install.js`, `/web/app.css`, `/web/house-photo.css`, `/web/icon.svg` | The pages' scripts, styles and icon (no data in them). |
| `GET /web/manifest.webmanifest`, `/web/icon-192.png`, `/web/icon-512.png`, `/web/apple-touch-icon.png`, `GET /sw.js` | What a phone needs to add the web interface to its home screen (no sign-in needed, no data in them). The service worker caches nothing. |

A signed-in browser may call these, with the `sw_session` cookie and the
header `X-SolarWatch-Web: 1` instead of the API key: `GET /api/v1/info`,
`/api/v1/live`, `/api/v1/history/samples`, `/api/v1/history/rollups`,
`/api/v1/history/days`, `/api/v1/history/imports`, `/api/v1/history/imports/note`, `/api/v1/history/nights`, `/api/v1/history/goal`, `/api/v1/climate`, `/api/v1/climate/history`, `/api/v1/climate/schedules`, `/api/v1/car`, `/api/v1/car/record.csv` and `/api/v1/history/csv`, and for the Settings page
(unless `SW_WEB_READ_ONLY` is on): `GET` and `PATCH /api/v1/settings`
(secrets always come back masked, even with `?reveal=true`),
`POST /api/v1/settings/check`, `POST /api/v1/settings/import-backup`,
the Find devices calls (`GET /api/v1/discovery` and `POST /api/v1/discovery/scan`, `/stop`, `/setup` and `/move`),
`POST /api/v1/sell-control` and its `/stop`, `/test`, `/approve` and `/put-back`,
`GET /api/v1/goodwe/stations`, `GET /api/v1/goodwe/eco-mode`, the plan browser's `GET /api/v1/plans/brands`, `/plans/retailers`, `/plans/search`, `/plans/search-all` and `/plans/detail`, `POST /api/v1/diagnostics/report`, the SolarEdge and Tesla sign-in calls,
`GET`/`PUT /api/v1/mqtt` with `POST /api/v1/mqtt/find-sensors` and `/find-brokers`, `GET`/`PUT /api/v1/logging`, the sharing calls (`GET /api/v1/share`, `POST /api/v1/share/delete`, `GET /api/v1/diagnostics/preview`, `POST /api/v1/diagnostics/send` and `POST /api/v1/diagnostics/trace`) and
the `/api/v1/charge-pause` calls (reading, saving, `/stop` and `/test`; with the installer password for all but reading and Stop), the `/api/v1/export-limit` calls (reading; changing, putting back, testing and the discharge choices need the installer password, stopping doesn't), `GET` and `POST /api/v1/zappi`, `POST /api/v1/car/odometer` and `/odometer/remove`, `POST /api/v1/refresh`, `POST /api/v1/solcast/test`, `POST /api/v1/climate/test`, `POST /api/v1/climate/command`, `POST /api/v1/climate/zone-name`, `POST /api/v1/climate/schedules` and `/remove`, the `/api/v1/climate-control` calls (with the installer password for all but reading and Stop), `GET /api/v1/history/compare` and `/compare/rank`, `POST /api/v1/history/imports/solaredge`, `/save` and `/discard`, `DELETE /api/v1/history/imports/{id}`, `GET /api/v1/plans/retailers`, `GET /api/v1/control`, `POST /api/v1/control`, `POST /api/v1/control/slots`, `/approve`, `POST /api/v1/control/stop` and `POST /api/v1/control/stop-all`, `GET /api/v1/control/auto`, `GET /api/v1/control/log`, `GET /api/v1/schedules`, `POST /api/v1/schedules/skip`, `/restore` and `/slot` (the last also needs the installer unlock) and `POST /api/v1/control/dry-run-all` and `POST /api/v1/control/priority` and `POST /api/v1/control/bill-target` (Automatic control; grid charging's own calls; and `GET /api/v1/ev-control`, `POST /api/v1/ev-control` and `POST /api/v1/ev-control/stop` for Car charging, the same way; switching it on or changing it still needs the installer unlock), plus `POST /api/v1/connection-qr` (which also needs the
web password again, see "Connection QR code") and the Installer section's calls
(`/api/v1/installer` and everything under `/api/v1/migration`), which also need
an installer unlock (see "Installer section"). Anything else (logs, settings
backups, export, import, updates, `PUT /api/v1/settings`) answers `403`
without the API key.

As a Home Assistant add-on, the dashboard also opens through Home Assistant's
ingress (the SolarWatch panel in the sidebar). Home Assistant signs the person
in, so requests from its ingress proxy (`172.30.32.2`, with an
`X-Ingress-Path` header) need no web password or cookie, and may make the same
calls with `X-SolarWatch-Web: 1`. This only applies to the add-on.
Links and redirects in the pages are relative so they work under ingress's
path.

## Connection QR code

| Method and path | What it does |
| --- | --- |
| `POST /api/v1/connection-qr` | Body `{"url", "cfClientId", "cfClientSecret", "password", "dark"}`; `dark: true` draws light squares on black, which glare less into a front camera. Answers an SVG (`image/svg+xml`, `Cache-Control: no-store`) of a QR code holding `solarwatch://connect?v=1&url=…&key=…&cfid=…&cfsecret=…`: the given address, this server's API key and the Cloudflare Access token, if given. The Android app's **Scan QR code** reads it to set up a device that can't paste. With the API key, `password` isn't needed. From a web sign-in, `password` must be the web password (`403` "Wrong web password" otherwise; 10 wrong in 10 minutes blocks the address for a while), except through Home Assistant's ingress. `url` must start with `http://` or `https://`; give both Access fields or neither (`400` otherwise). Nothing is stored or logged. |

## Home Assistant (MQTT)

The server can publish its live figures and energy totals to an MQTT broker,
announced with Home Assistant's MQTT discovery. Off until switched on.

| Method and path | What it does |
| --- | --- |
| `GET /api/v1/mqtt` | `{"settings": {"enabled", "host", "port", "tls", "username", "password", "topicPrefix", "discoveryPrefix", "intervalSeconds", "extraSensors"}, "connected", "broker", "brokerFrom", "lastError", "lastPublished", "sensors", "serverBroker", "homeAssistantAddon"}`. The password comes back as `********` when one is saved. `broker` is the `host:port` in use; `brokerFrom` is `app` or `server` (from `SW_MQTT_HOST`, or Home Assistant's broker for the add-on); `serverBroker` is that server broker, used when `host` is blank. `sensors` counts the sensors announced so far. `extraSensors` lists the Home Assistant sensors the server reads from the broker while publishing is on: `name`, `topic` (exact, no `+` or `#`) and `unit` (`W` or `KW`); each message on the topic is a number, or JSON with `value`, `state` or `power`. |
| `PUT /api/v1/mqtt` | Saves the settings (same fields as `settings`; a missing or `********` password keeps the saved one, and a missing `extraSensors` keeps the saved sensors; up to 20, blank rows dropped) and reconnects. `400` with the reason if a value isn't valid. Answers like `GET`. |
| `POST /api/v1/mqtt/find-sensors` | The same body as `PUT` (nothing is saved). Listens on the broker for a few seconds and answers `{"sensors": [{"name", "topic", "unit", "watts"?}], "problem"}`: power sensors announced with Home Assistant discovery, or sent by MQTT Statestream. SolarWatch's own are left out. |
| `POST /api/v1/mqtt/find-brokers` | `{"network"?}` (blank uses the network of a device already set up). Answers `{"brokers": ["192.168.1.20"], "problem"}`: addresses that answer as an MQTT broker on port 1883. No sign-in is sent. |

Topics, with the default prefix `solarwatch`: `solarwatch/status` is `online`
or `offline` (retained, and the connection's last will);
`solarwatch/sensor/<name>` holds each value as a plain number (retained);
discovery goes to `homeassistant/sensor/solarwatch/<name>/config`. A sensor is
announced once it first has a value, so a system without a battery or EV
charger gets no battery or EV sensors. The sensors are announced again when
Home Assistant publishes `online` on `homeassistant/status`.

| Name | Unit | What it is |
| --- | --- | --- |
| `solar_power`, `home_power`, `consumption_power` | W | Solar, home use without the EV, and everything including the EV. |
| `grid_power`, `grid_import_power`, `grid_export_power` | W | Grid (positive importing), and each direction on its own. |
| `battery_power`, `battery_charge_power`, `battery_discharge_power` | W | Battery (positive discharging), and each direction on its own. |
| `battery_level`, `car_battery_level` | % | Home battery and car charge. |
| `ev_charge_power` | W | EV charging. |
| `self_powered` | % | Share of use not drawn from the grid. |
| `plan_paid_imports`, `plan_top_up` | kWh | From the battery plan: grid power expected to be paid for in the days ahead, and the top-up advised in a free window. Only present while a plan exists. |
| `plan_ev_needed` | kWh | From the battery plan: what the car still needs to reach its minimum charge by departure (only with a car goal set). |
| `plan_hours_until_grid` | h | From the battery plan: how long the battery lasts before the home needs the grid. |
| `solar_energy`, `home_energy`, `grid_import_energy`, `grid_export_energy`, `battery_charge_energy`, `battery_discharge_energy`, `ev_charge_energy` | kWh | Totals that only go up (`total_increasing`), added up from the live power and kept across restarts, for Home Assistant's Energy dashboard. |

Power sensors go unavailable if nothing new arrives for 3 publish intervals
(at least 2 minutes).

## Tesla public key

`GET /.well-known/appspecific/com.tesla.3p.public-key.pem` (no API key) serves `teslaFleetPublicKey` from the settings, so Tesla can check the domain of the owner's Fleet API app when it's registered. 404 when none is set. Its private half, `teslaCommandKey` (masked like other secrets), is only used to sign car charging commands.

## OCPP (separate port)

`ws://<server>:9000/ocpp/<charge point ID>` (port `SW_OCPP_PORT`, default 9000, `0` = off) is an OCPP 1.6J central system for EV chargers, with subprotocol `ocpp1.6`. It has no API key: keep it on the home network. It answers `BootNotification`, `Heartbeat`, `StatusNotification`, `MeterValues`, `Start/StopTransaction`, `Authorize` (always accepted) and `DataTransfer` (`UnknownVendorId`), and asks each charger for `MeterValueSampleInterval=10`. The charger shows in `/api/v1/live` as `OCPP_CHARGER` once `ocppEnabled` is set (and `ocppChargePointId`, if more than one charger connects).

## History

| Method and path | What it does |
| --- | --- |
| `GET /api/v1/history/samples?from&to[&filled=true]` | Minute readings (at most 62 days). `filled=true` adds worked-out readings across gaps, flagged `estimated`, exactly as the app's Trends tab. |
| `GET /api/v1/history/imports` | History imported from before SolarWatch: `state` (`idle`, `fetching` with `done` and `total` weeks, `ready` with a `preview`, `saving`, `saved` with `readings`, or `failed` with `message`) and `batches` (`id`, `sourceLabel`, `first`, `last` in epoch ms, `readings`). The `preview` has `first`, `last`, `days`, `solarKWh`, `homeKWh`, `importKWh`, `exportKWh` (the last three absent when not measured) and any `warning`. |
| `POST /api/v1/history/imports/{action}` | `solaredge` starts fetching the SolarEdge's history through the mySolarEdge login, stopping before the day the `systemChanges` setting says a new main inverter went in (or before the first recorded day when the SolarEdge is still the main one); nothing is saved until `save`. `discard` drops what was fetched. |
| `DELETE /api/v1/history/imports/{id}` | Removes everything one import added and rebuilds those days' roll-ups. |
| `GET /api/v1/history/imports/note?from&to` | `note`: what the dashboard says under a period that reaches back before a system change or holds imported days; absent otherwise. |
| `POST /api/v1/history/samples` | Adds or replaces readings: a JSON array of the same objects (`batch` marks imported ones, which are never pruned or shared) (up to 200,000 per request). Roll-ups for those days are rebuilt within 5 minutes. |
| `GET /api/v1/history/raw?from&to` | Every 10-second tick (at most 3 days; kept for `SW_RAW_RETENTION_DAYS`, 14 by default). |
| `GET /api/v1/history/extras?from&to` | One reading a minute from each Home Assistant sensor read over MQTT (up to 62 days at a time): `name`, `watts` and `at` (epoch ms, on the minute), oldest first. Kept as long as the minute history. |
| `GET /api/v1/history/prices?from&to` | Amber Electric's actual half-hour prices the server has fetched (up to 62 days at a time): `start` and `end` (epoch ms), `buyCents` and `sellCents` (cents per kWh, sell positive when exporting earns). With Amber set up, the daily totals and `/history/goal` price grid power and exports with these wherever they're known. The app copies them in server mode. |
| `GET /api/v1/history/cars?from&to` | The cars' charge level and odometer as they were read (up to 62 days at a time): `at` (epoch ms), `car`, `socPct` and `odometerKm`. Kept for as long as the server's data. The app copies them in server mode. |
| `GET /api/v1/history/points?from&to` / `POST` | The sources' own history (Zappi minutes, SolarEdge website or cloud quarter-hours, FoxESS, Alpha ESS, Tesla Fleet and Fronius five-minute records, Easee and Ohme hourly car charging and Evnex sessions) used to fill gaps. Readings taken during a SolarEdge outage (see `/live`) are corrected as they are read, everywhere: SolarEdge's own figure for that time where it has one, otherwise none, with solar and home use worked out again. |
| `GET /api/v1/history/rollups?period=5m\|hour&from&to` | Energy per 5 minutes (up to 62 days) or per hour (up to 400 days): `solarKWh`, `homeKWh`, `gridImportKWh`, `gridExportKWh`, `batteryChargeKWh`, `batteryDischargeKWh`, `evKWh`, average `socPct`, and `coveredS`/`estimatedS` seconds. |
| `GET /api/v1/history/nights?from=YYYY-MM-DD&to=YYYY-MM-DD` | Usage from sunset to sunrise, up to 62 nights, each dated by the morning it ends on: `nights` with `start`, `end`, `homeKWh`, `batteryKWh` (discharged), `gridKWh`, `evKWh`, `coveredHours`, `possibleHours`, `socStartPct`, `socEndPct`, `soldKWh`, and where the discharge went (`batteryToHomeKWh`, `batteryToEvKWh`, `batteryToGridKWh`). Asked for one night, `points` holds 10-minute averages (`t`, `homeW`, `batteryW`, `gridW`, `evW`). `located` is false until the home's location is set. |
| `GET /api/v1/history/days?from=YYYY-MM-DD&to=YYYY-MM-DD` | Daily totals with money: the energies above plus `exportEarnings`, `importCost`, `supplyCharge`, `net`, `selfPoweredPct`, `coveredHours`, `estimatedHours`. |
| `GET /api/v1/battery/capacity` | The battery's measured usable capacity, worked out from the last 30 days of readings (hourly, and at once when the capacity or purchase rates change): between 7 pm and 7 am, while there is no solar, nothing bought from the grid and the battery discharging, the energy it gave divided by the share of its charge that went, timed between steps of the percentage, over at least 30 minutes and 5%. `note` is the lines shown under the capacity setting (`{date:yyyy-mm-dd}` stands for a date), `suggestedKWh` the median of the last five nights when it differs from the setting (else null) and `button` its label. Not measured with more than one battery reporting. Change the setting with `PATCH /api/v1/settings` `{"batteryUsableKWh": …}`. Also readable from the web interface. |
| `GET /api/v1/forecast` | The solar and home-use forecast, worked out every hour from Open-Meteo (or Solcast, when `solcastApiKey` and `solcastSiteIds` are set and `solcastEnabled` isn't switched off; the server keeps recording both forecasts either way), the panels in Settings (Battery and solar panels: each group of panels says which inverter it is on, `solarArrays` as `kW,tilt,facing[,inverter]` groups separated by `;`, and `inverterLimits` gives each inverter's own limit in kW, inverter 1 first, with `inverterAcLimitKW` as an optional limit for all of them together; plus the location) and the history: `hours` (each `start` in epoch ms, `solarKWh`, `homeKWh` the home's usual use at that hour on that weekday or null with no readings to learn from, `tempC`, `cloudCoverPct`), `generatedAt`, `arrays` (panel groups used), `solarSource` (`Open-Meteo`, or `Solcast` when Solcast covers at least a day of the hours (or half of them)), `homeTempKWhPerDegree` (extra kWh a day the home uses per degree of heating or cooling, when the history clearly shows it, else absent: the home use is then adjusted to each day's forecast temperature), `solcast` (a status line such as "Solcast: 4 of 10 free requests used today.", or why Solcast isn't being used; absent when Solcast isn't set up), `homeDays` (days of readings the home profile learned from) and `calibration`: `factor` (how far the weather model was scaled to what the system really makes, from `days` recent days; under 3 days it's 1.0, the plain model). `checks` lists past days (up to the last 40) the forecast was checked on: `date`, `predictedSolarKWh` (the forecast kept the evening before) `actualSolarKWh`, and `openMeteoKWh` / `solcastKWh` (what each source predicted, when recorded; `predictedSolarKWh` is the selected source's). Without a location or panels there are no `hours`, and `problem` says what to set. Also readable from the web interface.. `past` lists the last few whole days as they really went (`date`, `solarKWh`, `homeKWh` and `battery` as `[epoch ms, percent]` hourly points), for the Next days chart to scroll back over. `today` (absent when nothing was kept) is what was forecast yesterday evening for today: `date`, `solarKWh` (from the selected source), and `homeKWh` and `cloudPct` when they were recorded. |
| `GET /api/v1/climate` | The air conditioner as last read from its AirTouch console, iZone system, Daikin adapter, Sensibo, ActronAir, LG ThinQ, MELView or FGLair account: `at` (epoch ms), `units` (each `number`, `name`, `on`, `mode`, `fan`, `setPoint`, `temperature`, `error` (the status code), `errorText` (the console's own fault text, such as `LC`), `text`, and `fault` (such as `Error LC`, only when there is one) with `faultHelp` (`title`, `meaning`, `advice` and `note`, what tapping the fault shows)), `zones` (each `number`, `name`, `unit`, `on`, `open` %, `temperatureControl`, `setPoint`, `temperature` (null without a sensor), `lowBattery`, `text` and `comfort` (`COLD`, `OK` or `HOT`)), `bands` (the settings `comfortBands`) and `message`, why there is no reading or why it is old. Empty apart from `bands` when no AirTouch is set up. The settings are `airTouchEnabled`, `airTouchHost`, `airTouchPort` (9005, which means 9004 for an AirTouch 4), `acBrand` (`AIRTOUCH5`, `AIRTOUCH4` or `IZONE`, whose usual port is 80) and `comfortBands` (`cool:ideal,low,high;heat:ideal,low,high`), with `airTouchPowerSensor`, the name of an extra sensor measuring the air conditioner. Also `advice` and `learning` (lines of text) and `test` (`running`, `instruction`, `results`) and `control` (`on` or `dry_run` while the control isn't off). Each unit also has `about`, the `modes` and `fans` the console says it has, `coolMin`/`coolMax`, `heatMin`/`heatMax` and, when a temperature can be set now, `setMin`/`setMax`; each zone has `detail`, `canSetTemp`, `canSetOpen` (false when the damper is only open or shut) and `canClose`. With a reading there are also `brand`, `schedules` (false when the console's make has none) and, for a make not yet tried on real equipment, `brandNote`. Also readable from the web interface. |
| `GET /api/v1/climate/history?range=TODAY\|WEEK\|MONTH` | The readings behind the Air con graphs: `range`, `times` (epoch ms, one per 15 minutes, hour or 4 hours), `outdoor` and `acOn` (one per time), `zones` (each `number`, `name`, `temps` and `targets` per time, `low`, `high` and `onMinutes`), `dates` (the last 7 days), `runs` (each `unit`, `name` and `hours` per date, null for a day it wasn't read) and `kWh`, an estimate for those days, or null. Points without a reading are null. With no zone sensors the unit's own temperature is given as a zone with a negative number. Also readable from the web interface. |
| `GET /api/v1/climate/schedules` | The air conditioner's schedules: `schedules` (each `id`, `name`, `unit`, `days` 1 Monday to 7 Sunday, the days it starts, `on` and `off` as `HH:mm` in the server's time zone, `mode`, `fan`, `setPoint`, `zones` (each `number`, `setPoint` or `open`), `enabled`, and `when` and `summary` in words) and `blocked`, why none will start yet. Also readable from the web interface. |
| `POST /api/v1/climate/schedules` | One schedule as above; an empty `id` adds it. 400 when it can't be kept, such as overlapping another for the same unit. Returns the list. No installer password; allowed for a web sign-in that may change settings. |
| `POST /api/v1/climate/schedules/remove` | `{"id": "..."}`. A schedule that is running still ends when it was going to. Returns the list. |
| `POST /api/v1/climate/command` | One change to one air conditioner (`unit`) or one zone (`zone`): `on`, `mode` (`AUTO`, `HEAT`, `DRY`, `FAN`, `COOL`), `fan`, `setPoint` and, for a zone, `open` (damper %). Only what is given changes. Sent once; the reply is as `GET /api/v1/climate`, with `notice` when the console doesn't show the change yet. 400 when the air conditioner doesn't offer it, or during the supervised test (except turning a unit off). No installer password; allowed for a web sign-in that may change settings. |
| `POST /api/v1/climate/zone-name` | `{"zone": 2, "name": "Aimée"}` gives a zone your own name (up to 30 characters), kept in the setting `zoneNames`; the console isn't told. A blank name goes back to the console's. The reply is as `GET /api/v1/climate`, where a renamed zone also has `consoleName`. 400 before the first reading or for an unknown zone. No installer password; allowed for a web sign-in that may change settings. |
| `POST /api/v1/climate/test` | `{"action": "start"}` begins the guided test run and `"cancel"` gives it up; the reply is the same as `GET /api/v1/climate`. The test only watches the air conditioner; it sends it nothing. Also allowed for a web sign-in that may change settings. |
| `GET /api/v1/climate-control` | Air conditioner control: `mode` (`off`, `dry_run`, `on`), `modeLabel`, `available`, `message`, `writesToday`, `dailyWrites`, `dryRunDays`, `checks` (each `done` and `text`: what is needed before switching on), `testing` (the supervised test is waiting for an answer) and `log`. |
| `POST /api/v1/climate-control` | `{"mode": "off" \| "dry_run" \| "on"}`. Anything but `off` needs the installer password. The only thing this control ever changes is a set temperature. |
| `POST /api/v1/climate-control/stop` | Switches it off and puts the set temperature back. No installer password needed. |
| `POST /api/v1/climate-control/test` | `{"step": "start"}` moves the set temperature one degree; `"yes"` or `"no"` records whether the air conditioner took it and puts it back (also done after 5 minutes without an answer). Needs the installer password. |
| `GET /api/v1/plan` | The battery runway and top-up advice, worked out every minute (and within seconds of a change to the settings or the car's charge) from the forecast, the battery's charge now (Settings → Energy and money → Battery and solar panels) and the grid purchase rates: `runwayLine` (when the battery needs the grid), `paidLine` (paid imports expected), `adviceLine` (how much to top up in a free window, or absent when nothing is needed), `needsGridAt` (epoch ms), `paidKWh`, `paidDollars`, `paidAfterKWh` (after the suggested top-ups), `storedNowKWh`, `evLine` and `evNeededKWh` (how to get the car to its minimum charge by departure, and the kWh it needs, when a car goal is set: `evMinChargePct`, `evCapacityKWh`, `evDepartureTime`, `evChargeKW` in the settings, and the car's charge is known; with a trip set, `evTripDate` (yyyy-mm-dd) and `evTripPct`, the target and the plan are for the trip, charged ahead of poor weather using the 7-day forecast), `topUps` (each `start` in epoch ms, `hours`, `kWh`) and `generatedAt`. Without a battery size, its charge or a forecast there is only `problem`. The battery counts as empty `planMarginPct` (15 by default) of its size above the reserve. The plan itself controls nothing; `controlNote` says whether the server is acting on it (which of grid charging, selling, car charging and spare solar are live). Also readable from the web interface.. `battery` is the simulated charge hour by hour with the top-ups, as `[epoch ms, percent]` points, `floorPct` the level the plan keeps it above, and `evSteps` when the car is charged (like `topUps`: `start`, `hours`, `kWh`). `scheduled` lists the charge and discharge windows already set on the inverter that Grid charging is set to (a GoodWe's TOU or Eco slots, a Huawei LUNA2000's time-of-use periods or a Sungrow SH's forced-charging periods, read about every five minutes, read-only) as `[start ms, end ms, "charge"|"discharge"]` for the last five days and the days ahead, and `scheduleLine` says them in words; the battery line and the runway count them. When the solar feed-in tariff (`feedInTariff`) has a window that pays enough to sell in, `sellLine` says in words how much could be sold from the battery without paying for power later (advice only), and `sales` lists those windows as `[start ms, end ms, kWh]`; it also uses the settings `batteryMaxDischargeKW` and `gridExportLimitKW` (kW, 0 when not set). |
| `GET /api/v1/history/compare/rank?postcode&controlled&retailer&date&period&first&last&zone&season&start&stop` | The best plans at a postcode: the 5 biggest solar feed-in offers and the 5 with the most free grid power among the published plans (with or without controlled load, `controlled=1`), or, with `retailer` given once or more (names as `/plans/retailers` lists them), those retailers' plans only, each of them getting its best offer in; each run as a best case over the stretch `date` and `period` pick (as for `/history/compare`), or from `first` to `last` (yyyy-mm-dd, up to 400 days; what the app sends), in the time zone `zone` (such as `Australia/Sydney`; the app sends the phone's, else the server's `TZ`), or, with `season` given once or more as `NAME:kWh` (`SUMMER`, `AUTUMN`, `WINTER`, `SPRING`, and the home use a day without the car), over estimates of those seasons, added together; the reply then has `seasons` (`name`, and `solar`, `home` and `car` kWh a day) and `amber`. It takes minutes, so send `start=1` once, then ask again without it every couple of seconds: while `running` is true, `step` says where it has got to; then `days`, `actual` and `current` (bills on your plan), `plans` (best first: `retailer`, `name`, `net`, `feedInText`, `usageText`, `supplyPerDay`, `twins` (other plans with the same prices), `checks`), `considered`, `seasonal` (left out of a season estimate: rates that change through the year), `unpriceable` (left out: feed-in paid only at VPP events or estimated from wholesale prices, demand charges, or no published daily charge) and `unchecked` retailers; or `error` (with `superseded` when it was only stopped or replaced), or `needsBattery`. Every reply has `api` (the app only hands a ranking to a server that sends it), and each of `plans` also has `planId`, `brandName`, `purchase`, `feedIn` (tariffs in the settings' text form) and `bill`. One ranking runs at a time: starting another, or `stop=1`, ends it, and asking after it then gives an `error`. Also used by the app in server mode and read by the web dashboard. |
| `GET /api/v1/history/compare/season?zone` | What the season estimates start from: `usualKWh` (recent home use a day, without the car), `days` (whole recorded days it is from, of the last 90), `guess` (each season's suggested home use as a percentage of `usualKWh`, from last year's temperatures at the home) and `stored` (what the app has typed, from the `seasonUse` setting); or `error` (no location, no panels, no recorded day, or the weather couldn't be fetched). It fetches a year of weather from Open-Meteo's archive the first time each day. Also read by the web dashboard. |
| `GET /api/v1/history/compare?date&period&best` | Compare plans: one stretch (the one containing `date`, default today; `period` is `BILLING` (default, the configured bill), `DAY`, `THREE_DAYS`, `WEEK` (Monday to Sunday), `MONTH`, `QUARTER` or `YEAR`, the last three on the calendar) priced on your current plan (`current`), another plan (`alternative`, from the settings `comparePurchase`, `compareFeedIn` and `compareSupply`) and with no solar or battery (`withoutSolar` on your plan, `withoutSolarAlternative` on the other), each with `importCost`, `importKWh`, `supplyCharge`, `exportEarnings`, `exportKWh` and `net`. Also `saving` (other plan's net minus yours: positive means it would have cost less), `solarSaving` (positive: solar and battery saved money), `first`, `last`, `through` (today for a bill still running), `periodDays`, `pricedDays`, `coveredDays` (days with at least 20 hours of readings), `partial`, `previousDay` and `nextDay` (a day in the bills either side, to step through them), `currentSet` / `otherSet` (rates entered; without your own there are no figures, and without the other plan's, `alternative` repeats yours) and `otherName` (the retailer the other plan was picked from in the plan browser, such as `COVAU`, kept in the setting `comparePlanName`; blank for a plan entered by hand, and the web card then names the column "COVAU plan" instead of "Other plan") and `otherTitle` (that plan's own name, from the setting `comparePlanTitle`). Bills follow the main billing settings, or `compareBillingCycle` and `compareBillingStartDate` when `compareOwnBilling` is on. The other plan is priced from its own rates only, even with Amber set up. With `amberSimEnabled` and an `amberSimRegion` (`NSW1`, `QLD1`, `VIC1`, `SA1` or `TAS1`) the bill is also priced as if on Amber, estimated from AEMO's public wholesale prices (downloaded from `www.aemo.com.au`, cached for 30 minutes) plus the settings `amberSimExtras` (network and other charges per kWh, with GST, as a tariff), `amberSimSupply` (daily) and `amberSimMembership` (Amber's membership fee, per day; an older monthly `amberSimFee` is converted): `amber` (a bill like `current`), `amberSaving` (positive: cheaper than your plan), `amberPricedDays` (days with wholesale prices; the rest are priced at your plan's rates), `amberSet` and `amberNote` (why Amber isn't shown, such as AEMO being unreachable). `billingCycle` and `compareBillingCycle` also accept `WEEKLY`. With `amberSimBattery` on (and the battery size and `batteryMaxChargeKW` set) `amber` becomes a plain self-use battery re-run from your home's battery-free grid power (so your real grid charging and selling don't count), and the week is also replayed with the battery following the simulated Amber prices: `amberSmart` (a bill like `amber`), `smartBatterySaving` (positive: cheaper than `amber`) and `smartBattery` (`gridChargedKWh`, `gridChargeAvgCents`, `dischargedKWh`, `soldKWh`, `negativeExportKWh`, `cycles`). Every bill also carries `storedValue`, the value of energy left in the battery at the end less at the start, already included in `net`; it is zero except on the two Amber battery bills (and in `best`). With `best=1` the answer also has `best`, the best case for the same days: `needsBattery` (true, with nothing else, until `batteryUsableKWh` and `batteryMaxChargeKW` are set), `days`, `leftOut` (days without 20 hours of readings and a charge level), `actual`, `current` and `other` (bills as above plus `wear`: what happened, and the days run the best way on each plan) and, for a single day, `day` (`usableAtStartKWh`, `spareSolarKWh`, `best` and `actual` lists of `from`, `to`, `label`, `kWh`, and `at`, `bestSocPct`, `actualSocPct` for the charge chart, `at` being the fraction of the day). It also uses the settings `batteryReservePct`, `batteryMaxDischargeKW`, `gridExportLimitKW`, `inverterAcLimitKW`, `gridImportLimitKW` (kW, 0 for none) and `batteryWearCents` (per kWh out of the battery). A year can take several seconds. `inputs` is a short value that changes when the battery, solar system or rates do, so the web dashboard knows to work ranked plans out again. Also read by the web dashboard. |
| `GET /api/v1/history/goal` | This bill so far, for the "never pay for grid power" goal: `ratesSet` (purchase rates are set), the billing period `first` and `last` (from the `billingCycle` setting, `MONTHLY`, `QUARTERLY` or `FOUR_WEEKLY`, and `billingStartDate`, the first day of any one bill as `yyyy-mm-dd`; with no date, the `billingStartDay` setting, a day of the month, is used), `today`, `daysSoFar`, `periodDays`, `importCost` and `importKWh` (grid power bought and what it cost; free-window power costs nothing), `supplyCharge`, `exportEarnings`, `net` (exports earned minus grid power minus supply charges: positive means you are ahead, and the dashboard shows it in green, negative in red), `countedDays` (days with at least 20 hours of readings, plus today), `freeDays` (of those, days grid power cost nothing), `streak` (free days in a row up to today, carrying on from the last bill) `paidToday` (more than 1 kWh of grid power paid for so far today, so not counting power bought in a free window) and `paidTodayKWh` (how much, in kWh). |
| `GET /api/v1/history/csv?resolution&from=YYYY-MM-DD&to=YYYY-MM-DD` | History as a CSV file (`Content-Disposition: attachment`), days inclusive in the server's time zone. `resolution`: `minute` (stored readings in watts, up to 62 days), `5m` or `hour` (energy in kWh per slot, up to 62 and 400 days), `day` (daily totals with money) or `month` (those added up per month; a month at either end counts only the days in the range, given in `days`). Defaults: hourly, the last 7 days. Times are local, like `2026-12-12 08:05`, with the UTC offset in its own column. |
| `POST /api/v1/history/rebuild?from&to` | Rebuilds roll-ups for those days now (dates; defaults to all history). Needed after changing tariffs if you want past days repriced. |

## Schedules

| Request | Answer |
|---|---|
| `GET /api/v1/schedules` | `items`: what is planned, running or skipped (`id`, `kind` `charge`/`sell`/`car`, `title`, `detail`, `start`, `end` in epoch ms, `state` `planned`/`in_progress`/`skipped`, `mode` of that control: `off`, `dry_run` or `on`). `problem` when there is no plan. `inverter`: `brandName`, `access` (`edit`, `view` or `none`: `none` means SolarWatch can't read it, not that nothing is set), `note`, `slots` (`slot`, `text`, `state` `on`/`off`/`empty`/`disabled`/`solarwatch`, `registers`), `lines` (view only), `readAt`, `error`. `zappi`: `configured`, `timers` (words), `error`. |
| `POST /api/v1/schedules/skip` | `{"id", "delete"?}`. Doesn't do that one occurrence, stopping it if it is running. `delete` also takes it off the list, so it can't be restored. Answers like `GET`. |
| `POST /api/v1/schedules/restore` | `{"id"}`. Lets a skipped item happen after all. Answers like `GET`. |
| `POST /api/v1/schedules/slot` | Installer unlock. `{"action": "disable"\|"enable"\|"delete", "slot": 1, "registers": [...]}` changes one of a GoodWe's time slots (1 to 8), only if it still holds `registers`. `disable` keeps a copy that `enable` puts back. Answers like `GET`. |

## Installer section

The calls that can replace or wipe a whole system need the installer password
(`SW_INSTALLER_PASSWORD`) as well as the API key or a web sign-in. Unlock
once, then send the token in the header `X-SolarWatch-Installer`. A token
lasts 30 minutes and survives restarts; changing the installer password or
`SW_SECRET_KEY` ends it. Without the header, or with an expired token, these
answer `403` with a message; without `SW_INSTALLER_PASSWORD` set, they answer
`403` saying how to set it.

Needing an unlock: everything under `/api/v1/migration`, `PUT /api/v1/settings`,
`POST /api/v1/settings/import-backup`, `DELETE /api/v1/backups/{name}`,
`GET /api/v1/export?secrets=true`, `POST /api/v1/import?settings=true` and
`POST /api/v1/installer/reset` and `/api/v1/installer/polling`. Grid charging's `POST /api/v1/control` needs an unlock too, except to switch it off.

| Method and path | What it does |
| --- | --- |
| `GET /api/v1/installer` | `{"available", "unlocked", "message"?}`: whether `SW_INSTALLER_PASSWORD` is set, and whether the call's `X-SolarWatch-Installer` token is current. |
| `POST /api/v1/installer/unlock` | `{"password"}`. Answers `{"token", "expiresInSeconds"}`. A wrong password answers `403`; 10 wrong tries in 10 minutes from one address get `429`, kept apart from wrong API keys and web passwords. |
| `GET /api/v1/control` | Grid charging: `mode` (`off`, `dry_run` or `on`), `modeLabel`, `available` (a GoodWe hybrid read over the home network), `message`, `active` (the charging window on the inverter now, or null), `writesToday`, `dailyWrites`, `targetCapPct`, `maxPowerPct`, `inverterKW`, `dryRunDays` `log` (newest first: `at` in epoch ms, `kind`, `text`), `slots` (the inverter's time slots (up to eight) as last read: `number`, `text`, `state` of `empty`, `in use` or `SolarWatch`) and `slotsAt` (epoch ms; for a Sungrow the `slots` are lines of its EMS mode, forced command and charge limits), `brand` (`goodwe`, `sungrow`, `huawei`, `tesla`, or the experimental `alphaess`, `solarman` (Deye / Sunsynk), `foxess`, `fronius`, `sigenergy`, `sma` and `solaredge`; for all but `goodwe` the `slots` are lines of the battery's controls) and `sungrowUnit` (`W` or `%`), `slotPolicy` (`ask`, `always` or `never`: what happens when a discharge slot of your own works against the plan), `slotAsk` (a change waiting for approval: `slot`, `text`, `registers`, `change`, `why`, `level` (the stop level, 100 for switching off), `start`, or null) and `changedSlots` (slots of yours changed just now, in words). Open to any signed-in client. |
| `POST /api/v1/control/slots` | Needs an unlock. `{"slots": "ask"}`, `"always"` or `"never"`. |
| `POST /api/v1/control/approve` | Needs an unlock. `{"slot": 2, "registers": [...], "level": 60, "start": 1766732400000}` as shown in `slotAsk` (refused if what is being asked has changed since): approves that change for that one run, after which the slot is put back. |
| `POST /api/v1/control` | Needs an unlock, except `{"mode":"off"}` alone. `{"mode"?, "targetCapPct"?, "maxPowerPct"?, "inverterKW"?, "dailyWrites"?, "brand"?, "sungrowUnit"?, "skipDryRun"?}` changes the mode, limits and inverter and answers like the `GET`. Changing `brand` switches control off and needs its own dry run. `on` is refused until the dry run has run 7 days, unless `skipDryRun` is true. 400 with `error` for a refusal. |
| `POST /api/v1/control/stop` | Switches grid charging off and takes any window off the inverter. No unlock needed, so stopping is always easy. Answers like the `GET`. |
| `POST /api/v1/control/stop-all` | Switches off grid charging, selling, the car's solar pause and car charging control at once, putting back whatever each had changed. No unlock needed. Answers `stopped` and `failed`, lists of names; one that fails doesn't hold up the rest. |
| `GET /api/v1/control/auto` | What the Automatic control section offers: `inverters` and `chargers` (each `id`, `name`, `configured`), listing what is set up plus whatever is in use, and `inverter` and `charger`, the ones in use. |
| `GET /api/v1/control/log` | One log of grid charging, selling, the car's solar pause and car charging, newest first, up to 100 lines: `at` (epoch ms), `source` (`grid`, `sell`, `car`, `solar` or `schedule`), `kind`, `text`, `changed`. `?changed=true` keeps only lines where a device was changed, or in a dry run would have been. |
| `POST /api/v1/control/priority` | Needs an unlock. `{"priority": "as_now" \| "house_first" \| "car_first"}`: who gets the spare solar first, and, unless `as_now`, fills both in free power windows. Answers like `GET /api/v1/control/auto`, which includes `priority`. |
| `POST /api/v1/control/bill-target` | Needs an unlock. `{"aim"?: "max" \| "zero" \| "credit" \| "pay", "dollars"?: 0 to 10000, "mode"?: "dry_run" \| "on", "freeToSell"?: "off" \| "dry_run" \| "on", "paidCharge"?: "off" \| "dry_run" \| "on"}`. `paidCharge` (`off`, `dry_run` or `on`) is paid off-peak charging (`billPaid`, `billPaidMessage`); `on` needs the target live, rates that aren't Amber and 7 days of its own dry run, and it only buys while grid charging is on. `freeToSell` buys free power to sell for the target (`billFreeSell` in the reply); `on` needs the target live and 7 days of its own dry run. A target only holds selling back, and starts as a 7-day dry run; `on` needn't wait for it, and is refused until there are 7 full days of readings to forecast the bill from. Answers like `GET /api/v1/control/auto`, which includes `billAim`, `billDollars`, `billMode` (`off`, `dry_run`, `on`) and `billMessage`. |
| `POST /api/v1/control/dry-run-all` | Needs an unlock. Puts whatever is live back into its dry run. Answers `{stopped, failed}` by name. |
| `POST /api/v1/history/cars` | A JSON array of the same objects, added or replaced. The app sends the ones it took itself when server mode is switched on. |
| `GET /api/v1/car` | The Car page: `shown`, `miles`, `petrolSet`, `cars`, energy charged `todayKWh`, `weekKWh`, `monthKWh` and `last30KWh`, `days` (30, each split into `solarKWh`, `batteryKWh`, `gridKWh`, `unknownKWh` and `gridCost`), `week` and `month`, `costKnown`, `centsPerKWh`, `addedKm`, `sessions` (recent charges), `today` (solar and car power), `levels` (charge level, 7 days), `odometer` (newest first; `fromCar` readings came from the car, `sent` ones have been sent to the fleet company), `fleet` (for each car with a reading sent: `car`, the newest one sent as `date` and `km`, and `waiting`, the number of newer readings), `driving` and `now` (the charger and cars as last read). |
| `POST /api/v1/car/odometer` | `{"date": "yyyy-mm-dd", "km": 25000, "car"?: "Tesla", "note"?: "...", "sent"?: true, "fromCar"?: false}`. Adds an odometer reading, replacing one for the same day and car. `sent` marks it as sent to the fleet company (left out means not sent); `fromCar` keeps it shown as read from the car. Answers like `GET /api/v1/car`; 400 for a missing date or a bad figure. |
| `POST /api/v1/car/odometer/remove` | `{"date", "car"?}`. Removes a saved reading. Answers like `GET /api/v1/car`. |
| `GET /api/v1/car/record.csv` | Every odometer reading and every charge as a CSV file: date, type, car, odometer and distance since the last (km or mi, as set), a charge's start and end, kWh, its solar, battery and grid parts, grid cost, note and whether the reading has been sent to the fleet company. |
| `GET /api/v1/zappi` | Charging a Zappi by hand: `configured`, `mode` (as the Zappi reports it), `plug`, `manual` (`fast`, `eco`, `eco_plus`, `stopped`, or null when automatic control has it), `until` (epoch ms), `targetPct`, `carPct` (null when the car's level isn't known) and `log`. Open to any signed-in client. |
| `POST /api/v1/zappi` | `{"mode": "fast" \| "eco" \| "eco_plus" \| "stopped" \| "auto", "until"?: "HH:mm", "targetPct"?: 1-100}`. Sets the Zappi, which automatic control then leaves alone until the end time (the next time it comes round), the car reaching `targetPct`, unplugging or `auto`; it is then set to Stopped. No unlock needed. Answers like the `GET`; 400 with `error` for a refusal. |
| `GET /api/v1/ev-control` | Car charging control: `mode` (`off`, `dry_run` or `on`), `modeLabel`, `available` (the charger is set up and reachable), `message`, `active` (what SolarWatch has set on the charger now, or null), `writesToday`, `dailyWrites` (40), `dryRunDays`, `charger` (`zappi`, `ocpp`, `easee`, `wallbox`, `evnex`, `ohme`, `wattpilot`, `goodwe_ev`, `sigen_ac`, `sigen_dc` or `tesla`), `state` (the charger as last read) and `log` (newest first: `at` in epoch ms, `kind`, `text`). Open to any signed-in client. `followSolar` and `canFollow` say whether following spare solar is on and possible (every charger but `zappi`). |
| `POST /api/v1/ev-control` | Needs an unlock, except `{"mode":"off"}` alone. `{"mode"?, "charger"?, "skipDryRun"?, "followSolar"?}`; answers like the `GET`. Changing `charger` switches control off and needs its own dry run. `on` is refused until the dry run has run 7 days, unless `skipDryRun` is true. 400 with `error` for a refusal. `followSolar` (true or false) switches following spare solar (every charger but `zappi`). |
| `POST /api/v1/ev-control/stop` | Switches car charging control off and puts the charger back as it was (a Zappi is left Stopped). No unlock needed. Answers like the `GET`. |
| `GET /api/v1/installer/polling` | Needs an unlock. `{"sources": [...]}` for every source that is set up: `id` (a source name such as `ZAPPI`), `label`, `defaultSeconds`, `seconds` (the pace now), `custom` (true when it was changed), `minSeconds`, `maxSeconds` (3600) and `note`. The fastest allowed is half the default for sources read every 30 seconds or slower, otherwise 5 seconds. |
| `POST /api/v1/installer/polling` | Needs an unlock. `{"id", "seconds"?}` sets how often one source is read; leave `seconds` out to put it back to its default. Answers the same list as the `GET`, and applies at once. The paces are kept apart from the settings (so the app saving its settings never changes them) and are in server backups. SolarEdge's website pace is the slow one: "Faster live power while watching" still reads every 15 s while someone is viewing, and after SolarEdge asks to slow down it is read no faster than once a minute. A server reset puts every pace back to its default. |
| `POST /api/v1/installer/reset` | `{"confirm": "RESET", "history"?: true}`. Puts every setting back to its default and forgets what was learned from the sources (sign-in pauses, SEMS session, battery size, SolarEdge ratio); with `history`, also erases every reading and roll-up. MQTT, Portainer, file share, scheduled backups, logging and the settings backup files are kept. Answers `{"ok", "message"}`, then restarts the server in-process. |

## Find devices

Searches the home network the server is on. Only private IPv4 networks from
/22 to /30, one search at a time. It only reads from devices and never sends a
password or token. Inverters and chargers already set up are not asked again
over Modbus, unless they have stopped answering.

When a device that has a saved serial number stops answering, the server also
searches by itself (the `/24` around its old address).

| Method and path | What it does |
| --- | --- |
| `GET /api/v1/discovery` | `running`, `finished`, `done` and `total` (progress), `step`, `network` (the one searched), `suggestedNetwork` (from a device already set up, or blank), `error` and `results`: each with `kind`, `label`, `confidence` (`Sure`, `Likely` or `Possible`), `host`, `detail`, `alreadySetUp`, `replaces` (what setting it up takes the place of, in words, or blank), `secretField` / `secretLabel` (the password or token to ask for, or blank) and `secretSaved` (one is saved, so it need only be typed to change it). Also `moves`: devices found at a new address, each with `id`, `label`, `from`, `to`, `state` (`ASK`: waiting for approval; `BLOCKED`: the server is controlling it, see `reason`; `UPDATED`: already changed) and `reason`. |
| `POST /api/v1/discovery/scan` | `{"network": "192.168.1.0/24"}` (a single address means its /24). Starts a search and answers like `GET`. `400` if the network can't be searched or a search is running. Serial numbers of devices it reads that are already set up are saved in the `deviceIds` setting (inverters polled over Modbus are left alone). |
| `POST /api/v1/discovery/stop` | Stops the search. |
| `POST /api/v1/discovery/setup` | `{"kind", "host", "secrets"?: {"enphaseToken": "..."}, "anyway"?: false}`. Only a device in the latest results. Takes one reading, then saves the settings; answers `{"problem": ""}`, or the reason the reading failed (nothing saved). `anyway` saves without the reading. |
| `POST /api/v1/discovery/move` | `{"id", "apply": true}` uses the new address after checking the serial number there again; `"apply": false` puts the notice away. Answers `{"problem": ""}`, or why the address wasn't changed. `400` for an `id` that isn't waiting. |

## Settings

The settings use the same field names as the app's settings backup.
Passwords, keys and tokens come back as `********` unless you ask with
`?reveal=true`; sending `********` back leaves the stored value unchanged.

| Method and path | What it does |
| --- | --- |
| `GET /api/v1/settings[?reveal=true]` | All settings. |
| `PATCH /api/v1/settings` | Changes only the fields sent, e.g. `{"zappiEnabled": false}`. |
| `PUT /api/v1/settings` | Replaces all settings; fields not sent go back to their defaults (masked secrets are kept). Needs an installer unlock. |
| `POST /api/v1/settings/import-backup` | `{"file": "<contents of the app's backup file>", "passphrase": "..."}`. Needs an installer unlock. |
| `GET /api/v1/export-limit` | The grid export limit each inverter holds: `inverters` (`id`, `label`, `text`, `note`, `writable`, `reason`, `seen`, `original`), `maxWatts` (the Grid export limit, the most that can be set), `message`, `readAt`, `floor` (the least the primary inverter may be set to, in words) and `discharge` (`policy`: `ASK`, `ALWAYS` or `NEVER`; `warning`; `askKey`; `raised`). Cached for a minute; `?refresh=true` reads again (at most every 5 seconds). |
| `POST /api/v1/export-limit` | Installer unlock. `{"id": "goodwe", "watts": 3000, "seen": "..."}` sets the limit and switches it on (GoodWe hybrid, Huawei, Sigenergy). Refused above `maxWatts`, below 5% of the other inverters' rating on the primary inverter, while the limit is raised for a discharge, if the inverter no longer matches `seen`, while a charge or sale is running, or after 10 changes in a day. |
| `POST /api/v1/export-limit/discharge` | Installer unlock. `{"policy": "ask" \| "always" \| "never"}`: whether the limit is raised for a discharge it would hold back. |
| `POST /api/v1/export-limit/discharge/approve` | Installer unlock. `{"key": "..."}` (from `discharge.askKey`) allows the raise being asked about, once. |
| `POST /api/v1/export-limit/discharge/stop` | Puts a raised limit back now and goes back to asking. No unlock needed. |
| `POST /api/v1/export-limit/test` | Installer unlock. Starts the supervised test that settles whether a GoodWe hybrid counts its limit in watts (only offered, as `testable`, while the limit is off and the unit unknown). Progress is in `GET`'s `test` (`running`, `message`). |
| `POST /api/v1/export-limit/test/stop` | Stops the test and switches the limit off. No unlock needed. |
| `POST /api/v1/export-limit/test/dismiss` | Installer unlock. When `test.stuck` (a test limit couldn't be confirmed off) and you have checked the inverter: stop trying to put it back. Writes nothing. |
| `POST /api/v1/export-limit/restore` | Installer unlock. `{"id": "goodwe", "seen": "..."}` puts back what the inverter held before SolarWatch first changed it. Refused if the inverter no longer matches `seen`, or is in a mode the network controls. |
| `GET /api/v1/charge-pause` | Spare solar for the car (pausing home battery charging for a Zappi in Eco+, and switching the Zappi between Stopped and Eco+, on the inverter chosen under Grid charging): `mode` (`off`, `dry_run`, `on`), `available`, `message`, `paused`, `testRunning`, `test` (`passed`, `at`, `text`), `floorPct` and `log`. |
| `POST /api/v1/charge-pause` | Installer unlock, except `{"mode":"off"}` alone. `{"mode"?: "off"/"dry_run"/"on", "floorPct"?: 10 to 90}`; `on` needs a passed test. |
| `POST /api/v1/charge-pause/stop` | Switches it off and lets the battery charge again. No unlock needed. |
| `POST /api/v1/charge-pause/test` | Installer unlock. Starts the supervised test: charging is paused for up to five minutes, then allowed again. |
| `GET /api/v1/sell-control` | Selling from the battery (GoodWe; Sungrow, Huawei, SolarEdge, Fronius, Sigenergy, SMA, FoxESS, Alpha ESS and Deye / Sunsynk experimental): `brand` (`goodwe`, `sungrow`, `huawei`, `solaredge`, `fronius`, `sigenergy`, `sma`, `foxess`, `alphaess` or `solarman`), `brandName`, `warning` (what has to be accepted before switching on, or null), `mode` (`off`, `dry_run`, `on`), `message`, `active`, `testRunning`, `test` (`passed`, `at`, `text`), `blocker` (a time slot of your own in the way: `slot`, `text`, `registers`), `removed` (slots switched off for good, which can be put back), `slots` (what happens when a slot of yours is in the way: `ask`, `always` or `never`), `paused` (slots switched off for a sale just now, in words) and `log`. |
| `POST /api/v1/sell-control` | `{"mode": "dry_run"}` or `"on"` (Installer unlock; `on` needs a passed test, and `"acknowledge": true` when `warning` is set: every inverter but a GoodWe) or `"off"`. `{"slots": "ask"}`, `"always"` or `"never"` (Installer unlock) chooses what happens when a slot of yours is in the way of a sale; it can be sent without `mode`. |
| `POST /api/v1/sell-control/stop` | Switches selling off, takes its slot off the inverter and puts back any slot switched off for a sale. No unlock needed. |
| `POST /api/v1/sell-control/test` | Installer unlock. Starts the five-minute supervised discharge test. |
| `POST /api/v1/sell-control/approve` | Installer unlock. `{"slot": 1, "registers": [...]}` as shown in `blocker`: approves switching that slot of your own off for the coming sale, only if it hasn't changed. It is switched off when the sale starts and put back afterwards. |
| `POST /api/v1/sell-control/put-back` | Installer unlock. `{"slot": 1}`: puts such a slot back. |
| `POST /api/v1/settings/check` | Body: settings changes not saved yet (`{}` for none). Answers what a settings form needs for the settings with those changes, without saving: `options` (the choices for each list, with labels), `status` (which systems are set up and signed in), `roles` (`primaryCandidates`, `primary`, `secondaries` with their `coupling`), `redirects` (the SolarEdge and Tesla redirect URLs), `savedPlans` (the My saved plans list: `unsaved` when the rates in use aren't in it, and `plans`, in the order of the `savedPlans` setting, each with `inUse` and its `usage`, `feedIn` and `supply` in words) and `grid` (the Grid connection card: `phases` as chosen or as the devices report, `needsConfirm` for an unconfirmed single-phase, `network`, whether it was `guessed` from the location, `suggestedKW` export limit or null, `phasesNote`, `exportNote` and the `networks` to choose from). |
| `GET /api/v1/goodwe/stations` | Lists the SEMS+ stations for the saved GoodWe login. |
| `GET /api/v1/goodwe/eco-mode` | Reads the GoodWe hybrid's work mode over the home network. `eco` (true, false, or null when it can't be asked) and `text`, the answer in words. False while SolarWatch has only switched it to Eco mode for a slot of its own. Only reads. A dongle that doesn't answer gives 502. |
| `POST /api/v1/diagnostics/report` | `{"text", "topic"}`: sends a report the person agreed to (the plan browser offers one when a lookup fails) to the developer, with addresses and the like hidden. Needs "Share debug data with the developer" on (otherwise 400); `text` is at most 20,000 characters and `topic` lowercase letters and dashes. A failed plan lookup answers 502 `{"error", "report"}`, where `report` is the text to send. |
| `GET /api/v1/plans/brands` | The energy retailers that publish plans through the government's public energy plan data (the Consumer Data Right register), as `[{"name"}]`, A to Z. Cached for an hour. |
| `GET /api/v1/plans/retailers?postcode=` | The retailers with home electricity plans sold at a four digit postcode: `{"retailers": [names], "unchecked": [names]}`, where `unchecked` are those whose plan service didn't answer. Every retailer is asked, so the first call for a postcode can take a minute; a complete answer is cached for 6 hours. Two register names served by the same plans are listed once. |
| `GET /api/v1/plans/search?brand=&postcode=&controlledLoad=&rates=` | A retailer's current home electricity plans that suit the home, as `{"plans": [{"planId", "name", "distributors", "planIds", "summary", "feedIn", "freeMinutes", "freeKWh", "supplyPerDay", "retailer", "buyAverage", "freeAndFeedIn"}], "unreadable", "wanted"}`, one entry for each name and network: retailers publish a plan several times, and `planIds` holds the versions that match (`planId` is the first). `brand` is a name from `/plans/brands` (any other is a 400); `postcode` (up to four digits, optional) keeps only plans sold there; `controlledLoad` is `true` for plans with controlled load, otherwise only plans without it are returned; `rates` is `any` (default), `single` or `tou`. Each plan is read to apply these, and kept for the day. `unreadable` counts plans left out because their rates couldn't be read, and `wanted` says the choices in words. Each plan's `summary` says what it offers, and the figures to sort by are the best across its matching versions: `feedIn` (dollars per kWh), `freeMinutes` (minutes a day that grid power is free), `freeKWh` (the daily limit on that, or null) and `supplyPerDay` (dollars, null when none is published). `buyAverage` is the purchase rate averaged over 24 hours (dollars per kWh, null when none), and `freeAndFeedIn` is true when one version has both free grid power and a feed-in rate. A retailer that can't be reached answers 502. |
| `GET /api/v1/plans/search-all?postcode=&controlledLoad=&rates=` | The same search across every retailer selling at a four digit postcode. Reading every plan takes a few minutes the first time, so it runs on the server and answers `{"done", "total", "retailers", "search"}`: plans read so far, plans to read (0 while the retailers are still being found), how many retailers, and `search`, null until finished and then as `/plans/search` answers, with each plan's `retailer` set. Ask again every couple of seconds with the same query. A finished search is kept for 10 minutes. |
| `GET /api/v1/plans/detail?brand=&planId=` | One plan's rates read for Compare plans. Repeat `planId` (up to 40, an entry's `planIds`) to read all its versions: the answer is the first version, with `versions` listing each one that differs (the first included) and its `versionLabel`; `versions` is empty when they are all the same. Fields: `purchase` and `feedIn` in the same text form as the settings `comparePurchase` and `compareFeedIn` (`purchase` is null when no usage rates could be read), `supplyPerDay` in dollars (usage, supply and controlled load prices have GST added, as they are published without it; feed-in is as published), `purchaseSummary` and `feedInSummary` in words, `checks` (what may make the figures differ from the real plan: seasons, weekday-only rates, steps over a month, demand charges) `controlledLoads` (each controlled load circuit's rates in words) and `notes` (things left out, such as controlled load and discounts). The Settings page's plan browser uses these, filling either the Compare plans settings or your own `purchaseTariff`, `feedInTariff` and `dailySupplyCharge`, and then saves them like any other change. Picking your own also records it, and the rates before it, in the `savedPlans` setting: a JSON array in a string, each entry `{"name", "purchase", "feedIn", "supply", "saved", "own"}` (tariffs in the same text form as `purchaseTariff`). |
| `POST /api/v1/solaredge/sign-in` | Returns `{"url": ...}` to open in a browser to sign in to SolarEdge. |
| `POST /api/v1/solaredge/sign-in/complete` | `{"redirect": "<the address the browser ended up on>"}` finishes the sign-in. |
| `POST /api/v1/tesla/register` | Registers the saved Tesla developer app's domain with Tesla (once). Answers `{"message": ...}` with what happened. |
| `POST /api/v1/tesla/sign-in` | Returns `{"url": ...}` to open in a browser to sign in to Tesla. |
| `POST /api/v1/tesla/sign-in/complete` | `{"redirect": "<the address the browser ended up on>"}` finishes the sign-in and saves the refresh token. |
| `POST /api/v1/actron/sign-in` | Starts an ActronAir sign-in: returns `{"url", "code", "interval", "expiresIn"}`. Open the page, sign in there and approve. |
| `POST /api/v1/actron/sign-in/complete` | Asks whether it has been approved: `{"done": false, "interval": 5}` until it has, then the sign-in is saved and `{"done": true}`. Ask no more often than `interval` seconds. |
| `POST /api/v1/volvo/sign-in` | Returns `{"url": ...}` to open in a browser to sign in to Volvo (needs the saved Volvo client ID and secret). |
| `POST /api/v1/volvo/sign-in/complete` | `{"redirect": "<the address the browser ended up on>"}` finishes the Volvo sign-in and saves the refresh token. |

Changing connection settings restarts the pollers. Changing a login lifts
that account's sign-in pause.

## Settings backups from the app

The app can keep its passphrase-protected settings backups on the server.
They're stored as plain files in `<data>/backups` (the `backups` folder in the
server's data folder), so they can be copied like any other file. The server only stores them; it can't open them without the passphrase.

| Method and path | What it does |
| --- | --- |
| `GET /api/v1/backups` | Lists them, newest first: `[{"name", "size", "modified"}]` (`modified` in epoch milliseconds). |
| `PUT /api/v1/backups/{name}` | Saves the request body (the backup file's contents) as `{name}`, adding `.json` if it's missing. Replaces a file of the same name. At most 2 MB; it must be a SolarWatch backup file. |
| `GET /api/v1/backups/{name}` | Returns the file's contents. |
| `DELETE /api/v1/backups/{name}` | Deletes it. Needs an installer unlock. |

Names may use letters, numbers, dots, dashes and underscores, start with a
letter or number, and end in `.json` (at most 100 characters).

## Full server backups (moving to another machine)

A full server backup is one passphrase-encrypted file (`.swbackup`) with a
snapshot of the whole database and the settings backups folder. Every call
here needs an installer unlock (see "Installer section"). Stored
secrets travel decrypted inside the encrypted file and are encrypted again
with the restoring server's `SW_SECRET_KEY`. The Portainer connection and
update record are left out.

File layout: the line `SWMIGRATE1`, a JSON header line (`format`, `version`,
`kdf`, `iterations`, `salt`, `nonce`, and `info`: `createdAt`, `server`,
`platform` (`docker` or `homeassistant`), `zone`, `earliestSample`,
`latestSample`, `samples`, `scope`: `full` or `settings`), then chunks of at most 1 MB, each a 4-byte length
(top bit set on the last chunk) and AES-256-GCM ciphertext. Inside is a ZIP
with `manifest.json` (with `scope`), `solarwatch.db` and `backups/*.json`. In a
settings-only backup the history tables in `solarwatch.db` are empty, and a
restore swaps in only its stored settings, keeping the restoring server's
history and its own Portainer connection.

| Method and path | What it does |
| --- | --- |
| `GET /api/v1/migration` | `{"platform", "smb": {...}, "suggestedName"}`. |
| `POST /api/v1/migration/backup` | Body `{"passphrase"}` (at least 8 characters). Streams the backup as `application/octet-stream` with a file name. |
| `POST /api/v1/migration/restore` | Body: the backup file. Header `X-Backup-Passphrase`: the passphrase, base64-encoded UTF-8. Checks and stages it, answers `{"ok", "message", "info"}`, then restarts the server in-process to swap in the restored database. `400` with `Wrong passphrase` or what's wrong with the file. |
| `GET /api/v1/migration/smb` | The file share settings: `{"path", "username", "password" (masked), "domain"}`. |
| `PUT /api/v1/migration/smb` | Saves them. `path` looks like `\\nas\share\folder`; a masked or missing password keeps the saved one; a blank user signs in as guest. |
| `POST /api/v1/migration/smb/test` | Tests the settings sent (without saving) by writing and removing a small file in the folder. |
| `GET /api/v1/migration/smb/files` | Backups on the share, newest first: `[{"name", "size", "modified", "info"}]`. |
| `POST /api/v1/migration/smb/backup` | Body `{"passphrase", "name"?}`. Writes a backup to the share (as a `.part` file, renamed when complete). |
| `POST /api/v1/migration/smb/restore` | Body `{"name", "passphrase"}`. Restores a backup from the share, as `/migration/restore`. |
| `DELETE /api/v1/migration/smb/files/{name}` | Deletes a backup on the share. |

Only one backup or restore runs at a time; another gets `409`.

### Scheduled backups

Also in the Installer section. Off by default. A scheduled backup is an
ordinary `.swbackup`, named like
`solarwatch-server-docker-auto-full-2026-12-13-0300.swbackup` (`auto-`, then
`full` or `settings`). After each one, the oldest scheduled backups beyond
`keep` are deleted at that destination; files without `-auto-` in the name
are never touched. A time missed while the server was off runs once when it
starts again. The schedule's passphrase and the Google sign-in are stored
encrypted with `SW_SECRET_KEY`.

| Method and path | What it does |
| --- | --- |
| `GET /api/v1/migration/schedule` | `{"settings": {"enabled", "scope", "frequency", "time", "weekday", "dayOfMonth", "keep", "destination", "passphrase" (masked)}, "nextRun"?, "running", "lastRunAt"?, "lastOk"?, "lastMessage"?, "lastName"?, "lastSize"?, "zone", "folder", "googleDrive": {...}, "fileShare"}`. `scope` is `full` or `settings`; `frequency` is `daily`, `weekly` (on `weekday`, 1 = Monday to 7 = Sunday) or `monthly` (on `dayOfMonth`, 1 to 28); `time` is `HH:mm` in the server's time zone; `destination` is `data` (`<data>/server-backups`), `gdrive` or `smb`. Times are epoch milliseconds. |
| `PUT /api/v1/migration/schedule` | Saves the `settings` object above and answers like `GET`. A masked or missing passphrase keeps the saved one; switching on needs one of at least 8 characters, and a connected Google Drive or set-up file share for those destinations. |
| `POST /api/v1/migration/schedule/run` | Makes a backup now with the saved settings and waits for it: `{"ok", "message"}`. |
| `GET /api/v1/migration/schedule/files?destination=` | Backups at the schedule's destination (or the one named), newest first: `[{"name", "size", "modified", "info"?}]`. |
| `GET /api/v1/migration/schedule/files/{name}` | Downloads a backup from `<data>/server-backups`. |
| `DELETE /api/v1/migration/schedule/files/{name}?destination=` | Deletes one. |
| `POST /api/v1/migration/schedule/restore` | `{"name", "destination"?, "passphrase"?}`. Restores it as `/migration/restore`; a blank passphrase uses the schedule's. |
| `GET /api/v1/migration/gdrive` | `{"clientId", "clientSecret" (masked), "folderName", "connected", "account", "userCode"?, "verificationUrl"?, "codeExpiresAt"?, "error"?}`. |
| `PUT /api/v1/migration/gdrive` | `{"clientId", "clientSecret", "folderName"}`: a Google Cloud OAuth client of type "TVs and Limited Input devices". A masked or missing secret keeps the saved one; a different client forgets the sign-in. |
| `POST /api/v1/migration/gdrive/connect` | Starts Google's device sign-in (scope `drive.file`) and answers with `userCode` and `verificationUrl`. The server waits for it in the background; poll `GET` until `connected`. |
| `POST /api/v1/migration/gdrive/test` | Finds or makes the folder in My Drive: `{"ok", "message"}`. |
| `POST /api/v1/migration/gdrive/disconnect` | Revokes and forgets the sign-in. |

## Updating the server through Portainer

The server can update itself by asking Portainer (on the home network) to
redeploy its stack with the image pulled again, like **Update the stack**
with **Re-pull image** on. The Portainer details are stored encrypted; the
token is never returned.

| Method and path | What it does |
| --- | --- |
| `GET /api/v1/update` | `{"version", "portainer": {"url", "tokenSet", "trustSelfSigned", "stackId", "stackName", "endpointId"}, "state", "message", "startedAt", "fromVersion", "targetVersion", "health", "cleanup"}`. `state` is `idle`, `running`, `failed` or `done` for the last update. `health` is the server container's health as Portainer reports it (`healthy`, `starting`, `unhealthy`, or `running` when there's no health check; `null` when Portainer isn't set up or can't be reached). `cleanup` says what happened to the old image. `removeOldImages` says whether old images are removed (on unless turned off). `homeAssistantAddon` is true for the Home Assistant add-on, which doesn't use Portainer. |
| `PUT /api/v1/update/cleanup` | `{"removeOldImages": false}` turns removing old server images off (`true` turns it back on). Answers like `GET /api/v1/update`. |
| `PUT /api/v1/update/portainer` | Saves `{"url", "token", "trustSelfSigned", "stackId", "stackName", "endpointId"}`. A blank or `********` token keeps the saved one. `endpointId` is optional (the stack's own environment is used). Returns the same as `GET /api/v1/update`. |
| `POST /api/v1/update/portainer/stacks` | Lists Portainer's stacks using `{"url", "token", "trustSelfSigned"}` (a blank or `********` token uses the saved one): `[{"id", "name", "endpointId", "git", "status"}]`. Also tests the connection. |
| `POST /api/v1/update/preview` | `{"targetVersion", "composeChanges"}`: what the update would add to the stack, without doing it. Returns `{"items": [{"kind", "text"}]}`, where `kind` is `add`, `kept` (something is already there and stays as it is) or `clash` (needs the person: a host port already in use, a stack variable with no default, a Git stack, or a section written on one line). |
| `POST /api/v1/update` | `{"targetVersion": "0.0.4", "composeChanges": [...]}` (both optional). `composeChanges` is the `changes` list of the new release's `deploy/compose-changes.json`. Answers `202` at once, then asks Portainer to redeploy; the server restarts within a few minutes. `409` if an update is already running or the server is a Home Assistant add-on (Home Assistant updates those), `400` if Portainer isn't set up. After the restart, `GET /api/v1/update` shows `done`, or `failed` with the reason. |

Web editor stacks are redeployed with their current compose file and
environment variables; Git stacks through Portainer's Git redeploy.

With `composeChanges`, the server adds the changes that are due (newer than
the running version, up to `targetVersion`) to the stack before redeploying:
new environment variables, ports, volumes and labels go into the compose file
as extra lines inside their sections, and new stack variables are added to
Portainer's environment variables. Nothing is removed or replaced: a variable,
port target or volume target that's already there is left as it is, and
clashes are skipped. The stack's compose file and variables are saved first to
`<data>/compose-backups/stack-<id>-<time>-before-update.yml` and `.env`.
`GET /api/v1/update` then lists what was done in `stackChanges` and names the
backup in `stackBackup`.

Before redeploying, the server notes the image its container runs. After the
restart, once Portainer reports the new container healthy (it waits up to 5
minutes), it deletes that old image through Portainer, along with every other
untagged image of the same repository (taken from the container's image name,
like `ghcr.io/bwrk85/solarwatch-server`). It does this sweep on every start, not
only after an update, so images left by earlier updates go too. Images that still
have a tag, come from another repository, or are used by any container (even a
stopped one) are left alone. `cleanup` reports the result after an update. Turn it off with
`PUT /api/v1/update/cleanup` (in the app: Settings → App → App updates → SolarWatch server → Remove old server images). The server finds its own container by its
ID (the container's hostname) or else by the name `solarwatch-server`.

## Logs

`GET /api/v1/logging` returns the log levels and files:
`{"level": "INFO", "defaultLevel": "INFO", "chosenInApp": false, "appLevel": "INFO", "folder": "/data/logs", "writing": true, "serverLogBytes": n, "appLogBytes": n}`.
`defaultLevel` is `SW_LOG_LEVEL`; `level` is what the server uses now. `folder` is where the files are saved: `logs/` in the data folder unless `SW_LOG_DIR` points elsewhere.

`PUT /api/v1/logging` with `{"level": "DEBUG"}` and/or `{"appLevel": "WARN"}`
changes them (levels `ERROR`, `WARN`, `INFO`, `DEBUG`, `TRACE`, and `OFF` for
the app only) and keeps the choice in the database. Returns the same as `GET`.

`GET /api/v1/logs?file=server|app&lines=400&min=WARN` returns
`{"file": "server", "text": "..."}` with the last `lines` lines (at most 5000)
of `server.log` or `app.log`. With `min`, only entries at that level or worse,
each with its stack trace.

`POST /api/v1/logs/app` takes the app's log lines as plain text (at most 2 MB),
already formatted as `yyyy-MM-dd HH:mm:ss.SSS LEVEL Tag - message` with
secrets hidden, and adds them to `app.log` (unless the app level is `OFF`).
Returns `{"ok": true, "appLevel": "INFO"}` so the app picks up the level.

## Sharing with the developer

Two switches in the settings (`shareUsage` and `shareDebug`, plus `shareHistory` to include past readings) let the person share anonymous usage readings and error reports with the SolarWatch developer. Nothing is sent while a switch is off. Readings are sent every five minutes, and the forecast the server worked out (the next 72 hours of expected solar, cloud cover and temperature, the source used and its calibration, plus the daily forecast-against-actual checks) with them every few hours; errors logged at `ERROR` are sent as they happen, grouped by kind. While either switch is on, the setup (battery size and measured capacity, reserve, margin, charge and export limits, panels, rates, car and bill targets, which automatic controls are on) and the battery plan in words are sent about once an hour. Passwords, API keys, IP addresses, host names and serial numbers are removed before anything leaves the server.

`GET /api/v1/share` returns `{"usage", "history", "debug", "registered", "tracing", "tracingUntil"}`.

`GET /api/v1/diagnostics/preview?minutes=30` returns `{"text": "..."}`: the last `minutes` of the server and app logs as they would be sent (scrubbed).

`POST /api/v1/diagnostics/send` with `{"minutes": 30, "kind": "last-minutes"}` sends that text to the developer (`400` unless debug sharing is on; `kind` may also be `replicate`).

`POST /api/v1/diagnostics/trace` with `{"on": true}` switches the server and app logs to `TRACE` for 30 minutes, and `{"on": false}` puts the earlier levels back.

`POST /api/v1/share/delete` removes everything shared so far from the developer's server and forgets this server's sharing ID.

## Export and import

`GET /api/v1/export[?secrets=true]` streams a gzipped JSON Lines file: a
header line (`format`, `version`, `settings`, `learned`), then one line per
minute reading (`{"t":"s", ...SampleDto}`) and per source history point
(`{"t":"p", ...PointDto}`). Secrets are masked unless `secrets=true`.

`POST /api/v1/import[?settings=true]` takes the same file, gzipped or not.
Readings are merged (a reading at the same time is replaced). The header's
settings and learned values are applied only with `settings=true`. Returns
`{"samples": n, "points": n, "settings": bool, "from": ms, "to": ms}`.
