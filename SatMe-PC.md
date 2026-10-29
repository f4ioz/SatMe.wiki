🇫🇷 [Version française](SatMe-PC-fr)

# SatMe-PC guide — the station in a browser

*October 2026. The Android app stays the reference; the PC does what it does, and what is made on the PC comes to the phone too.*

SatMe runs on a PC (Linux, Windows, Raspberry Pi) and is driven from a browser. Its core is **the same code as on the phone**: Doppler loop, rotator tracking, pass journal, SSTV, METEOR, APRS, FT8, QO-100, DATV and the log all come from the shared `:moteur` module. **This guide says what each function does and where to click.** It also exists as a single [PDF manual](#the-pdf-manual), and inside SatMe-PC itself (key **F1**).

<p align="center"><img src="images/satme-ensemble-en.svg" width="100%" alt="The three SatMe: the phone, SatMe-PC and SatMe-Node at the foot of the mast; the phone joins the PC with a QR code; the same engine everywhere"></p>

<p align="center"><img src="images/pc-station.webp" width="100%" alt="SatMe-PC, Suivi tab: the next passes, FO-29 followed on the sky, the AMSAT box, the Doppler-corrected frequencies, the rig and the rotator with their green tick"></p>

## The chapters

| | Chapter | What you will find there |
|---|---|---|
| 1 | [Getting around](SatMe-PC-Getting-around) | starting SatMe-PC and its options, **the quick setup, « Quoi de neuf », the new version badge**, the page (rail, header, status bar), the decoders' sound, Ctrl+K, the F1 manual **and its PDF**, the shortcuts, the page on another machine |
| 2 | [Passes, tracking and agenda](SatMe-PC-Passes-and-Agenda) | Suivi, Doppler, **every transmitter and « Autre fréquence… »**, the rotator's plan, horizon, recording, automatic mode, **SSTV campaigns on auto-pilot**, **upcoming activities and their alerts** (one-click **Activer l'auto-pilote**), timeline, **skeds on the map or the globe and their video**, locators |
| 3 | [Logbook, journal, phone](SatMe-PC-Logbook-and-Journal) | the logbook and the station live, Wavelog, the phone by QR code, the pass journal, **the FT4 / FT8 decodes on the replay**, **the globe view**, **sessions of several passes** and their video, **the paces, sped-up sound and the closing summary**, video and **the video's SSTV picture**, pass report |
| 4 | [The QO-100 cockpit](SatMe-PC-QO-100) | the narrow band in four gestures, multiple decoders, PSK31 / RTTY, beacon, a drifting LNB, **transmitting in SSB, CW and FT8** (Pluto direct or IC-9700 + up-converter), aligning a transponder |
| 5 | [DATV](SatMe-PC-DATV) | MiniTiouner, Pluto, bladeRF, **SatMe-Node**; **the ground station's wide band and my reception**, my spectrum; **pointing**, quality and history, level, beacon calibration; subtitles, **spoken translation**, summary; DVB-S2 / DVB-S transmission, **free slots**, encoder test, ramp, **Émis \| Reçu** (sent \| received), indoor test |
| 6 | [SSTV](SatMe-PC-SSTV) | reception, **the satellite followed inset** and **live quality**, **gallery by slide**, ratings, badges (**series 33 and 34**), the series' schedule, **correction, re-decoding, merging**, **QSL**, **ARISS pack**, retention, missing-slide alerts, transmission, test card |
| 7 | [The SSTV sheet](SatMe-PC-SSTV-sheet) | templates, **event**, **fill by slide**, **each box's version**, **stylish sheet** (ISS poster, titles, fonts, effects, frames), background and patches, `.satme-planche` template, **the event report (web and PDF)** |
| 8 | [Digital modes](SatMe-PC-Digital-modes) | FT8 / FT4 receiving, APRS, telemetry (packets, **SSDV in USB**, SSDV pictures, FUNcube), voice to text and translation, METEOR, radiosondes |
| 9 | [The SDR receiver](SatMe-PC-SDR) | RTL-SDR, ADALM-PLUTO, bladeRF, the IC-9700's IF; **the satellite scale** over the waterfall, memories, scanning, sound cleaning, I/Q, test generator, measurements |
| 10 | [Map, aircraft, ships, space weather](SatMe-PC-Map-and-space-weather) | the map without the internet, ADS-B and aircraft scatter, AIS, Kp and aurora |
| 11 | [The Montage](SatMe-PC-Montage) | the station drawn and lit up live, **several plans**, **the plan of what is running**, the detected chain, the profiles |
| 12 | [Réglages](SatMe-PC-Settings) | rig (CAT, **IC-9700 over the network and transmitting**), **converters and transverters**, **calibrating the SDR dongle**, **rotator and its calibration assistant**, orbital elements, interfaces (**the knob on Windows and relayed**), announcements, **modules** (with **Publication web**, off by default), online services, **start-up (network, port, data folder, updates)**, remote access and HTTPS, backup and **deployment to another PC**, hardware safety |
| 13 | [Orbits, the Earth in 3D](SatMe-PC-Orbits) | **the 3D globe** and its six looks, details, cities and capitals, relief, the log's contacts, landmarks, tracks; the **2D map**; **a pass live or played fast**, the **view from the satellite**; **📺 the ISS live**; the **full-screen board** (Vitrine, Pédagogique…); the Suivi tab's globe |
| 14 | [Antenna polarisation](SatMe-PC-Polarisation) | the **ESP32 box** and the WiMo switch, V / H / right / left from Suivi, the profile at AOS, **probing H / V** and what it learns, the transmit lock |
| 15 | [The demonstration](SatMe-PC-Demo) | `satme --demo`, a made-up station (QF4DMO), **installing it on a VM or a Raspberry Pi**, making it new again |
| 16 | [FT8 / FT4 transmit](SatMe-PC-FT8-FT4) | the **Émission FT8/FT4** card through the IC-9700, terrestrial or through a transponder, **USB-D** set by itself, **the rule: never unattended**, the **first on-air test** step by step |
| 17 | [Awards](SatMe-PC-Awards) | **Agenda › Diplômes**: ARISS SSTV, AMSAT, VUCC, DXCC, WAS…, matched with the gallery and the log, alerts, **the request prepared** (nothing is sent) |
| 18 | [Web publishing](SatMe-PC-Web-publishing) | **pushing to your own site** (or a folder): a module off by default, **Tester**, *Sur clic / Automatique / Jamais*, **API v1** and its PHP and Python receivers, **live data** (auto-pilot, QO-100 spectrum, DATV picture, station, FT8/FT4, favourites, awards) |
| 19 | [SSDV](SatMe-PC-SSDV) | **SO-127 in USB** (USB-D, Capturer les bits, Relire), **IO-86** through AFSK 1200, the **Geoscan** satellites, pictures over several passes, in the SSTV tab, **SSDV campaigns** for the auto-pilot |

