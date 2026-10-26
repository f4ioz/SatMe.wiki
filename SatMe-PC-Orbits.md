🇫🇷 [Version française](SatMe-PC-Orbites)

# SatMe-PC — Orbites: the Earth in 3D

← [SatMe-PC guide](SatMe-PC) · *October 2026*

The **Orbites** tab (**Ciel** workspace, key **1**): the Earth in 3D with your satellites going round on their orbits, the same flat on a map, a pass followed live, and a full-screen **dashboard** for the shack or a stand. The same globe is also in the **Suivi** tab (the **Globe** button) and in the [pass journal](SatMe-PC-Logbook-and-Journal#the-globe-view).

**All worked out in the browser, without the Internet**: the positions (SGP4) from the station's orbital elements, the Earth, the relief, the cities and the landmarks bundled with SatMe-PC. Only the cards' photos come from the Internet, once (see [Satellite cards](#satellite-cards)).

<p align="center"><img src="images/pc-orbites-globe.webp" width="100%" alt="The Orbites tab, Globe 3D in the Cartoon look: the ISS chosen, its name marked with a star and a ring round it, its orbit thick; SO-50, JO-97, FO-29, RS-44 and AO-91 around; the station F4IOZ JN18FS, the cities, the mountains, the night over Asia"></p>

## The page

- **On the left**: the **Satellites** list. **Favoris** (by default: your ★ satellites) or **Tous (filtre)** (all, with a filter: type a name, ISS, RS-44, AO-…). Tick to show; a click on a name **chooses** it (the globe follows it, the Passage view shows its passes). Each line gives the distance, or the elevation and azimuth when the satellite is up. **Suivre le satellite choisi** (follow the chosen satellite) makes it the Suivi tab's satellite (Doppler, rotator).
- **Under the list**: the chosen satellite's **card** (see below).
- **At the top**: the view (**Globe 3D**, **Carte 2D**, **Passage**), **⛶ Tableau** (dashboard), the look (six, see below), **Détails** (details), **Villes** (cities), **Noms** (names), **Contacts**, **Monuments** (landmarks), **Taille** (size), **Types ▾**.
- **On the right**: the time. **⏸** (pause), the speed (**×1 réel**, real time, to ×1200), **Maintenant** (now: back to the present time), the time shown.
- **Always at the present time**: opening the tab (or the dashboard) is at **×1 real time** — never paused, never on a replayed pass. Leaving the *Passage* view during a replay also comes back to the present.
- **On the globe**: **drag** to turn it, **wheel** to come closer or go back.

## The 3D globe

The ticked satellites go round on their orbits, with their **footprint** on the ground (the area they can be seen from) and a line to the station when they are up. The station is marked with your callsign and locator; the night is drawn.

**The satellite chosen stands out**: a ring turning round it, its name marked with a **★**, a thick orbit, a clearer footprint. The others stay in the background.

**Six looks**: *Réaliste* (realistic), ***Dessin animé*** (cartoon, the default), *Hologramme* (hologram), *Globe à points* (dotted globe), *Radar rétro* (retro radar), *Carte ancienne* (old map). The choice is kept in this browser.

<p align="center">
<img src="images/pc-orbites-realiste.webp" width="49%" alt="The globe in the Realistic look: FO-29 up, the line to the station, its footprint over Europe and Africa, the cities">
<img src="images/pc-orbites-zoom.webp" width="49%" alt="The cartoon seen close up, rich details: the mountains on the Alps, the Pyrenees and the Atlas, the cities of France and Europe, the ISS above Brittany, the contacts IK0ZZZ and SV1AB with their callsigns"></p>

## Satellite cards

Under the list, **Fiche · ISS** (the chosen satellite's card; folds on its title): a **real photo** and things to tell — country, operator, launch, mission, orbit, a story —, its amateur frequencies and the start of its Wikipedia article. For about twenty well-known satellites: ISS, Chinese station, SO-50, AO-91, AO-27, RS-44, AO-7, FO-29, QO-100, IO-117, NOAA 15/18/19, Meteor-M, Hubble, AO-73, PO-101, JO-97.

<p align="center"><img src="images/pc-orbites-fiche.webp" width="100%" alt="The Orbites tab at the present time (×1 real time): under the list, the ISS card with its photo (NASA, public domain, Wikimedia Commons), International Space Station, country, operator, launch; the Photo box ticked; at the top Monuments principaux, Taille normale, Types ▾; the cartoon globe with the landmarks"></p>

- **The photo** comes from **Wikimedia Commons**, and only under a **free licence** (public domain, CC0, CC BY, CC BY-SA). Its **author** and **licence** are written under it.
- It is asked for **once** by SatMe-PC, then **kept** in the data folder (`fiches-sat`).
- **Without the Internet**, or without a free photo: the card keeps its facts, with a SatMe **drawing**.
- Untick **Photo** (at the top of the card): nothing more is asked.

The same card is a panel of the [dashboard](#-tableau-full-screen).

## Details, cities, contacts, landmarks

- **Détails**: *simples* (simple), *normaux* (normal), *riches* (rich). **Cities** on the globe and the map; the Earth's **relief** shaded and, on the cartoon, **mountains** set on the real summits (NOAA's ETOPO1 relief), **boats** sailing, and in *riches*, whales, forests and penguins. **Come closer with the wheel** to see them.
- **Villes**: *toutes* (all), only the *capitales* (capitals), or *aucune* (none). **Noms**: the city's *nom* (name), its country's *drapeau* (flag; capitals), or *nom et drapeau* (both).
- **Contacts**: the log's contacts that have a locator, as *points* (dots), *points et indicatifs* (dots and callsigns) or *carrés locators* (locator squares); *aucun* (none) by default.
- **Monuments** (landmarks; nearly 250, drawn by family): *aucun* (none), the *principaux* (main ones, about sixty, the default) or *tous* (all, one to a few per country). The Eiffel Tower, the Statue of Liberty, the pyramids… have their own drawing; their names show when coming closer.
  - **Types ▾**: the families to show — towers and lighthouses, bridges, castles and palaces, temples and churches, ancient sites, statues, natural wonders, modern architecture, space centres and observatories.
  - **Taille** (size): *petite*, *normale*, *grande*, *très grande* (small to very big, readable from afar). On the globe as on the map, kept in this browser.

## The 2D map

**Carte 2D**: the same satellites flat, their footprints, the ground track past and to come, day and night with the **grey line** (dawn and dusk), the landmarks. The same looks, details and contacts.

<p align="center"><img src="images/pc-orbites-carte.webp" width="100%" alt="The 2D map: the Earth flat in the cartoon look, the ISS's red footprint over the Indian Ocean, the footprints of SO-50 and RS-44, the ground tracks dashed, the night over Europe, Africa and Asia"></p>

## Passage: live, or replayed fast

**Passage**: under the list, the chosen satellite's **passes of the next 36 hours** (day and time, duration, from which direction to which, max elevation).

- **● En direct** (live, the default): the pass **under way** is followed in real time; otherwise the **next** one, with its countdown (« AOS dans 2 h 15 »). At the end, the following one comes by itself.
- **▶ Rejouer en accéléré** (replay fast; or a click on another pass of the list): the pass animated fast (×10, **×20** by default, ×40, ×80); **⟲ Depuis l'AOS** (from AOS) starts it again. **● En direct** or **Maintenant** comes back to the present time.
- In the middle, large: the countdown to **AOS**, « AOS ! », the **culmination**, the elevation, then « LOS · 73 ! ».
- At the bottom: the station's **sky** with the track, the **elevation profile** (AOS, TCA, LOS), and the **azimuth**, **elevation**, **distance**, **altitude**, **Doppler** and time.
- Three **cameras**: *Poursuite* (chase, behind the satellite), *Depuis la station* (from the station), *Vue d'ensemble* (overview). **Hauteur** (height; or the wheel) takes the camera further away to see more of the Earth.

<p align="center"><img src="images/pc-orbites-passage.webp" width="100%" alt="The Passage view: the ISS at 13° during the 03:07 pass, Chase camera, its footprint over Europe; on the left the next passes, at the bottom the sky, the elevation profile, Pause ×20, Depuis l'AOS, the azimuth, elevation, distance and altitude"></p>

## ⛶ Tableau: full screen

**⛶ Tableau** (dashboard; at the top): the globe, or the 2D map, **full screen**, like the radio amateurs' station clocks. **Esc** or **✕ Quitter** (quit) to leave; the bar fades when the mouse is still.

**Thème** (look; at the top of the dashboard), each with its globe or map:

- ***Dessin animé*** (cartoon, the default): the globe turning slowly by itself (12 s after the last touch), round colourful panels.
- ***Classique radioamateur*** (classic ham): the flat map with the grey line, the Sun and the Moon; a band of dense panels above, the ticker on its own row below.
- ***Nuit (sobre)*** (night, plain): dark, big soft-red figures, for a dark room.
- ***Rétro***: the old map and parchment cartouches.
- ***Pédagogique*** (teaching): for beginners, children or a club demo. **Bubbles** point at *the satellite and its orbit*, *the area that can hear it*, *the day/night line*, *your station* — **one at a time**: each stays a few seconds, fades, and the next one comes. A card changes every 15 s (AOS and LOS, inclination, altitude and speed, the Doppler effect…); a « **Le savais-tu ?** » (did you know?) every 12 s.
- ***Vitrine (stand, forum)*** (shop window): see below.

**Informations ▾** picks, per look, the panels: the **time** UTC and local; the **station** with the next **sunrise** and **sunset**; the **Sun and the Moon** (height, the Moon's **phase**); the **next passes**; the **chosen satellite** (elevation, azimuth, range, altitude, Doppler); the satellites' **photo and card**; the **space weather** (Kp, flux, X-rays, solar wind, aurora); the scrolling **ticker**. The landmarks and their size, the photos, and in *Pédagogique* each explanation are set there too. The dashboard opens at the present time, ×1.

### Vitrine: a stand's dashboard

For a **club fair**, an open day, a club's stand: an animated poster, nothing to touch. The globe turns by itself and, over it, **big cards** follow one another every 12 s:

- the **next pass over the stand** — « RS-44 passe au-dessus de nous dans 17 min — venez écouter ! » (RS-44 passes over us in 17 min — come and listen!; every other card, when a pass comes within 3 h);
- a **satellite to discover**, with its photo and a story;
- « **what is amateur radio?** » in four lines;
- **come and see us**: the club, its callsign, a message, and its **link as a QR code**;
- a « Le savais-tu ? », the Earth live.

The time and the club at the top, the ticker at the bottom. The bar and the cursor vanish after a few seconds.

<p align="center"><img src="images/pc-orbites-vitrine.webp" width="100%" alt="The dashboard in the Vitrine look: at the top « Radio-club de l'Essonne · F6KXX » (an example) and the time; a big card « Bientôt ici — RS-44 passe au-dessus de nous dans 17 min 53, jusqu'à 58° au-dessus de l'horizon · venez écouter ! »; the cartoon globe behind, the ticker of the next passes at the bottom"></p>

**Setting it up**:

1. **⛶ Tableau**, then **Thème** › **Vitrine (stand, forum)**.
2. **Informations ▾** › **Vitrine : le club**: **Nom du club** (club name), **Indicatif** (callsign; empty: the station's), **Lien** (link: a site or page, it becomes the QR code), **Message**.
3. That's all: it is kept in this browser.

## The Suivi tab's globe

In **Suivi**, a **Globe** button beside *Ciel* (sky) and *Carte* (map): the satellite followed, its orbit and footprint, the favourites around. The list at the top right changes the look. Drag to turn, wheel to come closer.

<p align="center"><img src="images/pc-suivi-globe.webp" width="100%" alt="The Suivi tab, the followed satellite ISS shown on the Globe in the Realistic look, beside the Ciel and Carte buttons; below, its next passes"></p>
