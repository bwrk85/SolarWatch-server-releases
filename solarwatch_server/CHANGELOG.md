# What's new

Each release gets a section here. Add changes under "Unreleased" as they're
merged; the "Build image" workflow turns that heading into the new version
number. Keep entries short and written for the person running the server.

## Unreleased

## 0.8.23 (2027-01-02)

- The best plans, the season estimates and the Battery plan are now worked out again by themselves when you change your battery, solar or rate settings.
- History from before SolarWatch can be imported from your SolarEdge, from Settings → Energy and money → System changes and history (or from the app). You see the totals first, and each import can be removed again. It uses your mySolarEdge login, not your monthly API requests. Not yet tried against a real account.
- Note when you added panels, a battery or a new inverter; the dashboard says when a period reaches back before a change.

## 0.8.22 (2027-01-02)

- Finding the best plans is several times faster: plans are now worked out side by side on all processor cores.
- The app now has this server do the work of finding the best plans.
- My saved plans, on the Settings page and shared with the app: every plan you pick as yours is kept, along with the rates you had before it, so you can go back to your own with one tap.

## 0.8.21 (2027-01-02)

- Find the best plans can now estimate summer, autumn, winter, spring or a whole year, using last year's weather at your home. You can set how much your home uses in each season, in kWh a day or as a percentage; it starts with a guess.
- The best plans search now also looks at the plans with the most free grid power, not only the biggest feed-in offers.
- Finding the best plans can now be limited to the retailers you tick, such as only Origin Energy, COVAU and Red Energy.

## 0.8.20 (2027-01-02)

- Compare plans now shows the name of the plan you picked, not just the retailer. Pick the plan again to add the name to one chosen earlier.
- The dashboard's Compare plans card can find the best plans at your postcode: it works out what the biggest solar feed-in offers could have made from your own readings and puts them in order.

## 0.8.19 (2027-01-02)

- If you share usage or debug data with the developer, the server now also shares how it is set up (such as battery size and measured capacity, reserve, export limit, rates, bill target and automatic controls) and the battery plan it worked out.
- The web Compare plans card can show a best case: what each plan could have made with the battery and car run to suit it, and on a single day what to do and when.
- New optional settings for it: battery wear cost and grid import limit.

## 0.8.18 (2027-01-02)

- The dashboard's Overnight use card now graphs the grid and EV charging too, shows where the battery's energy went (home, car or sold), and you can tap a name in its key to show or hide it.

## 0.8.17 (2027-01-02)

- The spare solar test now waits up to five minutes for the battery to stop charging, and a failed test says what happened: solar, house use, battery and grid at each reading.
- The server measures your battery's usable capacity at night, from the energy it gives while its charge level falls. The result is noted under Usable capacity in Settings, in kWh and money, with a button to use it, and the dashboard and app alert you if your setting is more than 10% out.

## 0.8.16 (2027-01-02)

- Plan results on the web Settings page can be sorted by lowest grid purchase rates, and narrowed to Solar Sharer plans (those with free grid power) and/or plans with a solar feed-in rate.
- Entering your postcode scrolls it to the top of the screen.

## 0.8.15 (2027-01-02)

- Help explains what the app now shows while it updates the server and itself.
- Plan searches on the web Settings page now start on time of use plans, and All retailers lists every matching plan at your postcode together.
- The Finding your plans animation says what it is loading.

## 0.8.14 (2027-01-02)

- Searching for plans on the web Settings page now shows a "Finding your plans" animation until the results arrive.

- Plan results show each plan's feed-in rate, free grid power and daily supply charge, and can be sorted by any of the three.
- Browsing plans on the web Settings page now lists only the retailers that sell at your postcode.
- Before picking a retailer you can choose whether you have a controlled load (plans without it are shown unless you do) and whether you want single rate or time of use plans.
- The Overnight use card on the dashboard's Trends page now sits under the power chart.

## 0.8.13 (2027-01-02)

- The dashboard's Trends page has a new Overnight use card, as in the app: what your home used, and what came out of the battery, between sunset and sunrise, for a day, 3 days, a week or a month.
- Tap an air conditioner fault such as Error LC to see what the code means, for common Daikin and Samsung codes.

## 0.8.12 (2027-01-01)

- SolarEdge going offline (after a blackout, say) is now noticed: an alert tells you to restart it, its old figure is no longer counted as solar or home use, and the history is corrected for the time it was off.
- The House view has a new house and sky: new pictures of the house for dawn, day, dusk and night, a new wall charger, inverter and battery that appear only when you have them set up, and a new sun, moon and Milky Way.
- The House view now shows blood moons, solar eclipses and the International Space Station when they can be seen from your home, with their times.
- Home Assistant add-on: fixed "Logs go to the console only" when **Log folder** is a folder under `/share`, including network storage added in Home Assistant.
- The web Settings page no longer says "Settings were changed on another device" after you save your own changes.
- Help and the setup guide explain what to do when updating fails with "Failed to parse server certificates".

## 0.8.11 (2026-12-30)

- Help: editing the server's Portainer setup from the app's Edit settings on a computer page.
- Errors such as why the server can't reach Portainer now reach the app through Cloudflare, instead of a bare "Server error (HTTP 502)".
- The app's update prompt only checks your stack when the new version adds something to it, tries twice, and says plainly when it couldn't check.

## 0.8.10 (2026-12-30)

- Car page: tick Sent to fleet on an odometer reading once your fleet company has it. The Odometer card shows where your submissions are up to, and the CSV export has a Sent to fleet company column.
- You can go live with a bill target as soon as there are 7 full days of readings, without waiting for its 7-day dry run. Readings from before you chose a target count too.
- The Battery plan card now says when your bill target isn't holding a sale back, and no longer says nothing is controlled while SolarWatch is controlling something.

## 0.8.9 (2026-12-29)

- After something is switched or set, the server and the Air con page check the air conditioner every 2 seconds for 10 seconds, so the result shows quickly, including a fault appearing or clearing.

## 0.8.8 (2026-12-29)

- Air con faults now show on the Air con page, such as "Error LC" from an AirTouch 5, even while the air conditioner is off.

## 0.8.7 (2026-12-28)

- Server release to accommodate app updates: the app now checks for updates every time it is opened or returned to, and every 6 hours.

## 0.8.6 (2026-12-28)

- Server release to accommodate app updates.

## 0.8.5 (2026-12-28)

- The app now checks for server and app updates without using up GitHub's hourly limit, at most once every 6 hours (Check now still looks straight away).

## 0.8.4 (2026-12-28)

- Help covers the choice of house designs in the Android app's Console mode. It only changes the console screen on that device: the web dashboard's House stays as it is, and nothing about your Docker stack changes.

- You can give an air conditioner zone your own name: tap the zone's name on the Air con page, then Rename zone. Handy if your console cuts a name short, such as "Aimée" showing as "Aimé".
- SolarWatch now warns you when your inverter's export limit would hold back a discharge. You can have it raise the limit for that time and put it back afterwards: ask each time, always or never (Settings → Installer → Export limit).
- With another inverter set up, your main inverter's export limit can't be set below 5% of the other inverters' rating.
- No change to your Docker stack is needed.

## 0.8.3 (2026-12-28)

