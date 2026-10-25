🇫🇷 [Version française](SatMe-PC-Orbites)

# SatMe-PC — Orbites: the Earth in 3D

← [SatMe-PC guide](SatMe-PC) · *October 2026*

The **Orbites** tab (**Ciel** workspace, key **1**): the Earth in 3D with your satellites going round on their orbits, the same flat on a map, and a pass played fast. The same globe is also in the **Suivi** tab (the **Globe** button) and in the [pass journal](SatMe-PC-Logbook-and-Journal#the-globe-view).

**All worked out in the browser, without the Internet**: the positions (SGP4) from the station's orbital elements, the Earth, the relief, the cities and the landmarks bundled with SatMe-PC.

<p align="center"><img src="images/pc-orbites-globe.webp" width="100%" alt="The Orbites tab, Globe 3D in the Cartoon look: the ISS chosen, its name marked with a star and a ring round it, its orbit thick; SO-50, JO-97, FO-29, RS-44 and AO-91 around; the station F4IOZ JN18FS, the cities, the mountains, the night over Asia"></p>

## The page

- **On the left**: the **Satellites** list. **Favoris** (by default: your ★ satellites) or **Tous (filtre)** (all, with a filter: type a name, ISS, RS-44, AO-…). Tick to show; a click on a name **chooses** it (the globe follows it, the Passage view shows its passes). Each line gives the distance, or the elevation and azimuth when the satellite is up. **Suivre le satellite choisi** (follow the chosen satellite) makes it the Suivi tab's satellite (Doppler, rotator).
- **At the top**: the view (**Globe 3D**, **Carte 2D**, **Passage**), the look (six, see below), **Détails** (details), **Villes** (cities), **Noms** (names), **Contacts**.
- **On the right**: the time. **⏸** (pause), the speed (**×1 réel**, real time, ×10, **×60** by default, ×300, ×1200), **Maintenant** (now: back to the present time), the time shown.
- **On the globe**: **drag** to turn it, **wheel** to come closer or go back.

## The 3D globe

The ticked satellites go round on their orbits, with their **footprint** on the ground (the area they can be seen from) and a line to the station when they are up. The station is marked with your callsign and locator; the night is drawn.

**The satellite chosen stands out**: a ring turning round it, its name marked with a **★**, a thick orbit, a clearer footprint. The others stay in the background.

**Six looks**: *Réaliste* (realistic), ***Dessin animé*** (cartoon, the default), *Hologramme* (hologram), *Globe à points* (dotted globe), *Radar rétro* (retro radar), *Carte ancienne* (old map). The choice is kept in this browser.

<p align="center">
<img src="images/pc-orbites-realiste.webp" width="49%" alt="The globe in the Realistic look: FO-29 up, the line to the station, its footprint over Europe and Africa, the cities">
<img src="images/pc-orbites-zoom.webp" width="49%" alt="The cartoon seen close up, rich details: the mountains on the Alps, the Pyrenees and the Atlas, the cities of France and Europe, the ISS above Brittany, the contacts IK0ZZZ and SV1AB with their callsigns"></p>

## Details, cities, contacts

- **Détails**: *simples* (simple), *normaux* (normal), *riches* (rich). **Cities** on the globe and the map; the Earth's **relief** shaded and, on the cartoon, **mountains** set on the real summits (NOAA's ETOPO1 relief), **landmarks** (Eiffel Tower, Statue of Liberty, pyramids, Big Ben, Taj Mahal, Fuji, the rockets of Kourou and Baikonur…), **boats** sailing, and in *riches*, whales, forests and penguins. **Come closer with the wheel** to see them.
- **Villes**: *toutes* (all), only the *capitales* (capitals), or *aucune* (none). **Noms**: the city's *nom* (name), its country's *drapeau* (flag; capitals), or *nom et drapeau* (both).
- **Contacts**: the log's contacts that have a locator, as *points* (dots), *points et indicatifs* (dots and callsigns) or *carrés locators* (locator squares); *aucun* (none) by default.

## The 2D map

**Carte 2D**: the same satellites flat, their footprints, the ground track past and to come, day and night. The same looks, details and contacts.

<p align="center"><img src="images/pc-orbites-carte.webp" width="100%" alt="The 2D map: the Earth flat in the cartoon look, the ISS's red footprint over the Indian Ocean, the footprints of SO-50 and RS-44, the ground tracks dashed, the night over Europe, Africa and Asia"></p>

## Passage: a pass played fast

**Passage**: under the list, the chosen satellite's **passes of the next 36 hours** (day and time, duration, from which direction to which, max elevation). A click chooses one.

- **▶ Jouer le passage** (play the pass) animates it fast (×10, **×20** by default, ×40, ×80); **⟲ Depuis l'AOS** (from AOS) starts it again.
- In the middle, large: the countdown to **AOS**, « AOS ! », the **culmination**, the elevation, then « LOS · 73 ! ».
- At the bottom: the station's **sky** with the track, the **elevation profile** (AOS, TCA, LOS), and the **azimuth**, **elevation**, **distance**, **altitude**, **Doppler** and time.
- Three **cameras**: *Poursuite* (chase, behind the satellite), *Depuis la station* (from the station), *Vue d'ensemble* (overview). **Hauteur** (height; or the wheel) takes the camera further away to see more of the Earth.

<p align="center"><img src="images/pc-orbites-passage.webp" width="100%" alt="The Passage view: the ISS at 13° during the 03:07 pass, Chase camera, its footprint over Europe; on the left the next passes, at the bottom the sky, the elevation profile, Pause ×20, Depuis l'AOS, the azimuth, elevation, distance and altitude"></p>

## The Suivi tab's globe

In **Suivi**, a **Globe** button beside *Ciel* (sky) and *Carte* (map): the satellite followed, its orbit and footprint, the favourites around. The list at the top right changes the look. Drag to turn, wheel to come closer.

<p align="center"><img src="images/pc-suivi-globe.webp" width="100%" alt="The Suivi tab, the followed satellite ISS shown on the Globe in the Realistic look, beside the Ciel and Carte buttons; below, its next passes"></p>