Install: [on Linux](Install-SatMe-PC) · [on Windows](https://github.com/f4ioz/SatMe/blob/main/docs/installer-satme-pc-windows.md) (your data kept safe: [see here](Install-SatMe-PC#on-windows-your-data-kept-safe)) · [SatMe-Node on a Raspberry Pi](Install-SatMe-Node). What's new: [Release notes](Release-notes).

## The tabs at a glance

| Workspace (key) | Tab | What it does | Chapter |
|---|---|---|---|
| Ciel (1) | **Suivi** | the passes of the next 24 h, the followed satellite on the sky or the map, the AMSAT box, the Doppler, the rig and the rotator | [2](SatMe-PC-Passes-and-Agenda#suivi-the-passes-and-the-followed-satellite) |
| | **Agenda** | appointments and automatic mode · SSTV · auto-pilot · Activités à venir (upcoming activities) · Diplômes (awards) | [2](SatMe-PC-Passes-and-Agenda#the-agenda-and-the-automatic-mode) |
| | **Frise** · **Sked** · **Locators** | the passes on a timeline; the common windows with another station; the locators worked | [2](SatMe-PC-Passes-and-Agenda#frise-sked-and-locators) |
| | **Carte** · **Avions** · **Navires** · **Météo spatiale** | the shared map; ADS-B; AIS; Kp, solar flux, aurora | [10](SatMe-PC-Map-and-space-weather) |
| | **Orbites** | the Earth in 3D and the satellites on their orbits, the 2D map, a pass animated, the view from the satellite, the ISS live, the full-screen board | [13](SatMe-PC-Orbits) |
| | **METEOR** · **Sondes** | LRPT pictures; radiosondes | [8](SatMe-PC-Digital-modes#meteor) |
| QO-100 (2) | **QO-100** | the narrow band cockpit | [4](SatMe-PC-QO-100) |
| DATV (3) | **DATV** | reception, transmission, quality, subtitles | [5](SatMe-PC-DATV) |
| Modes (4) | **SSTV** | reception, transmission, test card, pictures, settings | [6](SatMe-PC-SSTV) |
| | **APRS** · **FT8/FT4** · **Télémesure** | APRS and KISS radio; FT8 / FT4 receive and transmit; packets, SSDV in USB, SSDV pictures, FUNcube | [8](SatMe-PC-Digital-modes) · [16](SatMe-PC-FT8-FT4) · [19](SatMe-PC-SSDV) |
| Carnet (5) | **Carnet** · **Journal** | the logbook; the passes replayed | [3](SatMe-PC-Logbook-and-Journal) |
| | **Planche** | the SSTV sheet and the event report | [7](SatMe-PC-SSTV-sheet) |
| Station (6) | **Montage** | the station chain | [11](SatMe-PC-Montage) |
| | **SDR** · **Son** | the SDR receiver; the sound card and recording | [9](SatMe-PC-SDR) · [1](SatMe-PC-Getting-around#the-decoders-sound--son-) |
| | **SatMe-Node** | the Raspberry Pi by the antenna: health, boards, services | [5](SatMe-PC-DATV#satme-node-its-sdr-its-transmitter-its-health) |
| | **Réglages** | the whole station, by category | [12](SatMe-PC-Settings) |

## First steps in five minutes

1. Start SatMe-PC and open **http://localhost:8090/** ([Getting around](SatMe-PC-Getting-around#starting-satme-pc)).
2. The **quick setup** opens at the first start: callsign, locator, minimum elevation, time, language, network (otherwise **Réglages › Ma station**, **Enregistrer**, save); **Réglages › Satellites**: check that the orbital elements are up to date.
3. **Suivi**: click a pass in the list — the satellite is followed, its Doppler computed.
4. **Réglages › Poste et rotor**: choose the rig and its port (or *IC-9700 simulé* to begin with), **Connecter**; the rotator likewise (*Rotor simulé*), **Suivre le satellite** (follow the satellite).
5. The header's **Son** chip: choose the rig's sound card; tick the decoders (SSTV, APRS…). **⚡ Préparer le passage** (prepare the pass; key **P**) before AOS.

## Safety, in two lines

**Nothing transmits without a confirmed click** (DATV, SSTV, the IC-9700's PTT; FT8 / FT4 never unattended), under rules written in the code; **Esc** or the **TX** light stops everything. **Nothing goes out to the internet without a ticked box** ([web publishing](SatMe-PC-Web-publishing) to your site is a module off by default; only the look for a new version, one question to GitHub a day, is ticked by default; nothing is installed by itself). The details: [Hardware safety](SatMe-PC-Settings#hardware-safety).

## The PDF manual

The SatMe-PC guide also comes **laid out for printing** (cover, contents with page numbers, the chapter at the top of each page, the screenshots), attached to every release on GitHub: **[SatMe-manuel-en.pdf](https://github.com/f4ioz/SatMe/releases/latest/download/SatMe-manuel-en.pdf)** (English) and **[SatMe-manuel-fr.pdf](https://github.com/f4ioz/SatMe/releases/latest/download/SatMe-manuel-fr.pdf)** (French). In SatMe-PC, **⤓ Télécharger le manuel (PDF)** at the top of the built-in manual (**F1**).

<p align="center">
<img src="images/pc-espaces-palette.png" width="49%" alt="SatMe-PC: the workspaces rail, the header, the status bar and the Ctrl+K palette">
<img src="images/pc-sstv-diapos.webp" width="49%" alt="SSTV, Images sub-tab: the series' Diapos card and the gallery sorted by slide">
</p>
<p align="center">
<img src="images/pc-planche-evenement.webp" width="49%" alt="The sheet filled by slide and the panel of one box's version">
<img src="images/pc-montage-plans.webp" width="49%" alt="The Montage and its plans bar">
</p>
