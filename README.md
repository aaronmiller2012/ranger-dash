# Ranger Dash

Android dashboard for a 1995 Ford Ranger (OBD-II, J1850 PWM) through an ELM327-compatible adapter. Read-only.

**Download:** open the [latest release](../../releases/latest) on the phone and tap `RangerDash-1.5.1-rc1-debug.apk`. Android will ask to allow installs from your browser the first time. It installs over earlier versions and keeps your settings and fuel history: don't uninstall first.

**1.5.1-rc1** fixes 1.5.0's polling slowdowns (readings going "outdated" after a swipe on a slow link, and the economy readout blanking when swiping back and forth) and two smaller bugs. It has not been tried on a truck or a phone yet: it was tested offline, with recorded reply timings from a real truck and the app's built-in demo truck.

Since 1.3.0, the app has also gained:

- An **Engine health** page: observations in five sections (fuel system, operating conditions, oxygen sensors, electrical, emissions and diagnostics). No overall score, and it never says a part has failed.
- **Repair steps** under each trouble code ("How to fix it", only while parked).
- A soft **shift chime** with a mute button, and a shift light set per engine.
- A **fuel-left estimate** for a truck whose fuel gauge doesn't work, with a ± range and a confidence level.
- **Connection health** on Setup, a remembered profile of what each truck and adapter can do, and **Share Diagnostics** (a report, JSON and CSV; no Bluetooth address or VIN).
- Faster readings over Bluetooth, and support for ELM327 v1.5 clones that echo the baud probe.

Request pacing is unchanged: 120 ms between requests, and 100 ms after each reply over Bluetooth.

![Drive page](screenshot-s22-shift.png)
