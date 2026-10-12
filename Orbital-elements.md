🇫🇷 [Version française](Elements-orbitaux)

# Orbital elements

Passes, Doppler and aiming are only as good as the orbital elements behind them. This page explains where SatMe gets them, how it picks the right ones, and how to keep them fresh.

<p>
<img src="images/en-06-sources.webp" width="270" alt="Orbital sources"> <img src="images/en-07-sources-server.webp" width="270" alt="SatMe GP server and cache">
</p>

*Settings › Orbital sources · SatMe GP server, sources and cache*

## Sources

**Settings › Orbital sources** lists the sources you can enable. Several can be on at once.

| Source | What it holds |
|---|---|
| **AMSAT GP (official bulletin)** | about 90 amateur satellites, curated by AMSAT, with their short names (AO-07, RS-44…). On by default. |
| **Celestrak** groups | Amateur, Stations (ISS), Visual, Weather, CubeSat |
| **SatNOGS DB** | about 1,700 satellites followed by SatNOGS |
| **Picture satellites (SSTV, SSDV)** (from 20.83) | the satellites sending pictures, most of them missing from AMSAT's bulletin: LAPAN-A2, ASRTU-1, HADES-SA, Geoscan-2/4/5, 239Alferov, UmKA-1, UTMN2, SONATE-2… asked one by one by their number, from the SatMe GP server or SatNOGS DB, under their usual names |

With AMSAT on, SatMe also reads AMSAT's TLE bulletin alongside its JSON one: it is sometimes fresher (the ISS of the day when the JSON was days old).

## The freshest elements for now

When several sources publish the same satellite, SatMe keeps **the most recent elements that are not in the future**. Some sources publish predictions ahead of time (for the ISS, segments every six hours reaching two weeks ahead); those are skipped until their time comes, otherwise the ISS would be minutes off today.

The satellite keeps its **short AMSAT name** whatever the source (CelesTrak says "OSCAR 7", SatNOGS "ISS (ZARYA)"), so the list stays readable and the AMSAT status matches.

## SatMe GP server

By default, SatMe asks the [SatMe GP server](SatMe-GP-server) (`https://gp.f4ioz.fr`) first: one server fetches AMSAT, CelesTrak and SatNOGS at most every two hours for every phone, instead of each phone asking them.

| Setting | Effect |
|---|---|
| **Server address** | the server to ask; **Default** puts back F4IOZ's; empty = ask the sources directly |
| **Test** | lists the groups the server holds |
| **This server only** | never ask AMSAT, CelesTrak or SatNOGS directly; if the server does not answer, the elements already stored stay |

Without *This server only*, SatMe falls back to the sources themselves when the server does not answer.

## Cache and refresh

| Setting | Effect |
|---|---|
| **Orbital elements cache** (Always download / 6 h / 12 h / 24 h / 48 h) | on startup, elements newer than this are reused: instant launch, even offline |
| **Refresh** button (home screen) | always downloads fresh elements |
| Background refresh | once a day, through the same path (server first) |
| **⚠ N d** badge (pass page) | the elements of this satellite are N days old; tap it to fetch the freshest for this satellite only |

## Satellite status

**Status source** chooses the badge shown on satellites:

- **SatNOGS only**: operational state (transmitters alive or dead);
- **AMSAT only**: real activity reported by operators on amsat.org — the badge and **Active today** filter use it;
- **Both**.

The AMSAT status is matched by NORAD number, so it works with any source. From the pass page you can also send your own report to AMSAT (heard / not heard).

## Tips

- Portable without network: set the cache to 48 h and refresh before leaving.
- ISS looks off? Check the ⚠ badge on its page and tap it.
