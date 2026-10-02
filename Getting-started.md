🇫🇷 [Version française](Premiers-pas)

# Getting started

Five minutes to go from a fresh install to your first pass: set your station, pick your satellites, and read the pass list.

<p>
<img src="images/en-33-settings.webp" width="270" alt="Settings"> <img src="images/en-34-satellites.webp" width="270" alt="Satellite list"> <img src="images/en-01-passes.webp" width="270" alt="Pass list">
</p>

*Settings · choosing satellites · the pass list*

## 1. Set your station

Open **Settings** (gear icon, top right) › **Station / QTH**.

1. Choose how SatMe knows where you are:
   - **GPS position**: the phone's location, followed live (handy portable).
   - **Manual (Maidenhead locator)**: type your locator (4 or 6 characters, e.g. `JN18FT`), search for a city, or tap a point on the map.
2. Type your **Callsign**. It is used by the logbook, ADIF export, QRV photo and the APRS frames you send — never sent anywhere by itself.

Your locator is always shown under the app title; tap it to open the [grid square page](Grid-squares-and-skeds).

## 2. Choose your satellites

Open **Settings** › **Satellites** tab.

1. Search by name or NORAD number in **Name or NORAD catnum…**
2. Tap the **☆** to follow a satellite (★ = followed). The counter shows how many you follow.
3. **Active today** keeps only the satellites AMSAT operators reported as heard today.

Satellites whose every transmitter is dead are hidden from the list unless you follow them; a button at the bottom of the list shows them.

## 3. Read the pass list

The home screen lists **48 h of passes** of your followed satellites, computed on the phone.

| On a pass card | Meaning |
|---|---|
| Polar mini-plot | the track across your sky (AOS ● → LOS ○) |
| `T-1:02:50` | countdown to AOS; **LIVE** during the pass |
| `→ 21:08:57 · 831s · el 70° · Az 320°→135°` | LOS time, duration, max elevation, azimuths |
| 👁 | visual pass: the satellite is sunlit while your sky is dark |
| 🔔 | be notified before this pass |

The big card at the top shows the **next pass** (or the **current pass**, with its LOS countdown). Tap any pass to open the [pass page](Passes-and-tracking).

## 4. A few settings worth a look

| Setting (Settings ›) | What it changes |
|---|---|
| **Time & elevation** › Minimum elevation | hides passes lower than this (0° = all, even grazing ones) |
| **Time & elevation** › UTC time | all times in UTC instead of local |
| **Notifications** › Notify passes | alert 5/10/15 min before AOS, for all passes or only *Targeted passes* |
| **Orbital sources** | where elements come from — see [Orbital elements](Orbital-elements) |
| **Appearance & language** | theme, language (French / English) |

## Tips

- The **Refresh** button (circular arrow) downloads fresh orbital elements at once.
- The **Timeline** button shows the next hours of all your satellites at a glance — see [Passes and tracking](Passes-and-tracking#timeline).
- **⋮ › Filter by dates** plans a portable weekend; **⋮ › Selection for export** prints passes as PDF sheets.

→ Next: [Passes and tracking](Passes-and-tracking)