- Air conditioners on your network are now found again if your router gives them a new address: AirTouch 5 and 4, iZone and Daikin. If the server controls or schedules yours, it asks first under Settings → Find devices. Find devices now recognises an AirTouch 4 the way AirTouch 4 announces itself. None of this has been tried on a real console yet. No change to your Docker stack is needed.
- Find sensors on the broker, under Home Assistant (MQTT), lists the power sensors the server can see (hot water, pool pump, smart plugs) so you can add them without typing topics. Find broker looks for the broker itself. No change to your Docker stack is needed.
- Help has a new page about Console mode, the Android app's new home screen for a tablet or wall panel. It is set on that device in the app; a server is highly recommended for it, and nothing about your Docker stack changes.
- If your router gives a device a new address, the server now finds it again by its serial number. Inverters and Wall Connectors it only reads are updated by themselves; anything with a password, or a battery the server controls, asks you first under Settings → Find devices. FoxESS, GoodWe DT/ES and the GoodWe EV charger aren't followed. No change to your Docker stack is needed.
- New Find devices button on the Settings page (and in the app): the server searches your home network for inverters, chargers and air conditioners, shows what it thinks each one is, and fills in the settings when you confirm. No change to your Docker stack is needed. Most kinds haven't been tried against real equipment yet, so check each result.

## 0.8.2 (2026-12-27)

- Experimental: Fujitsu air conditioners that use the FGLair app work with the Air con page: choose Fujitsu under Settings → Air conditioning → Air conditioner and enter your FGLair email and password. (A Fujitsu that uses the anywAiR app works through Sensibo instead.) It signs in with the FGLair app's own codes, which Fujitsu could change, and hasn't been tried with a real account yet, so it has no schedules or automatic control.
- Mitsubishi Electric air conditioners in Australia and New Zealand work with the Air con page: choose Mitsubishi Electric under Settings → Air conditioning → Air conditioner and enter your Wi-Fi Control app email and password. It hasn't been tried with a real account yet, so it has no schedules or automatic control.
- LG ThinQ air conditioners work with the Air con page: choose LG ThinQ under Settings → Air conditioning → Air conditioner, then enter your country code and a ThinQ access token. It hasn't been tried with a real account yet, so it has no schedules or automatic control.
- ActronAir Neo and Que systems work with the Air con page: choose ActronAir under Settings → Air conditioning → Air conditioner and tap Sign in to ActronAir. It hasn't been tried with a real system yet, so it has no schedules or automatic control.
- Sensibo controllers work with the Air con page: choose Sensibo under Settings → Air conditioning → Air conditioner and enter your Sensibo API key. It hasn't been tried with a real account yet, so it has no schedules or automatic control.
- Daikin air conditioners with a Wi-Fi adapter (BRP069) or a ducted AirBase (BRP15B61) work with the Air con page: choose it under Settings → Air conditioning → Air conditioner. It hasn't been tried on real equipment yet, so it has no schedules or automatic control.
- iZone ducted systems work with the Air con page: choose iZone under Settings → Air conditioning → Air conditioner. It hasn't been tried on real equipment yet, so it has no schedules or automatic control.
- AirTouch 4 consoles work with the Air con page: choose the console under Settings → Air conditioning → Air conditioner. It hasn't been tried on real equipment yet, so it has no schedules or automatic control.
- Air con schedules: the server turns the air conditioner on and off at set times, once an on and an off from the page have been seen to work.
- New Air con page on the web dashboard and in the app when an AirTouch 5 is set up: switch the air conditioner and each zone on or off, and change set temperatures, mode, fan speed and damper openings. The air conditioning card has moved there from the Home page.
- Air con graphs: each zone's temperature for today, 7 days or 30 days against the weather outside, running time per day, and a view of one zone with its thermostat setting.

## 0.8.1 (2026-12-26)

