🇫🇷 [Version française](Accueil)

<p align="center"><img src="images/icon.png" width="96" alt="SatMe"></p>

# SatMe documentation

SatMe is an Android app for radio amateurs working satellites: pass predictions, antenna aiming, Doppler-corrected rig control, recording, SSTV, APRS and logging — computed on the phone, with no account and no ads. Free software (GPL), made by F4IOZ.

<p align="center">
<img src="images/en-01-passes.webp" width="200" alt="Passes">
<img src="images/en-02-pass.webp" width="200" alt="Pass page">
<img src="images/en-17-sstv-auto.webp" width="200" alt="Automatic SSTV">
<img src="images/en-19-aprs-map.webp" width="200" alt="APRS map">
</p>

## One station, three SatMe

<p align="center"><img src="images/satme-ensemble-en.svg" width="100%" alt="The three SatMe: the phone, SatMe-PC and SatMe-Node at the mast; the phone joins the PC with a QR code; the same engine everywhere"></p>

**SatMe** in your pocket, **[SatMe-PC](SatMe-PC)** for the whole station in a browser (Linux, Windows, Raspberry Pi), **[SatMe-Node](Install-SatMe-Node)** on a Raspberry Pi at the mast for QO-100 DATV. The same engine everywhere; the phone hands its passes to the PC by scanning a QR code. New: the **automatic mode** follows and records every pass of the satellites you choose, rig and rotator included — on the PC as on the phone.

