🇬🇧 [English version](SatMe-PC-Map-and-space-weather)

# SatMe-PC — carte, avions, navires, météo spatiale

← [Guide SatMe-PC](SatMe-PC-fr) · *Octobre 2026*

La carte commune, sans Internet ; l'ADS-B (1090 MHz) et la diffusion par avions ; l'AIS (162 MHz) ; la météo spatiale de la NOAA. Avions et navires sont des fonctions *hors satellites*, montrées seulement une fois cochées (*Réglages › Ma station › Fonctions non satellite*). Tout est en réception.

## La carte

**Où** : espace **Ciel** › **Carte**. Les couches se cochent en haut : *Satellites*, *APRS*, *Sondes*, *Avions (ADS-B)*, *Navires (AIS)*, *Stations DATV*, *Carrés contactés*, *Ma station*, *Jour et nuit*, *Aurore prévue*, *Diffusion par avions* ; **Cercles** (100 à 1000 km) ; *Fond OpenStreetMap (Internet)*. Glisser, molette ; un clic sur un objet donne sa fiche.

La carte commune, **sans Internet** (le trait de côte que SatMe porte). Couches : satellites (empreinte, trace au sol), APRS, la sonde suivie, les avions, les navires, les stations DATV dont on connaît le locator, les carrés contactés, sa station, jour et nuit, l'aurore prévue, la diffusion par avions, des cercles de distance. *Fond OpenStreetMap* (décoché d'origine) : les tuiles chargées par le navigateur, rien ne passe par SatMe-PC.

<p align="center"><img src="images/pc-carte.png" width="100%" alt="La carte commune : les avions autour de la station, le trajet de diffusion vers JO22, l'ovale d'aurore prévu au nord, les cercles de 500 km"></p>

## Avions (ADS-B)

**Où** : espace **Ciel** › **Avions** (montré seulement si *Réglages › Ma station › Fonctions non satellite › Avions* est coché).

L'onglet **Avions** reçoit l'**ADS-B** à 1090 MHz (2 MS/s), coupé tant qu'on ne clique pas **Recevoir**. Réception seulement.

- **Récepteur** : la clé de l'onglet SDR (prise seulement sur **Prendre la clé**, l'onglet SDR ne démarre alors plus sur elle), une **deuxième clé** (son propre rtl_tcp, `-d` index ou numéro de série, sur son port), ou l'**ADALM-PLUTO** (jamais pris à la DATV ni à l'émission). Gain, *réparer 1 bit faux*.
- **La liste des avions** : OACI, indicatif, altitude, vitesse, route, position, distance et azimut, vu il y a, messages, RSSI.
- **Sortie SBS-1** (lignes texte « MSG,… ») sur 127.0.0.1:30003, coupée d'origine, pour d'autres programmes de ce PC.
- **Diffusion par avions** (prévision, rien n'est émis) : un correspondant par son indicatif ou son locator, une bande (10 GHz, 13 cm, 23 cm, 2 m), un rayon, un horizon en minutes, les hauteurs des deux stations et une altitude minimale. Chaque avion est prolongé en ligne droite : la **fenêtre** est le temps qu'il passe dans le volume commun visible des deux stations (horizon radio, terre aux 4/3), avec sa durée, son altitude, les élévations et le Doppler. Un message quand une fenêtre s'ouvre.

<p align="center"><img src="images/pc-avions.png" width="100%" alt="Onglet Avions (avions simulés pour la capture) : les avions avec indicatif, altitude, vitesse, route, distance et azimut ; à gauche une fenêtre de diffusion par avions ouverte vers JO22 sur 10 GHz"></p>

## Navires (AIS)

**Où** : espace **Ciel** › **Navires** (montré seulement si *Fonctions non satellite › Navires* est coché).

L'onglet **Navires** reçoit l'**AIS** à 162 MHz, coupé tant qu'on ne clique pas **Recevoir**. Réception seulement.

- Les deux voies (161,975 et 162,025 MHz) d'une seule clé à 288 kéch/s : messages de position, de voyage, des classes A et B, des balises et aides à la navigation (ITU-R M.1371).
- **Récepteur** : la clé de l'onglet SDR (prise seulement sur demande) ou une deuxième clé (son propre rtl_tcp). L'AIS ne prend jamais la clé de l'ADS-B, ni l'inverse.
- **La liste** : MMSI, nom, destination, indicatif, type et taille, position, vitesse, route, distance et azimut, vu il y a, voies ; **Voir sur la carte**.
- **Sortie NMEA** (lignes `!AIVDM` en UDP vers 127.0.0.1:10110), coupée d'origine, pour un logiciel de navigation de ce PC.
- **Essai** : des navires simulés autour de la station.

<p align="center"><img src="images/pc-navires.png" width="100%" alt="Onglet Navires en essai : six navires simulés avec MMSI, nom, destination, indicatif, type, position, vitesse, route et distance"></p>

## Météo spatiale

**Où** : espace **Ciel** › **Météo spatiale**. Cocher *Récupérer la météo spatiale (Internet)* ; **Mettre à jour** ; *Dire les alertes à voix haute (ce navigateur)*.

L'onglet **Météo spatiale** : de quoi juger la propagation et l'aurore.

- **Rien n'est téléchargé** tant que *Récupérer la météo spatiale (Internet)* n'est pas coché. Alors seulement, les produits publics de la NOAA (services.swpc.noaa.gov, et lui seul) sont demandés toutes les 15 min (l'aurore toutes les 30 min) et gardés sur le disque ; au démarrage, les copies gardées sont montrées avec leur âge.
- **Indice Kp** sur un cadran, ses barres sur trois jours (observé et prévu), le **flux solaire** à 10,7 cm (proposé à la mesure du bruit solaire), les **rayons X** (GOES) sur 6 h, le **vent solaire** (vitesse, Bz, Bt), l'**aurore** prévue (OVATION) ici et à moins de 1200 km, et son ovale sur la carte.
- **Alertes** : orage géomagnétique (Kp ≥ 5) et éruption solaire (≥ M5), avec ce qu'elles changent pour le trafic ; dites à voix haute si on le coche.

<p align="center"><img src="images/pc-meteo-spatiale.png" width="100%" alt="Météo spatiale (données d'essai) : Kp 5+ sur le cadran, flux solaire 168 SFU, rayons X C2.0, vent solaire 642 km/s, aurore, l'alerte d'orage G1, les barres de Kp sur trois jours et la courbe des rayons X"></p>
