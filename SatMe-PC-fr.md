🇬🇧 [English version](SatMe-PC)

# Guide de SatMe-PC — la station dans un navigateur

*Octobre 2026. L'application Android reste la référence ; le PC fait ce qu'il fait, et ce qui est fait sur le PC vient aussi sur le téléphone.*

SatMe tourne sur un PC (Linux, Windows, Raspberry Pi) et se pilote depuis un navigateur. Son cœur est **le même code que sur le téléphone** : boucle Doppler, suivi du rotor, journal des passages, SSTV, METEOR, APRS, FT8, QO-100, DATV et carnet viennent du module commun `:moteur`. **Ce guide dit ce que fait chaque fonction et où cliquer.** Il existe aussi en un seul [manuel PDF](#le-manuel-en-pdf), et dans SatMe-PC lui-même (touche **F1**).

<p align="center"><img src="images/satme-ensemble-fr.svg" width="100%" alt="Les trois SatMe : le téléphone, SatMe-PC et SatMe-Node au pied du pylône ; le téléphone rejoint le PC par un QR code ; le même moteur partout"></p>

<p align="center"><img src="images/pc-station.webp" width="100%" alt="SatMe-PC, onglet Suivi : les prochains passages, FO-29 suivi sur le ciel, l'encart AMSAT, les fréquences corrigées du Doppler, le poste et le rotor avec leur coche verte"></p>

## Les chapitres

| | Chapitre | Ce qu'on y trouve |
|---|---|---|
| 1 | [Prise en main](SatMe-PC-Prise-en-main) | lancer SatMe-PC et ses options, **la configuration rapide, « Quoi de neuf », le badge de nouvelle version**, la page (rail, bandeau, barre d'état), le son des décodeurs, Ctrl+K, le manuel F1 **et son PDF**, les raccourcis, la page sur une autre machine |
| 2 | [Passages, suivi et agenda](SatMe-PC-Passages-et-Agenda) | Suivi, Doppler, **tous les émetteurs et « Autre fréquence… »**, plan du rotor, horizon, enregistrement, mode automatique, **campagnes SSTV en auto-pilote**, **activités à venir et leurs alertes** (**Activer l'auto-pilote** en un clic), frise, **skeds sur la carte ou le globe et leur vidéo**, locators |
| 3 | [Carnet, journal, téléphone](SatMe-PC-Carnet-et-Journal) | le carnet et la station en direct, Wavelog, le téléphone par QR code, le journal des passages, **les décodages FT4 / FT8 sur le rejeu**, **la vue Globe**, **les sessions de plusieurs passages** et leur vidéo, **les vitesses, le son accéléré et le bilan de fin**, vidéo et **image SSTV de la vidéo**, rapport de passage |
| 4 | [Le cockpit QO-100](SatMe-PC-QO-100-fr) | la bande étroite en quatre gestes, décodeurs multiples, PSK31 / RTTY, balise, LNB qui dérive, **l'émission en BLU, CW et FT8** (Pluto en direct ou IC-9700 + convertisseur), aligner un transpondeur |
| 5 | [DATV](SatMe-PC-DATV-fr) | MiniTiouner, Pluto, bladeRF, **SatMe-Node** ; **la bande large de la station sol et ma réception**, mon spectre ; **pointage**, qualité et historique, niveau, calage sur la balise ; sous-titres, **traduction parlée**, résumé ; émission DVB-S2 / DVB-S, **créneaux libres**, test de l'encodeur, rampe, **Émis \| Reçu**, essai en intérieur |
| 6 | [SSTV](SatMe-PC-SSTV-fr) | réception, **l'encart du satellite suivi** et **qualité en direct**, **galerie par diapo**, notes, badges (**séries 33 et 34**), horaire de la série, **correction, re-décodage, fusion**, **QSL**, **pack ARISS**, rétention, alertes de diapo manquante, émission, mire |
| 7 | [La planche SSTV](SatMe-PC-Planche) | modèles, **événement**, **remplir par diapo**, **version de chaque case**, **planche stylée** (affiche ISS, titres, polices, effets, cadres), décor et écussons, modèle `.satme-planche`, **rapport de l'événement (web et PDF)** |
| 8 | [Modes numériques](SatMe-PC-Modes-numeriques) | FT8 / FT4 en réception, APRS, télémesure (paquets, **SSDV en BLU**, images SSDV, FUNcube), phonie → texte et traduction, METEOR, radiosondes |
| 9 | [Le récepteur SDR](SatMe-PC-SDR-fr) | RTL-SDR, ADALM-PLUTO, bladeRF, FI de l'IC-9700 ; **l'échelle des satellites** sur la cascade, mémoires, balayage, nettoyage du son, I/Q, générateur d'essai, mesures |
| 10 | [Carte, avions, navires, météo spatiale](SatMe-PC-Carte-et-meteo) | la carte sans Internet, ADS-B et diffusion par avions, AIS, Kp et aurore |
| 11 | [Le Montage](SatMe-PC-Montage-fr) | la station dessinée et allumée en direct, **plusieurs plans**, **le plan de ce qui tourne**, la chaîne détectée, les profils |
| 12 | [Réglages](SatMe-PC-Reglages) | poste (CAT, **IC-9700 par le réseau et en émission**), **convertisseurs et transverters**, **calibrer la clé SDR**, **rotor et son assistant de calibration**, éléments orbitaux, interfaces (**la molette sous Windows et en relais**), annonces, **modules** (dont **Publication web**, décochée d'origine), services en ligne, **démarrage (réseau, port, dossier des données, mises à jour)**, accès à distance et HTTPS, sauvegarde et **déploiement sur un autre PC**, sécurité du matériel |
| 13 | [Orbites, la Terre en 3D](SatMe-PC-Orbites) | **le globe 3D** et ses six rendus, détails, villes et capitales, relief, contacts du carnet, monuments, traces ; la **carte 2D** ; un **passage en direct ou en accéléré**, la **vue du satellite** ; **📺 l'ISS en direct** ; le **tableau plein écran** (Vitrine, Pédagogique…) ; le globe de l'onglet Suivi |
| 14 | [Polarisation d'antenne](SatMe-PC-Polarisation-fr) | le **boîtier ESP32** et le commutateur WiMo, V / H / droite / gauche depuis le Suivi, le profil à l'AOS, **sonder H / V** et ce que ça apprend, le verrou d'émission |
| 15 | [La démonstration](SatMe-PC-Demo-fr) | `satme --demo`, une station fictive (QF4DMO), **l'installer sur une VM ou un Raspberry Pi**, la remettre à neuf |
| 16 | [FT8 / FT4 en émission](SatMe-PC-FT8-FT4-fr) | la carte **Émission FT8/FT4** par l'IC-9700, en terrestre ou par un transpondeur, **USB-D** mis tout seul, **la règle : jamais sans opérateur**, le **premier essai sur l'air** pas à pas |
| 17 | [Diplômes](SatMe-PC-Diplomes) | **Agenda › Diplômes** : ARISS SSTV, AMSAT, VUCC, DXCC, WAS…, comparés à la galerie et au carnet, alertes, **la demande préparée** (rien n'est envoyé) |
| 18 | [Publication web](SatMe-PC-Publication-web) | **envoyer vers votre propre site** (ou un dossier) : module décoché d'origine, **Tester**, *Sur clic / Automatique / Jamais*, **l'API v1** et ses récepteurs PHP et Python, **le direct** (auto-pilote, spectre QO-100, image DATV, station, FT8/FT4, favoris, diplômes) |
| 19 | [SSDV](SatMe-PC-SSDV-fr) | **SO-127 en BLU** (USB-D, Capturer les bits, Relire), **IO-86** par l'AFSK 1200, les **Geoscan**, les images sur plusieurs passages, dans l'onglet SSTV, **les campagnes SSDV** de l'auto-pilote |

Installer : [sous Linux](Installer-SatMe-PC) · [sous Windows](https://github.com/f4ioz/SatMe/blob/main/docs/installer-satme-pc-windows.fr.md) (les données à l'abri : [voir ici](Installer-SatMe-PC#sous-windows--les-données-à-labri)) · [SatMe-Node sur un Raspberry Pi](Installer-SatMe-Node). Les nouveautés : [Nouveautés](Nouveautes).

## Les onglets d'un coup d'œil

| Espace (touche) | Onglet | Ce qu'il fait | Chapitre |
|---|---|---|---|
| Ciel (1) | **Suivi** | les passages des 24 h, le satellite suivi sur le ciel ou la carte, l'encart AMSAT, le Doppler, le poste et le rotor | [2](SatMe-PC-Passages-et-Agenda#suivi--les-passages-et-le-satellite-suivi) |
| | **Agenda** | rendez-vous et mode automatique · SSTV · auto-pilote · Activités à venir · Diplômes | [2](SatMe-PC-Passages-et-Agenda#lagenda-et-le-mode-automatique) |
| | **Frise** · **Sked** · **Locators** | les passages sur une frise ; les fenêtres communes avec une autre station ; les locators contactés | [2](SatMe-PC-Passages-et-Agenda#frise-sked-et-locators) |
| | **Carte** · **Avions** · **Navires** · **Météo spatiale** | la carte commune ; ADS-B ; AIS ; Kp, flux solaire, aurore | [10](SatMe-PC-Carte-et-meteo) |
| | **Orbites** | la Terre en 3D et les satellites sur leur orbite, la carte 2D, un passage animé, la vue du satellite, l'ISS en direct, le tableau plein écran | [13](SatMe-PC-Orbites) |
| | **METEOR** · **Sondes** | images LRPT ; radiosondes | [8](SatMe-PC-Modes-numeriques#meteor) |
| QO-100 (2) | **QO-100** | le cockpit de la bande étroite | [4](SatMe-PC-QO-100-fr) |
| DATV (3) | **DATV** | réception, émission, qualité, sous-titres | [5](SatMe-PC-DATV-fr) |
| Modes (4) | **SSTV** | réception, émission, mire, images, réglages | [6](SatMe-PC-SSTV-fr) |
| | **APRS** · **FT8/FT4** · **Télémesure** | APRS et radio KISS ; FT8 / FT4 en réception et en émission ; paquets, SSDV en BLU, images SSDV, FUNcube | [8](SatMe-PC-Modes-numeriques) · [16](SatMe-PC-FT8-FT4-fr) · [19](SatMe-PC-SSDV-fr) |
| Carnet (5) | **Carnet** · **Journal** | le carnet de trafic ; les passages rejoués | [3](SatMe-PC-Carnet-et-Journal) |
| | **Planche** | la planche SSTV et le rapport de l'événement | [7](SatMe-PC-Planche) |
| Station (6) | **Montage** | la chaîne de la station | [11](SatMe-PC-Montage-fr) |
| | **SDR** · **Son** | le récepteur SDR ; la carte son et l'enregistrement | [9](SatMe-PC-SDR-fr) · [1](SatMe-PC-Prise-en-main#le-son-des-décodeurs--son-) |
| | **SatMe-Node** | le Raspberry Pi près de l'antenne : santé, cartes, services | [5](SatMe-PC-DATV-fr#satme-node--son-sdr-son-émetteur-sa-santé) |
| | **Réglages** | toute la station, par catégorie | [12](SatMe-PC-Reglages) |

## Premiers pas en cinq minutes

1. Lancer SatMe-PC et ouvrir **http://localhost:8090/** ([Prise en main](SatMe-PC-Prise-en-main#lancer-satme-pc)).
2. La **configuration rapide** s'ouvre au premier lancement : indicatif, locator, élévation minimale, heure, langue, réseau (sinon **Réglages › Ma station**, **Enregistrer**) ; **Réglages › Satellites** : vérifier que les éléments orbitaux sont à jour.
3. **Suivi** : cliquer un passage dans la liste — le satellite est suivi, son Doppler calculé.
4. **Réglages › Poste et rotor** : choisir le poste et son port (ou *IC-9700 simulé* pour commencer), **Connecter** ; le rotor de même (*Rotor simulé*), **Suivre le satellite**.
5. La puce **Son** du bandeau : choisir la carte son du poste ; cocher les décodeurs (SSTV, APRS…). **⚡ Préparer le passage** (touche **P**) avant l'AOS.

## Sécurité, en deux lignes

**Rien n'émet sans un clic confirmé** (DATV, SSTV, PTT de l'IC-9700 ; FT8 / FT4 jamais sans opérateur), dans des règles écrites dans le code ; **Échap** ou le voyant **TX** arrête tout. **Rien ne part sur Internet sans une case cochée** (la [Publication web](SatMe-PC-Publication-web) vers votre site est un module décoché d'origine ; seule la recherche d'une nouvelle version, une question à GitHub par jour, est cochée d'origine ; rien n'est installé tout seul). Le détail : [Sécurité du matériel](SatMe-PC-Reglages#sécurité-du-matériel).

## Le manuel en PDF

Le guide de SatMe-PC existe aussi **mis en page pour l'impression** (couverture, sommaire avec les numéros de page, le chapitre en haut de chaque page, les captures), joint à chaque version publiée sur GitHub : **[SatMe-manuel-fr.pdf](https://github.com/f4ioz/SatMe/releases/latest/download/SatMe-manuel-fr.pdf)** (français) et **[SatMe-manuel-en.pdf](https://github.com/f4ioz/SatMe/releases/latest/download/SatMe-manuel-en.pdf)** (anglais). Dans SatMe-PC, **⤓ Télécharger le manuel (PDF)** en haut du manuel intégré (**F1**).

<p align="center">
<img src="images/pc-espaces-palette.png" width="49%" alt="SatMe-PC : le rail des espaces de travail, le bandeau, la barre d'état et la palette Ctrl+K">
<img src="images/pc-sstv-diapos.webp" width="49%" alt="SSTV, sous-onglet Images : la carte Diapos de la série et la galerie rangée par diapo">
</p>
<p align="center">
<img src="images/pc-planche-evenement.webp" width="49%" alt="La planche remplie par diapo et le panneau de la version d'une case">
<img src="images/pc-montage-plans.webp" width="49%" alt="Le Montage et sa barre des plans">
</p>
