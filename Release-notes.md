🇫🇷 [Version française](Nouveautes)

# What's new, version by version

The versions published on Google Play, newest first. The [README](https://github.com/f4ioz/SatMe) gives the full feature list.

## 20.75

- **Automatic SSTV on any favourite satellite**, not only the ISS: pick the satellite among your favourites, then its transmitter (those marked SSTV first; an occasional SSTV event is often sent on a transmitter that is not marked). The satellite gets its previous transmitter back afterwards, and the warning follows the satellite armed. See [SSTV](SSTV).
- **PDF of the selection**: a window asks how many coming passes of each selected satellite go into the PDF — only the ticked ones, or the next 1 to 20, looked for up to two weeks ahead. See [Passes and tracking](Passes-and-tracking).
- Selection bar on two lines (the PDF button was squeezed in French); day names in the app language; a few labels translated.

## 20.74

- **APRS (beta)**, a full page with a status strip and six tabs: map over OpenStreetMap, messages and APRS Thursday, sending, packets, trophies, settings. Reception during recording, from a KISS radio (Kenwood TH-D72, switched to KISS and tuned by SatMe) or a Yaesu FT3D; transmission through the IC-9700 or the KISS radio; on the ISS (145.825 MHz) or terrestrial (144.800 MHz). See [APRS](APRS).
- **Automatic ISS SSTV**: each pass recorded and decoded by itself, from 10 s before AOS to 5 s after LOS, screen off included.
- **Rigs**: Kenwood TH-D72 in full duplex with its panel; a Yaesu FT-817 or an Icom IC-705 on each side, or with an SDR dongle; the ISS APRS transmitter (AFSK) sets the rig to FM; CAT settings tidied up. See [Rig control (CAT)](Rig-control-CAT).
- **ISS on time**: across sources, the freshest elements for now win (never a prediction for later), and AMSAT's TLE bulletin is read with its JSON one. See [Orbital elements](Orbital-elements).
- **Short AMSAT names and AMSAT status** whatever the source (matched by NORAD number).
- SSTV from a WAV or MP3 (the rig's SD card); smoother satellite list with SatNOGS.

## 20.73

- SatMe as a radio in Wavelog / Cloudlog; contacts uploaded automatically.
- PC desk: fix, hold back or delete a contact; new squares and duplicates while typing; Wavelog profiles; coming passes.
- Rig tuned before AOS by default; FT-817 + IC-705 pair; QRZ.com login kept across restarts.
- SatMe GP server and SatNOGS DB source.

## 20.72

- Back returns to the page you came from; settings without duplicates; accessibility; compact pass cards.
- SSTV "Listen and decode"; silent satellites hidden; phone calendar; spoken header at the start of recordings.