**New on SatMe-PC (October 2026)**: a **new page** (workspaces rail, header strip, Ctrl+K palette, built-in manual on F1, the « Son » chip); the **Montage**, the station drawn as it is wired and lit live, edited by drag and drop; an **SDR receiver** with memories in folders, scanning, sound cleaning, CTCSS, I/Q « back in time », a test generator and measurements; the **IC-9700 over the network** (CAT and receive audio, AF or IF); the **QO-100 cockpit** with up to four decoders at once, PSK31, RTTY and the beacon's telemetry; **DATV** in DVB-S2 and DVB-S; **telemetry** (9600 bit/s packets, SSDV, FUNcube); **ADS-B**, **AIS** and **space weather** on an offline map; a **pass report**; rigctld, the USB knob, spoken announcements, remote access behind a password. Since then: **SSTV campaigns on auto-pilot** (an ARISS series entered in the Agenda, or read from its flyer; receive only), the **rotator's whole-pass plan** (180° flip, hidden zones, drawn on the sky), and **QO-100 through a drifting LNB** (beacon calibration that follows, beacon lock, FT8 tolerating drift — a GPSDO-referenced LNB remains the real fix). Then: the **SatMe-Node** page, DATV **Émis | Reçu** and the wide band set against one's own reception, the **IC-9700 transmitting** from the page, **upcoming activities** read online and their alerts, the **SSTV gallery by slide** (marks, the series' timetable, correction, fusion, QSL, ARISS award pack), the **sheet** and its **event report** (web or PDF), **several plans** in the Montage, the **rotator calibration assistant**. Next: [Orbites](SatMe-PC-Orbits) and its full-screen board (Vitrine for a club stand), satellite cards with real photos, the Journal as a small video editor (16:9 or 9:16), the modules, [antenna polarisation](SatMe-PC-Polarisation) with an ESP32 box, [QO-100 narrow-band transmitting](SatMe-PC-QO-100#transmitting-on-qo-100) and a [demonstration](SatMe-PC-Demo) to install on a VM or a Raspberry Pi. Then **[FT8 / FT4 transmit](SatMe-PC-FT8-FT4)** through the IC-9700, never unattended; the **Sked on the globe** and its 16:9 or 9:16 video; the **view from the satellite** and the **ISS live** in Orbites; the **[awards](SatMe-PC-Awards)** to claim; the **one-click auto-pilot** on an SSTV activity; a **DATV pointing** screen, spoken translation and free slots when transmitting; the **satellite scale** over the SDR waterfall and the **converter table**. Lately: **[web publishing](SatMe-PC-Web-publishing)** to your own site (an optional module, off by default); **[SSDV](SatMe-PC-SSDV)** from SO-127 in USB, IO-86 and the Geoscan satellites; a Journal whose video follows the preview, with **sped-up sound** and a **closing summary**; **Autre fréquence…**; Windows data kept safe; the **[manual as a PDF](SatMe-PC#the-pdf-manual)** ([Release notes](Release-notes)). → **[SatMe-PC guide](SatMe-PC)**: every function and where to click, chapter by chapter.

<p align="center">
<img src="images/pc-espaces-palette.png" width="49%" alt="SatMe-PC: the workspaces rail, the header strip, the status bar and the Ctrl+K palette">
<img src="images/pc-montage.png" width="49%" alt="Montage of a QO-100 station, lit as a simulated transmission, SatMe's functions on the right">
</p>
<p align="center">
<img src="images/pc-sdr.png" width="49%" alt="SDR tab with the test generator: spectrum, magnifier and waterfall">
<img src="images/pc-datv.webp" width="49%" alt="SatMe-PC, DATV: an indoor test at 23 cm, ADALM-PLUTO transmitting and bladeRF 2.0 receiving with SatMe's DVB-S2 demodulator">
</p>

**New here? [Why SatMe](Why-SatMe)** — a real ISS pass, its pictures, its sound, and what SatMe does on the air.

## Start here

1. [Installation](Installation) — Google Play, permissions, first launch
2. [Getting started](Getting-started) — your station, orbital sources, the satellites you follow

## Using SatMe

| | |
|---|---|
| 🛰 [Passes and tracking](Passes-and-tracking) | Predictions, pass page, compass, rotator, world map, timeline, notifications |
| 📡 [Orbital elements](Orbital-elements) | AMSAT, CelesTrak, SatNOGS, the SatMe GP server, AMSAT names and status |
| 📻 [Rig control (CAT)](Rig-control-CAT) | IC-9700, TS-2000, TH-D72, FT-817 / IC-705, SDR dongle, Doppler, test bench |
| 🎙 [Audio recording](Audio-recording) | Microphone, Bluetooth, the rig's USB sound card, wiring |
| 🖼 [SSTV](SSTV) | Live decoding, re-decoding, automatic SSTV (ISS or a favourite), the sheet — on the PC too |
| 🌦 [METEOR pictures](METEOR) | Weather pictures from METEOR-M2-3 / M2-4 with an RTL-SDR dongle: live, automatic, from a recording |
| 🎞 [Pass journal](Pass-journal) | Every pass followed: sky or map, replay with its sound, video and GIF — on the PC too |
| 📍 [APRS](APRS) | ISS and terrestrial, KISS radios, FT3D, map, messages, trophies |
| 📒 [Logbook](Logbook) | Contacts, ADIF, Wavelog / Cloudlog, the PC desk |
| 🗺 [Locators and skeds](Grid-squares-and-skeds) | Maidenhead map, POTA, hams.at, mutual sked |
| 🌍 [QO-100](QO-100) | The geostationary narrowband transponder |
| 💻 [SatMe-PC](SatMe-PC) | The whole station in a browser: log with the station live, skeds, QO-100 cockpit, DATV reception and transmission, SSTV, FT8 / FT4 (receive and transmit), telemetry, voice to text, SDR (RTL-SDR, ADALM-PLUTO, bladeRF, IC-9700 IF), the station's Montage, ADS-B, AIS, space weather, METEOR, the phone joined by QR code — [install on Linux](Install-SatMe-PC), [SatMe-Node on a Raspberry Pi](Install-SatMe-Node) |
| 🧩 [Extensions](Extensions) | FT8 / FT4, radiosondes, RTL-SDR dongle |

## Reference

- [What's new, version by version](Release-notes) — current version: **20.82**
- [SatMe GP server](SatMe-GP-server) — the element relay SatMe uses, and how to host your own
- [FAQ and troubleshooting](FAQ)
- [Privacy](Privacy)

Features marked **beta** work but are still young; some radios are marked *not yet tried on the real hardware*. Reports are welcome in the [issues](https://github.com/f4ioz/SatMe/issues).

73 de F4IOZ