- The choices at the top of the Home page are now called House, Flow and Overview (Flow was Diagram, and Overview was Boxes).
- New under Installer → Automatic control → Charge the battery from the grid: when one of your own discharge slots works against the plan (it clashes with a grid charge, would leave you buying power later, or takes the car's charging time), SolarWatch can stop it at a higher battery level or switch it off for that run, then put it back. It asks first unless you choose otherwise.
- Settings → GoodWe now has an Eco mode field, which reads your inverter and says whether it is in Eco mode (hybrid inverters read over your home network).
- Selling from the battery no longer says your own charge slot is in the way when it doesn't overlap the sale, so you aren't asked to switch it off.
- New under Installer → Automatic control → Sell from the battery: choose what happens when one of your own time slots is in the way of a sale (ask me each time, switch it off for the sale, or never). A slot switched off for a sale is turned back on as soon as the sale no longer needs it.
- Your own charge slot now counts as the free refill, so selling can rely on it without grid charging.

## 0.8.0 (2026-12-26)

- The web interface now shows the server's version number at the bottom of the menu on every page, including Settings and Help.
- The web interface's Now page is now called Home.
- A new Car page, shown when you have a car or an EV charger, holds the EV charging cards, with new ones: Ready to go, Charging today, where the charge came from, this month's cost, charging history, recent charges and the car's charge level.
- Keep an odometer record on the Car page: add readings by date, see distance, energy per 100 km and petrol savings, and export the readings and charge history as a CSV file.
- New Petrol comparison settings, for the savings figure.

## 0.7.22 (2026-12-26)

- A Zappi is now kept Stopped when the car doesn't need charging, instead of being left on Eco+, which could draw on the home battery. Eco+ is only used while there is real spare solar for the car (in the plan's solar hours, or past the car's minimum with Use spare solar for the car on).
- Charge the car by hand from the EV charging card: Charge now (Fast), Eco+, Eco or Stop. Set an end time or a car charge level and automatic control takes over again when it's reached, or when you unplug (needs a SolarWatch server).
- Changing the Zappi in the myenergi app no longer switches car charging control off: your choice is left until you unplug.

## 0.7.21 (2026-12-26)

- Selling from the battery now discharges flat out in a short burst at the start of the feed-in window, instead of slowly across the whole window. This stops the house eating part of the sale, and buying from the grid while the battery still has charge. Cars stopped for the sale go back when the window ends.
- Plans filled in from Energy Made Easy now include GST. Before, usage, supply and controlled load prices came in without it, so the other plan looked about 10% cheaper than it is. If you filled a plan in this way before, pick it again and save.
- Browsing retailers' plans on the Settings page now lists each plan once. If the retailer publishes it in several versions, such as with or without controlled load (off-peak hot water), you pick yours after looking at it, and the controlled load rates are shown.
- The stray "null" line under a plan's details is gone.
- The car plan now says the car has reached its target when it is exactly at the level you wanted, instead of "already above" it.

## 0.7.20 (2026-12-26)

- Settings → Installer → Export limit has a supervised test that finds out whether your GoodWe counts the limit in watts, so SolarWatch can then change it.

- Help and settings no longer send you to GoodWe's retired SolarGo app.

## 0.7.19 (2026-12-26)

- New under Settings → Installer → Export limit: see each inverter's grid export limit, and change it or put it back on GoodWe hybrid, Huawei and Sigenergy inverters. New and not yet tried on real hardware.

## 0.7.18 (2026-12-26)

- Trends has a new ring for EV charging beside Solar, Home, Bought and Sold.
- Page titles are now in SolarWatch amber beside the logo, and the menu button's lines are in the logo's colours.
- GoodWe time slots 5 to 8 (set in SEMS+) are now read, shown on the Schedules page, counted by the battery plan and checked before SolarWatch charges or sells.
- A new Schedules page in the menu shows what SolarWatch has planned, is doing and has done, what is set on your inverter (such as SEMS+ timed charge and discharge) and your Zappi's boost timers. Skip or delete anything planned, and disable, re-enable or delete a GoodWe's time slots.
- Paid off-peak charging can buy at your cheapest rate to avoid dearer power when your bill target would be missed. It's off until you switch it on, does a 7-day dry run first, and only goes live when you tell it to.
- Optionally buy free power to sell when your bill target can't be reached otherwise. Off by default, with its own dry run.
- Selling now waits while your car has to charge to reach its minimum by departure.
- Set a bill target (a bill of nothing, a set credit, or a most-you'll-pay amount) and selling is held to what gets you there. It starts in a dry run.
- With House battery first or Car first, free power windows now fill the home battery to your charge limit and the car until it's full.
- Choose who gets the spare solar first: the usual order, the house battery, or the car (Installer → Automatic control).
- Fixed: with spare solar for the car on, battery charging is now paused during zero feed-in hours too, and left alone in your free power windows.
- On a phone on its side, or full screen, today's chart, the live figures and the battery now fit on one screen.
- The column and bar graphs are drawn much thicker, so they're easier to read.
- Grid charging, selling, car charging and spare solar for the car are now one section, Installer → Automatic control. Each has a switch showing Off, Dry run or Live, with buttons to put everything in dry run or stop everything.
- It offers only the battery and charger you've set up, and keeps one log for all four, with a "Changes only" filter.
- A finished 7-day dry run is now kept when you switch something off and on again.
- Switching off spare solar for the car now sets a Zappi it had stopped back to Eco+, instead of leaving it Stopped.
- Grid charging keeps to your free period's exact times, such as 11:30 to 13:45, and stops when a free daily allowance is nearly used up.

## 0.7.17 (2026-12-26)

- A new look for the web interface, matching the app: navy and sky blue with an amber highlight, a new typeface, rounded cards, and light and dark themes redrawn, with the same graph colours as the app.
- The long dashboard is now three pages, Now, Trends and Details, with a menu down the side (behind ☰ on a phone).
- Now can show the live figures as the House, the power-flow diagram or boxes, and has a Battery card and today's power chart, like the app.
- Trends opens with rings for solar, home, bought and sold.
- Settings is a list of groups you tap into, with a search box.
- A Full screen button shows the house full screen on a computer or wall console.

## 0.7.16 (2026-12-25)

- Help has a new page about the app's home screen widgets.
- Amber Electric now sits in the background, as the optional extra it is: its settings are at the bottom of Energy and money, the price has moved from the top row to a small card lower down (buy, sell and spike warnings), and Compare plans no longer advertises it. Everything else about it works as before.

## 0.7.15 (2026-12-25)

- Help: how to use the new test buttons and checks on the app's Edit settings on a computer page.

## 0.7.14 (2026-12-25)

- Gaps in Trends now include car charging from Easee and Ohme history, and from Evnex sessions that charged without long stops. With several chargers, all of their histories are added together. Not tried against real accounts yet.
- Experimental: Spare solar for the car can now pause battery charging on an Alpha ESS too (enter its address under Settings → Alpha ESS). The battery also stops running the house while paused. Not tried on real hardware, so run the test first.
- Experimental: selling from the battery now also works with FoxESS (read over your network), Alpha ESS (enter its address under Settings → Alpha ESS) and Deye / Sunsynk. None has been tried on real hardware, so run the supervised test first, and read the Deye warning: its settings stay changed if the server is lost during a sale (at most half an hour of selling a day, never below your reserve).
- Gaps in Trends are now also filled from FoxESS Cloud, Alpha ESS and Tesla (Fleet API) history, and from a Fronius's own archive. Other inverter brands keep no history SolarWatch can read. Not tried against real systems yet.
- Experimental: Spare solar for the car can now pause battery charging on FoxESS (local), Sigenergy and SMA Sunny Boy Storage too. None has been tried on real hardware, so run the test first. A Sigenergy also stops running the house from the battery while paused.
- Experimental: following spare solar now works with every car charger, not only OCPP. An Easee, Wallbox, Wattpilot, GoodWe EV charger, Sigen AC charger, Evnex or Tesla car is told how many amps to take; an Ohme or Sigen DC charger is switched on and off. None has been tried on real hardware yet. Needs a SolarWatch server; update the server for this.
- Selling from the battery now also works with Huawei, SolarEdge, Fronius, Sigenergy and SMA batteries (experimental, off until your install passes the supervised test).
- Selling from the battery now pauses a car charging on any charger SolarWatch can control, not just a Zappi, and resumes it afterwards.

## 0.7.13 (2026-12-24)

- The Next days card, on the web dashboard and in the app, now shows "What was forecast today" under "Rest of today": yesterday evening's forecast for the whole day, so you can see how today is going against it.
- Help for editing the Android app's settings on a computer now says the page is laid out like the app's Settings.

## 0.7.12 (2026-12-23)

- Help for editing the Android app's settings on a computer now gives the address to use: https://configbridge.bwrk85.com.

## 0.7.11 (2026-12-23)

- Server release to accommodate app updates.

## 0.7.10 (2026-12-23)

- Server release to accommodate app updates. Help now says the update pop-up waits for both the server and the app to be checked.

## 0.7.9 (2026-12-23)

- Help now covers the Android app's new Edit settings on a computer option. Nothing changes on the server or its web interface.
- Experimental: with an OCPP charger, car charging control can follow spare solar by changing the charging amps, in the same order as a Zappi (car to its level, then the battery to full, then the car from excess). Switch on Follow spare solar under Installer → Car charging. Needs a SolarWatch server; update the server for this.

## 0.7.8 (2026-12-23)

- House view: the Buying/Selling and Battery cards now show the kWh bought, sold, charged or discharged so far today.
- Spare solar for the car: with a Zappi in Eco+, SolarWatch can pause home battery charging (GoodWe, Sungrow, Huawei, SolarEdge, Fronius and Deye / Sunsynk) so the car gets the spare solar, charging the car to its minimum or trip level first, then the battery to full, then the car again from excess solar (but not during a discharge). Off until you run its test and switch it on, under Installer → Spare solar for the car. Other batteries can't be paused, but the car still waits for them to be full.
- New switch, off to start with: Settings → Sunrise and sunset → Skip inverter cloud checks overnight. Between last light and first light, inverter cloud services without a battery aren't asked, which saves SolarEdge's monthly requests. SolarEdge's status now shows how many requests are left.
- Open SolarEdge alerts now show in red on the dashboard and in the app (cloud sign-in needed).
- Gaps in history are now also filled from SolarEdge's official history, using only requests you have to spare.
- Dry runs now say when to stop: a warning 5 minutes before a charge, sale, fast car charge or free-window air conditioner change is due to end, and another straight away if it ends early. A dry run grid charge is also no longer logged again every minute while its window is on.
- The battery plan is now worked out again within seconds of a new car charge level or setting, and the web dashboard shows it within half a minute.

## 0.7.7 (2026-12-23)

- A brief inverter or battery dropout (such as a nightly restart) no longer sends a "Problems" notification. You're still told if it lasts 10 minutes, or straight away if a charge or sale is on. The control log notes when it went quiet and when it came back.

## 0.7.6 (2026-12-22)

- Air conditioning: the server can now read a Polyaire AirTouch 5 every minute and keep its history. A new dashboard card shows each air conditioner and zone, with rooms outside your comfortable range marked. Set it up under Settings → Air conditioning. It only reads, unless you switch on the control below.
- The air conditioning card now shows what SolarWatch has learned about your air conditioner and rooms, offers a guided test run to measure its power, and suggests set temperatures when power is free or the battery would run short. The battery plan also forecasts the air conditioner separately once it knows enough.
- New, off by default: the server can move your AirTouch 5's set temperature, by up to 2° inside your comfortable range, to use free power and spare solar or to save the battery. Set it up under Settings → Installer → Air conditioner after a test run, a 7-day dry run and a supervised test. It hasn't been tried on a real AirTouch yet.
- Selling now also works with a Sungrow SH hybrid (experimental, not tried on real hardware). The server stops any sale when it shuts down or restarts.

## 0.7.5 (2026-12-22)

- New Selling control under Installer: sells from a GoodWe's battery in your high feed-in windows. It starts off, has a dry run and a supervised test before it can be switched on, and asks before switching off any time slot you set yourself.

- New Grid connection card under Settings → Energy and money: single or three phase (filled in from your devices where they say), your electricity network and your export limit, with that network's usual limit suggested. The export limit moved there from Battery and solar panels.
- The Battery plan (dashboard and app) now says how much you could sell from your battery in your high feed-in windows, what it would earn and how much to refill in your free window, using your own tariffs, forecast, home use and car plan. It's advice only; nothing is discharged for you.
- Solar feed-in tariff windows can now have a daily limit (kWh) and an over-limit rate, in Settings in the web interface too.
- New optional settings under Battery and solar panels: Fastest discharge (kW) and Grid export limit (kW).
- Fixed the Battery plan ignoring a discharge time set on a GoodWe that has no battery level of its own.

## 0.7.4 (2026-12-22)

- Car charging can now start and stop a Tesla car itself (Settings → Tesla account: add your private key, sign in again and add the key to the car; then Installer → Car charging → Tesla car). It only acts while the car is plugged in at home, and hasn't been tried on a real car yet.
- Fixed the car plan never seeing the car's charge level, so the Car line in the plan, car charging control and the Home Assistant car battery sensor now work from it.
- Grid charging now also works, as experimental support, with Alpha ESS, Deye / Sunsynk, Fronius, FoxESS, Sigenergy, SMA and SolarEdge batteries. These haven't been tried on real hardware, so run the dry run first and watch the first charge. Choose the battery under Settings → Installer → Grid charging.
- Car charging control now also pauses and resumes Sigen AC and DC chargers, and, as experimental features, Ohme, Fronius Wattpilot and GoodWe EV chargers. None has been tried on a real charger.

## 0.7.3 (2026-12-22)

- The Car charging plan settings are clearer: Every day (daily minimum charge and leave-by time), One-off trip (trip day and charge needed on that day) and Charger now each have a small heading.
- The car trip day in the web Settings now opens a calendar to pick the date, like the billing dates already do. The calendar shows dates in your browser's own format. The app's new Date format setting (Settings → App → Appearance) is for the phone only.

## 0.7.2 (2026-12-21)

- The web dashboard's Next days card now shows each day's solar figure as a likely range (for example "24 kWh (19–30)"), drawn as a line through the solar bar, and Trends has a new Solar forecast versus actual chart for the 3 days, week and month views. The server keeps 40 days of forecast checks (it was 21).
- New action notifications: the server now lists what its battery and car charging control does (starts, changes or stops a charge, backs off, hits a problem). The app turns each into a phone notification, and the web dashboard into a browser notification while it's open. Choose the kinds (Battery charging, Car charger, Problems, Dry run) in the app under Settings → App → Alerts → Actions, or on the web Settings page under Notifications.

## 0.7.1 (2026-12-21)

- Going away? Set a trip day and the charge you need when you leave under Settings → Cars → Car charging plan (also on the web Settings page). The plan looks at the weather for the next 7 days and charges the car early, on sunny days or in your free window, so it is ready even if the weather turns poor.
- New alerts when your free window's daily allowance is nearly used or has run out, so you aren't charged unexpectedly. The plan and the car charging control count what has been used already, and the car stops before the allowance is gone unless carrying on at the over-allowance rate is the cheapest way to charge it.
- Battery plan: when your free window has a daily allowance, the car and the battery now share it, car minimum first, instead of the battery's top-up ignoring the limit. The plan shows the paid imports if the car takes most of it.
- Car charging control can now also drive an Evnex charger. It is experimental: Evnex has no public API, so it may stop working if Evnex changes things, and it has not been tried on a real charger.
- Car charging control now also works with an Easee or a Wallbox charger, as well as a Zappi or an OCPP charger. SolarWatch pauses and resumes the charger to follow the car plan. Choose it under Installer → Car charging. This has not been tried on a real charger yet.

## 0.7.0 (2026-12-21)

- New: Volvo cars. Under Settings → Cars → Volvo car, sign in with your own free Volvo developer application and SolarWatch shows the car's battery level, range and charging. This has not been tried on a real Volvo yet.
- Settings (web): a Tesla car card under Cars, with the Read my Tesla car switch, so the car is where you'd look for it. The sign-in stays in the Tesla account section, shared with a Powerwall 3.
- Settings (web): the car's charging plan (minimum charge, departure time, charger power) now has its own Car charging plan section under Cars (with the car's battery size), so it works for any car, with or without the estimate, instead of being tucked inside Energy and money. The safety margin stays with the battery as Battery plan.
- Web dashboard: the Next days chart and its key now use the same colours as the graphs and the app (solar orange, home blue, battery green, car purple), with cyan for charge windows, gold for discharge windows and red for the margin line.
- Next days (web dashboard): every colour on the chart is now distinct (solar amber, home purple, battery teal, car top-up blue, charge battery green, discharge battery orange, the same shades as the app), and the key is on two rows with the same wording as the app.

## 0.6.34 (2026-12-21)

- Next days (web dashboard): the chart now has a full key (solar, home, battery, top-up or car, margin, and the charge and discharge windows when there are any), and the scrollbar no longer covers the daily figures under the bars.

## 0.6.33 (2026-12-21)

- Next days and Battery plan: the server now also reads a Huawei LUNA2000's time-of-use periods and a Sungrow SH's forced-charging periods (new, not yet checked on real hardware), about every five minutes and read-only, and the plan counts them like a GoodWe's. Anything that doesn't look right is ignored.
- Next days and Battery plan: charge and discharge windows already set on a GoodWe (such as a nightly TOU discharge in SEMS+) are shown as green and orange bands on the battery graph, past days included, and the battery line, runway and top-up advice now count them. The server reads them about every five minutes and never changes them.
- Next days (web dashboard): the solar and home-use bars are back under each day's figures in the list, on one scale so days compare by eye, alongside the week chart.
- New: Car charging control (Installer → Car charging, also in the app). The server can tell a myenergi Zappi or an OCPP charger when to charge, following the car plan: full speed in a free window or at the cheapest paid hours to reach the car's minimum by departure, and spare solar only otherwise. It starts off, begins with a 7-day dry run that only logs, and Stop puts the charger back. It hasn't been tried on real chargers yet.

## 0.6.32 (2026-12-21)

- Two more EV chargers can be read: Evnex (such as the E2, through the Evnex app's account) and the GoodWe EV charger (HCA, over your home network). Their power, plug state and session energy show with your other chargers. Both are new and haven't been tried on real chargers yet.

- Solcast is now asked for the full week ahead (it only sent 2 days before), and the forecast says it comes from Solcast whenever Solcast covers at least a day. Before, it showed "Open-Meteo" unless Solcast covered half of the days shown, even while Solcast's numbers were being used for the first days.
- The dashboard's Compare plans card now shows the plan with the best bill in green (its name and its bill). The "no solar or battery" column isn't counted, and a tie has no winner.
- The web dashboard's Next days card is now a week chart too: the battery's predicted charge as a line, cloudy days shaded, planned top-ups and car charging as blue bands, and a bar for each day's solar and home use, with Spare and Short still listed. Scroll left to see what really happened on the last few days.

## 0.6.31 (2026-12-21)

- Help now says the app update starts as soon as the new server is running, without waiting for its health check.

## 0.6.30 (2026-12-21)

- This bill so far: the red warning now says how much grid power you've paid for today. It only shows once that's over 1 kWh, and power bought in a free window doesn't count.
- Logs can be saved somewhere else, such as a file share: set `SW_LOG_DIR` (Home Assistant add-on: the new **Log folder** option, for example `/share/solarwatch-logs`). They stay in `/data/logs` unless you change it.
- Compare plans (web dashboard): the other plan's column is now named after its retailer instead of just "Other plan".
- Compare plans (web dashboard): choose how long a stretch to compare: your billing period (the default), a day, 3 days, a week, a month, a quarter or a year.

## 0.6.29 (2026-12-21)

- Amber simulation (web Settings): the "usage rate from your Amber quote" box and the time blocks are gone. Network and other charges are one plain field with a typical estimate filled in. Also fixed a stray "null" shown under some rate editors.
- The web Settings page is easier to follow: every card folds open and closed, Energy and money lists your battery and forecast first and your rates after, Compare plans is split into Compare with another plan and Try Amber without signing up, and the Installer tools each fold.
- Server updates now wait for Portainer to finish a slow image pull and swap the container, instead of reporting "the image hadn't changed" while the old server is still running.

## 0.6.28 (2026-12-21)

- The web Settings page now offers to send a short report when a plan can't be read from Energy Made Easy, so the problem can be fixed.

- Fixed: plans from some retailers failed to load with a "404" error. The server now falls back to the Energy Made Easy feed to find them.

- Amber simulation (web Settings): type the "Usage rate, 12 month avg" from your Amber quote and your region's average wholesale price is taken off to fill in the network and other charges. Amber's monthly fee is now "Membership per day", so the quoted figure can be entered as it is (an existing monthly fee is converted).

- Clearer help for the Amber simulation's network and other charges: an Amber quote's all-in "Usage rate" already includes the wholesale price, so take that off (about 9 to 10 cents in NSW) before entering it.
- Settings → Solcast now has a "Test Solcast" button (in the app and the web interface). It asks Solcast for your site with the key and site ID you typed, before you save, and tells you if the key or site ID is wrong. It uses one of the day's 10 free requests per site.
- Solcast problems are no longer hidden. When Solcast fails, the server now waits 3 hours before trying again (each try spends one of the day's 10 free requests), and the Forecast note keeps the last problem even after the day's requests run out. When a Solcast forecast was saved earlier, the note says it is still being used until requests reset at midnight UTC.

## 0.6.27 (2026-12-21)

- The app now offers the server and app updates in one pop-up with a tick box for each. The server still updates first, and the app follows once it is back and healthy. Help is updated to match.
- The Amber + smart battery column is now more careful: it only sells battery energy the evening won't need, only sells when the price beats what refilling would cost, and only charges from the grid up to what the hours ahead need after counting spare solar. In sunny weeks it should no longer cost more than the plain self-use battery.

## 0.6.26 (2026-12-21)

- Amber simulation with a battery no longer counts the times you really charged from the grid or sold to it. Both Amber columns now re-run your battery from scratch (plain self-use, and following Amber's prices), so the comparison isn't skewed by how your own plan runs the battery.

- Pick your own plan: "Pick my plan from Energy Made Easy" on the web Settings page, under Grid purchase rates and Solar feed-in tariff, fills in your purchase rates, feed-in tariff and daily supply charge from your retailer's published plan. You can still edit any of them before you save.

- Compare plans can now fill in another plan for you: on the web Settings page, under Energy and money → Compare plans, "Browse plans from Energy Made Easy" lists a retailer's published plans (for your postcode), and picking one fills in its usage rates, time-of-use blocks, feed-in tariff and daily supply charge. Plans SolarWatch can't fully price (seasonal or weekday-only rates, demand charges) are flagged so you can check them. The dashboard's Compare plans card then names that column after the retailer (like "COVAU plan") instead of "Other plan".

## 0.6.25 (2026-12-21)

- Amber simulation can now re-run your battery: with "Re-run my battery on Amber's prices" switched on in Settings → Energy and money → Compare plans, the web Compare plans card adds an Amber + smart battery column showing what a battery that follows Amber's prices would have saved. It's a rule-based estimate.

## 0.6.24 (2026-12-20)

- Try Amber without signing up: switch on "Also show Amber (simulated)" in Settings → Energy and money → Compare plans, pick your region, and the web Compare plans card adds an Amber column estimated from AEMO's free wholesale prices plus the network charges you enter. Compare plans can also show a single week ("Every week").

## 0.6.23 (2026-12-20)

- If you share usage data with the developer, it now also includes the hourly weather and solar forecast your server worked out and how close it was to what your panels made, to help build more accurate forecasts. Switch off Settings → Share with developer → Share usage data to stop it.

## 0.6.22 (2026-12-20)

- Sharing past history with the developer now uploads in the background without being slowed down. Server release matching app 0.6.22. The switch is now called "Include my history".

## 0.6.21 (2026-12-20)

- Fixes sending debug and usage data to the developer when sharing is switched on (larger uploads failed through some proxies). Server release matching app 0.6.21.

## 0.6.20 (2026-12-20)

- New **Share with developer** section in the web Settings: switch on usage data and/or debug data (each on its own), with a note on exactly what is shared. Debug data includes error reports, a way to send the last 15, 30 or 60 minutes of logs, and "Enable, replicate and send" to capture detailed logs while you reproduce a problem. You can preview what is sent and delete what was shared.

## 0.6.19 (2026-12-20)

- The web Settings page can now show and change Polling and Grid charging (it said "This needs the API key"). Changing them still needs the installer password. The dashboard's plan comparison and Grid charging status also work again.

## 0.6.18 (2026-12-20)

- New logo for the web dashboard, the home-screen icon and the Home Assistant add-on: a ring of yellow (solar) and blue (grid and battery) around a sun.
- Fixed the web Settings page staying on "Loading…" forever.

## 0.6.17 (2026-12-20)

- Grid charging now also works with a Huawei SUN2000 and LUNA2000 battery, and with a Tesla Powerwall. Both start off with their own dry run, and have not been tried on real hardware yet. For a Powerwall, sign in to Tesla again in Settings so SolarWatch may change its settings.

## 0.6.16 (2026-12-20)

- Grid charging now also works with a Sungrow SH hybrid read over Modbus TCP, as well as a GoodWe. Choose the inverter in the Installer's Grid charging section (app or web); changing it switches control off and starts a new dry run. A Sungrow has no timed slot, so the server starts and stops a forced charge, and sets the Sungrow's own maximum charge to the target meanwhile so it stops there even if the server goes away. It only starts when the Sungrow is in self-consumption mode, and `POST /api/v1/control` has new `brand` and `sungrowUnit` fields.

## 0.6.15 (2026-12-20)

- The Cars card on the Now tab (app and web dashboard) now says how long until the car is full while it's charging, from the average charging power over the last 30 minutes, or the current power in Fast mode. It needs the car's battery size under Battery and solar panels → Battery plan and car, or in Car charge estimate.

## 0.6.14 (2026-12-20)

- The web House now matches the app: one Grid card for buying and selling, Solar top right, Home and Battery at the bottom with the EV centred above them on a narrow screen. With a Zappi, the EV card shows its charge mode and the kWh added.
- The EV's share of the live power flows now takes solar first, then the battery, then the grid, matching the app's "Where it's going" card.

## 0.6.13 (2026-12-20)

- The live data now splits power to the EV (solar, battery and grid to the EV) from the rest of the house, matching the app's "Where it's going" card.

## 0.6.12 (2026-12-19)

- The web House's Solar card and the Solar tile now show the same "today" figure as the graphs. Before, they added up each inverter's own daily counter, so a SolarEdge read from its website was left out and the total came up short.

## 0.6.11 (2026-12-19)

- The Next days card on the web dashboard no longer shows the last day until its whole 24 hours are forecast, so it can't look like a tiny day. "Rest of today" is unchanged.
- New **Grid charging** part in the Installer section (app and web interface) for a GoodWe hybrid read over your home network. The server can charge the battery from the grid in the free windows the Battery plan picks, by putting one timed charging group on the inverter. It starts off; a 7-day dry run only logs what it would do; limits cap the battery level, the share of the inverter's power and the changes per day; it reads and lists the inverter's first four time slots (your TOU or Eco mode schedule), notices changes you make in SEMS+ and writes only to the first empty slot, never to one you use; every command is logged and **Stop** (also on the web dashboard) takes the window off at once. It switches itself off if the inverter's clock is wrong, a write isn't kept or something else changes the same group. There is a new `control_log` table (schema 6).

## 0.6.10 (2026-12-19)

- New **Polling** part in the Installer section (in the app and the web interface): set how often each source is read, and tap **Back to default** to return a source to its usual pace. It's behind the installer password, since reading a cloud service too often can get the account blocked.
- The web dashboard's power graph now matches the app: it shows EV charging and the battery's charge (Battery %, a dashed line on a 0–100% scale at the right, switched off until you tap it in the key), has Line, Column and Bar views, joins gaps between readings with a straight line, and remembers your choices in the browser. Every line uses the same colours as the app (grid is now grey, solar orange, battery green, EV purple, Battery % pink).
- The web House picture no longer has dotted lines joining the cards to the house, matching the app.

## 0.6.9 (2026-12-19)

- New option `SW_CF_ACCESS_WEB=false` lets the web dashboard through without Cloudflare Access (it keeps its own web password) while the API and the app still need the Access service token. Leave it out to keep Access on the dashboard as before.
- **Sign out** in the web dashboard now also signs you out of Cloudflare Access on that browser, when the dashboard is behind Access.
- The web Help now describes the ☰ menu that replaced the app's bottom tabs in portrait.
- The web dashboard logo, browser tab icon and home-screen icon now match the app icon: a sun over a solar panel on a dark background.

## 0.6.8 (2026-12-19)

- The web House view now only shows what you have: with no EV charger set up the car, the wall charger, and the EV card and line are left out, and with no battery the wall battery, its card and its line are too.

## 0.6.7 (2026-12-19)

- The server log now hides more secrets: the server's own settings (API key, secret key, web and installer passwords) when Portainer is read at Trace level, other cloud logins and keys such as Solcast's, keys inside web addresses, email addresses in login forms, and login codes in redirects.
- Fixed the server failing every request with "Something went wrong on the server: StackOverflowError" when its log was set to Trace and a response held a very long value (such as Cloudflare Access's certificates). If you hit this, set the log level back to Info in the app (Settings → App → Logging) until you update.
- The Solar card on the web House view shows what each inverter is making again (for example "GoodWe 2.1 · SolarEdge 3.4 kW") when you have more than one inverter. With a single inverter the card looks the same as before.
- SolarEdge live power from the website is now read every 15 seconds while the web dashboard, House view or app is open and showing (it was once a minute), and once a minute when nobody is looking (a hidden tab, or the phone or wall tablet's screen off) or for an hour after SolarEdge asks SolarWatch to slow down. Switch it off in Settings → SolarEdge → Live power from the website → Faster live power while watching. New setting `solarEdgeFastMode`.

## 0.6.6 (2026-12-19)

- New Compare plans card on the web dashboard: enter another plan's grid purchase rates (time blocks, daily limits and over-limit rates), solar feed-in tariff and daily supply charge in Settings → Energy and money → Compare plans, and it works out what each bill would have cost on it next to what you pay now, with arrows to step through past bills. It can also show a bill with no solar or battery, buying everything from the grid. Billing can follow your main settings or use its own cycle (Monthly, Quarterly or Every 4 weeks) and first day. New `/api/v1/history/compare` endpoint; new settings `comparePurchase`, `compareFeedIn`, `compareSupply`, `compareOwnBilling`, `compareBillingCycle` and `compareBillingStartDate`.
- You can now switch Solcast off in Settings (Use Solcast for the forecast) to go back to Open-Meteo, and on again, without losing your key. The server keeps both forecasts every day, so the Next days graphs and the accuracy check follow whichever you pick, and the accuracy line compares how far each has been off.

## 0.6.5 (2026-12-19)

- Fixed the web dashboard's House reading cards, which showed as bare text without their boxes in v0.6.4. Their styles now load from a stylesheet.

## 0.6.4 (2026-12-19)

- The web dashboard's This bill so far card leads with your net figure, green when you're ahead and red when you owe, with grid power, supply charges and exports earned underneath.
- New bill cycle setting in Settings → Energy and money → Grid purchase rates: Monthly, Quarterly or Every 4 weeks, plus the first day of any one of your bills. It replaces "Each bill starts on day"; existing settings keep working until you enter a date.
- The web House's reading cards are a little taller, so the detail line under each figure (such as "Exporting to the grid") is no longer clipped.
- The web House's battery card shows its charge as a big percentage under the icon, as well as the bar, so it can always be read.
- The web dashboard's House is now the photograph, the same as the app's: it opens by default (the "Preview the new house" button and the Time list are gone), and its time of day follows your location exactly: dawn from first light to sunrise, day until sunset, dusk until last light, then night. `/api/v1/live`'s `sky` gains `phase`.
- On the web graphs you can now tap a name in the key (Solar, Home, Grid, Battery, EV) to hide or show it, as in the app. The EV line and EV bars were already there.
- The Battery plan can now be told how careful to be and can plan your car. Under Settings → Energy and money → Battery and solar panels → Battery plan and car, set the safety margin and enter the car's battery size, the lowest charge you want, when you leave and the charger's power: the plan then says how to get the car there from spare solar and the free window, with any rest costed. The web dashboard shows how long the battery lasts under the house picture, and a new Home Assistant sensor, Car charge needed by departure, carries the kWh. `/api/v1/plan` gains `evLine` and `evNeededKWh`; new settings `planMarginPct`, `evCapacityKWh`, `evMinChargePct`, `evDepartureTime` and `evChargeKW`.
- New Battery plan: the server works out how long your battery lasts through the forecast, the paid imports to expect, and how much to top up from the grid in your free window to avoid paying. It's on the dashboard and in the app, the app gets a "Top up the battery" notification, and Home Assistant gets three sensors (Paid imports expected, Advised battery top-up, Battery lasts for). It only advises; nothing is controlled. New `/api/v1/plan` endpoint and a new `TOP_UP_ADVISED` alert.

## 0.6.3 (2026-12-18)

- The Help section now describes EV charging on the power and daily charts. (The web graphs already showed it.)
- In the web dashboard's new photographic house, the energy flow lines are now bolder with a dark edge, and each one has its own route into the inverter so they no longer run on top of each other.
- The new photographic house in the web dashboard now has a portrait picture on a narrow screen such as a phone held upright: a taller view of the same house with the reading cards over its top (Selling, Buying, Solar) and bottom (Home, Battery, EV), instead of a grid under the picture.

## 0.6.2 (2026-12-18)

- The web dashboard has a new photographic house, the same as the app's new "New house" view: press "Preview the new house" above the House. It follows your local sunrise and sunset (dawn, day, dusk and night, the moon in its real phase, the car's lights and the lamps coming on in the dark), shows each reading in its own bordered card and moves energy as glowing dots along the cables. On a narrow screen the cards sit in a grid under the picture. The usual house is still there.
- Panels can now be set per inverter: if some panels are on your primary inverter and others on a second one, give each panel group its inverter number and each inverter its own limit (Settings → Energy and money → Battery and solar panels). The solar forecast limits each inverter's panels by that inverter's own limit. New settings field `inverterLimits`, and `solarArrays` groups can end with the inverter number.
- New solar and home-use forecast. Every hour the server fetches the weather forecast from Open-Meteo and works out how much your panels should make over the next days, scaled to what they really make, next to what the home usually uses. The dashboard has a new Next days section and the app a Next days card; each evening's forecast for the next day is kept and checked against what happened. It needs your location and panels in Settings. New `/api/v1/forecast` endpoint.
- The forecast can now use Solcast for the solar numbers: add your free Solcast API key and rooftop site IDs under Settings → Energy and money → Solcast (optional). The server asks about every 6 hours per site, stays within the free 10 requests a day, and falls back to Open-Meteo if Solcast fails. Home use now also allows for hot and cold days once it has learned that temperature affects your use. `/api/v1/forecast` gains `solarSource`, `homeTempKWhPerDegree` and `solcast`.

## 0.6.1 (2026-12-13)

- The setup guide now explains trying the server on your home network first, with a plain http:// address and no Cloudflare. Pairs with the app fix that lets http:// addresses like http://192.168.1.10:8787 connect.

## 0.6.0 (2026-12-13)

- The server can now read power sensors you already have in Home Assistant, such as a hot water system, pool pump or smart plug, from your MQTT broker. Add them under Home Assistant (MQTT) → Read from Home Assistant in the app or the web Settings page. They show under Right now on the dashboard and on the app's Now tab, and the server keeps one reading a minute (new `/api/v1/history/extras` endpoint).
- New alerts: the server watches around the clock for grid power bought at a price above zero (for 5 minutes) and the home battery reaching its reserve. They show at the top of the dashboard's Right now, are in `/api/v1/live` as `alerts`, and the app sends them as phone notifications.
- Amber Electric customers: the server now fetches Amber's actual half-hour prices for the last 35 days and prices daily totals, the graphs' money figures and This bill so far with them instead of the rates in Settings. New `/api/v1/history/prices` endpoint, which the app uses to price its own Trends.

## 0.5.4 (2026-12-13)

- New This bill so far card on the dashboard: what grid power has cost since your bill started, the supply charges, what exports earned and your net, and how many days you paid nothing for grid power (and how many in a row). Set the day your bill starts in Settings → Energy and money → Grid purchase rates. New `/api/v1/history/goal` endpoint.
- New Settings card, Energy and money → Battery and solar panels: your battery's usable size, reserve and fastest charge, your panel groups (size, tilt and direction) and the inverter limit, kept in step with the app. With the battery's size set, the dashboard's Battery box shows how long the battery will last at the current rate, or how long until it's full. The panel details are for the solar forecast that's coming next.
- In landscape (a computer, a tablet or a phone on its side), the web dashboard now matches the app: the house fills the screen, scrolling down snaps to the graphs with the power chart filling the screen, then carries on through the rest of the page, and the links move into a ☰ menu at the top left.

## 0.5.3 (2026-12-13)

- Home Assistant now gets every SolarWatch sensor announced as soon as the server connects to MQTT, instead of some readings arriving a round before their sensor existed.
- Help explains the app's new landscape layout: the house full screen on the Now tab, with the tabs in a ☰ menu.

## 0.5.2 (2026-12-13)

- The connection QR code in the web interface is bigger and simpler for a wall console's front camera to read, and has a Dark code option (light squares on black) for when the camera picture looks washed out.

- Fixed the Home Assistant add-on failing to start after an update with `/data/options.json (Permission denied)`. The server now takes ownership of any file in its data folder that was written as root, including the add-on options Home Assistant rewrites on every update or save.

## 0.5.1 (2026-12-13)

- The Home Assistant install steps (docs, add-on documentation and Help) now match current Home Assistant, where add-ons are called apps: Settings > Apps > Install app > ⋮ > Repositories.
- Scheduled backups, in the Installer section of the app and the web interface: the server backs itself up every day, week or month, either everything (history and settings) or settings only, and keeps the newest few. Backups go to the data folder (`/data/server-backups`), your Google Drive (with a Google Cloud OAuth client of your own) or the file share. Off until you switch it on. Restoring a settings-only backup keeps the history already on the server. No stack changes are needed.
- Clouds in the web House view now drift below the Grid and Solar figures, so they no longer hide the numbers (most noticeable in dark mode).
- New Installer section, in the app (Settings → SolarWatch server → Installer) and the web interface (Settings → Installer), unlocked with a separate installer password set as `SW_INSTALLER_PASSWORD` (or Installer password in the Home Assistant add-on). Full server backups and restores, the file share, loading an app backup and a new Reset server live there. Without the password set, they're off. An in-app server update adds the new line to the stack.
- A phone or tablet added to a server that's already set up now always takes the server's settings, so it can't overwrite them.
- Replacing every setting through the API (`PUT /api/v1/settings`, loading an app backup, importing with `settings=true`), exporting with `secrets=true` and deleting a settings backup now need the installer password too.
- The web interface's Help now matches the app's: topics are in folding sections (Set up devices, with Hybrid inverters, Inverters, EV chargers and Cars inside it, then Using the SolarWatch app, Using the SolarWatch server and When something is wrong), each in alphabetical order, and search finds topics by brand, model, kind of device or any other word.
- Connect the Android app without typing: the web interface's Settings > Server > Share connection with an app shows a QR code with the server's address, API key and (if you enter them) Cloudflare Access details. Tap Scan QR code in the app to use it. It asks for the web password again and hides the code after two minutes.

## 0.5.0 (2026-12-13)

- The web interface now has a Settings page with the same settings as the app, so you can set up and run SolarWatch from any browser, including an iPhone, without the Android app. Passwords and keys are never shown in the browser. Set `SW_WEB_READ_ONLY=true` to keep the web interface to reading only.
- The web interface can be added to the home screen of an iPhone, iPad or Android phone (Safari: Share > Add to Home Screen; Chrome: Install) and opens like an app.
- Settings changed on the web or on one device now reach every connected app within seconds, so several phones, tablets or a wall console can share one server.
- The Tesla account (Fleet API) sign-in can now be done through the server, from the web Settings page.
- New: full server backups for moving to a new machine. In the app, Settings > SolarWatch server > Back up and restore > Back up server saves the whole database, settings and stored passwords in one passphrase-encrypted file, on your phone or a Windows/NAS file share. Restore server loads it on a new Portainer stack or the Home Assistant add-on (and back again), even if the new server has a different secret key; the server restarts by itself to finish.

## 0.4.10 (2026-12-13)

- The server can run as a Home Assistant add-on: add `https://github.com/bwrk85/SolarWatch-server-releases` under Settings > Add-ons > Add-on Store > Repositories in Home Assistant and install SolarWatch server. The dashboard opens from Home Assistant's sidebar, Home Assistant keeps it up to date and backs it up, and it uses Home Assistant's MQTT broker by itself.
- New: Home Assistant sensors over MQTT. Switch it on in the app (Settings > SolarWatch server > Home Assistant (MQTT)) and a SolarWatch device appears in Home Assistant with solar, home, grid, battery and EV figures, and kWh totals ready for the Energy dashboard. Off unless you switch it on.
- The server image now also runs on 64-bit ARM, such as a Raspberry Pi 4 or 5 with a 64-bit OS. It's the same image name: Docker picks the right version for your computer, so existing setups don't change.

## 0.4.9 (2026-12-13)

- Old server images no longer pile up in Portainer after updates. Once the server is healthy it removes every old, untagged SolarWatch server image that no container uses, including the ones left by earlier updates, each time it starts. You can turn this off in the app under Settings → App updates → SolarWatch server.
- Clearer Help on the web page, matching the app's, and setup guide fixes: the Settings paths match the app's screens.

## 0.4.8 (2026-12-12)

- The web House view now shows the weather from the forecast for your home (clouds, overcast, rain, snow with snow on the roofs, fog and storms), and the moon shows its real shape each night, lit from the correct side for your hemisphere. It uses Open-Meteo, a free weather service with no key, so the server needs internet access for it.

## 0.4.7 (2026-12-12)

- The web Help no longer mentions GitHub tokens for app updates: the release pages are public, so there's nothing to set up.

## 0.4.6 (2026-12-12)

- The web Help now explains that the app asks before updating the server (Update now, Later or Skip) instead of updating it automatically.

## 0.4.5 (2026-12-12)

- The web interface now shows the app's animated House view, with the figures and the flowing dots updating live every 10 seconds. The sky follows sunrise and sunset at the location saved in the app.
- Web graphs can show a day, 3 days, a week or a month, with power curves, hourly or daily energy bars, totals and a day-by-day table.
- New EV charging section on the web: each charger's power, plug status and session energy, the car's charge level, and how much was charged each day.
- Download your history as a CSV file from the web interface, every minute, 5 minutes, hourly, daily or monthly.
- All of the app's Help topics are on the web interface's new Help page, with a search box.

## 0.4.4 (2026-12-12)

- Fixed signing in to the web interface: pressing Sign in just showed the sign-in page again. The browser's sign-in was wrongly taken for one from another site.

## 0.4.3 (2026-12-12)

- New web interface: open the server's address in a browser, sign in with a password, and see live power, each day's power curve and totals, the last 30 days and how each source is doing. It's off until you set `SW_WEB_PASSWORD`, and it can only read: settings, logs, backups and updates still need the app's API key. The setup guide explains how to let your browser through Cloudflare Access while the app keeps using its service token.

## 0.4.2 (2026-12-12)

- Fixed GoodWe inverters on Modbus TCP port 502 never answering the server: each request now goes out in one piece, which GoodWe's Wi-Fi/LAN dongles need. Local SolarEdge and other Modbus TCP readers benefit too.

- Clearer log messages when an inverter on your home network doesn't answer: they now say whether nothing was at the address or the inverter took the connection but Modbus TCP is switched off. The setup guide has a new section on checking the server can reach a device, including Docker network clashes.

## 0.4.1 (2026-12-12)

- The setup guide no longer assumes a particular NAS. It now covers installing Docker and Portainer on Linux or Windows, and the compose file has a fixed data folder and port to edit directly instead of the SW_DATA_PATH and SW_HOST_PORT variables. Existing stacks keep working as they are.
- The server image is now public (ghcr.io/bwrk85/solarwatch-server), so Portainer can pull it without a GitHub token. The compose file, setup guide and release notes are published at github.com/bwrk85/SolarWatch-server-releases.
- A new server starts with every system switched off, and with no feed-in tariff until you enter yours.

## 0.4.0 (2026-12-12)

- In-app updates can now add what a new version needs to your Portainer stack, such as new environment variables, ports or volumes. The new lines go into the compose file next to yours; nothing of yours is changed or removed, and clashes (like a port that's already taken) are shown in the app instead of applied. The compose file and variables are backed up to `compose-backups` in the data folder first.
- The server keeps logs in the data folder (logs/server.log, and logs/app.log for the app's activity) that roll over daily, are compressed, and are capped at 14 days and 100 MB each. Choose how much it logs in the app (Settings → SolarWatch server → Logs) or with SW_LOG_LEVEL; Detailed logs every call to your devices and cloud accounts with its result and time. Passwords and keys are hidden.

## 0.3.0 (not released)

- No release was made as 0.3.0. The version number moved up from 0.0.7 so that the server and the app both become 0.4.0 together.

## 0.0.7 (2026-12-12)

- After updating itself through Portainer, the server removes the old image from the NAS once the new container's health check passes, so old versions don't pile up.
- The update status now includes the container's health as Portainer reports it, so the app can wait until the new server is healthy before it installs its own update.
- The car charge estimate takes efficiency as kWh per 100 km, or miles per kWh if you choose miles in the app. Settings saved earlier are converted automatically.

## 0.0.6 (2026-12-12)

- Reads Amber Electric live and forecast prices for the app.

- Works out the car charge estimate from EV charging, so it keeps counting while the phone is away.

- Reads a Powerwall 3 and Tesla cars through Tesla's Fleet API, and can host the Tesla developer app's public key at /.well-known.
- The server can read Ohme, Easee and Wallbox chargers through their cloud accounts.

- EV chargers that speak OCPP 1.6J can connect to the server on port 9000 (`SW_OCPP_PORT`) and show up as a charger.

- The server can read a Fronius Wattpilot EV charger on your network.

- Reads Alpha ESS through AlphaCloud's Open API, using the app's new Alpha ESS settings.
- Reads SMA inverters over SMA Modbus, using the app's new SMA settings.
- Reads Huawei SUN2000 / LUNA2000 over Modbus TCP, using the app's new Huawei settings.
- Reads Deye and Sunsynk hybrids through their Solarman logger (port 8899), using the app's new Deye / Sunsynk settings.
- Reads an Enphase IQ Gateway (Envoy), using the app's new Enphase settings.
- Reads Sigen DC and AC EV chargers, using the app's new Sigen EV charger settings.
- FoxESS can be read on home Wi-Fi (Modbus on the inverter's LAN port) instead of FoxESS Cloud, using the app's new FoxESS address setting.
- Sungrow SG string inverters can now be read, using the app's new "It's an SG string inverter" setting.
- Reads a GoodWe straight from its dongle on your home network every 10 seconds when the app's GoodWe setting is "Home Wi-Fi", with SEMS+ as a fallback if you chose that too. The server's container needs to reach the inverter on UDP port 8899 (or TCP 502).
- Reads a SolarEdge's grid meter and StorEdge battery over Modbus when "Also read the grid meter and battery" is switched on in the app, so a SolarEdge can be the primary inverter.
- Reads a Tesla Wall Connector Gen 3 on your home network when it's switched on in the app: charging power, plug status and session energy, every 10 seconds.
- Reads Fronius inverters (Primo, Symo, GEN24) through their Solar API on your home network when Fronius is switched on in the app: solar, the Smart Meter and a GEN24 battery.

## 0.0.5 (2026-12-11)

- The server can now be updated from the app (Settings → App updates). The server asks Portainer on your home network to pull the new image and redeploy its stack, so Portainer doesn't need to be on the internet. Set up the Portainer address and access token from the app; they're stored encrypted. See "Updating" in docs/DEPLOY.md.

## 0.0.4 (2026-12-11)

- Home use is no longer recorded as 0 W when the sources were read at different moments. The server uses the inverter's own grid meter when the Zappi reading doesn't add up, and leaves home use blank if nothing does.
- When the readings don't add up, the server reads the mySolarEdge website again straight away instead of waiting for its next minute (at most once every two minutes).

- The compose file now shows the health check and an optional autoheal label, and the deploy guide explains how the health check works and how to restart the container automatically when it's unhealthy.

## 0.0.3 (2026-12-11)

- The app can now save its settings backups on the server. They're kept as files in the `backups` folder inside the data folder, so you can reach them from the NAS file share.

## 0.0.2 (2026-12-11)

- The live endpoint now also sends the exact readings in the app's own format, which the app's new "Use SolarWatch server" mode needs. Update the server before switching it on in the app.

## 0.0.1 (2026-12-11)

- First version of the SolarWatch server: it polls GoodWe SEMS+, SolarEdge (local Modbus, website and cloud), the Zappi, FoxESS, Sungrow, Tesla Powerwall and Sigenergy around the clock, exactly as the app does, and keeps the history even when your phone is off.
- Stores a reading every 10 seconds (kept for two weeks), one a minute (kept for good), and 5-minute, hourly and daily totals with your feed-in and purchase tariffs worked out.
- Fills gaps from the Zappi's and SolarEdge website's own history, like the app.
- An API for live data, history, settings, and export and import of everything. Settings can be loaded straight from the app's settings backup file.
- Every request needs your API key, and Cloudflare Access tokens can be checked too. Stored passwords and tokens are encrypted with a key that lives only in the container's settings.
- Runs as one Docker container with a compose file for Portainer; see docs/DEPLOY.md.

## 0.0.0 (2026-12-11)

- Project set up.
