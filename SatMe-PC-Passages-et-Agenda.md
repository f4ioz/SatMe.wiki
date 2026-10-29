🇬🇧 [English version](SatMe-PC-Passes-and-Agenda)

# SatMe-PC — passages, suivi et agenda

← [Guide SatMe-PC](SatMe-PC-fr) · *Octobre 2026*

L'espace **Ciel** (touche **1**) : les passages, le satellite suivi et son Doppler, l'enregistrement, l'agenda et le mode automatique, les campagnes SSTV en auto-pilote, les activités à venir lues en ligne, les diplômes, la frise, les skeds et les locators.

## Suivi : les passages et le satellite suivi

**Où** : Ciel › **Suivi** (le premier onglet, celui qui s'ouvre au démarrage).

<p align="center"><img src="images/pc-station.webp" width="100%" alt="SatMe-PC, onglet Suivi : les prochains passages, le satellite suivi sur le ciel, l'encart AMSAT, les fréquences corrigées du Doppler, le poste et le rotor"></p>

**À gauche, Prochains passages (24 h)** : *Filtrer* (ISS, SO-50…), **UTC**, **★ favoris seulement**, **entendus ces jours-ci (AMSAT)**, et **⤓ Agenda (.ics)** : les passages de la liste, ses filtres gardés, dans un fichier d'agenda (RFC 5545, UTC ; satellite, élévation maximale, azimuts d'AOS et de LOS) pour n'importe quel agenda. Chaque ligne : 📅 (ajouter ce passage aux rendez-vous ou l'en retirer), le petit ciel du passage, l'heure, le satellite (un point de couleur : son état AMSAT), l'élévation max, la durée, « en cours » ou « dans 4:10 ». **Un clic sur une ligne suit ce satellite.** 🤖 marque un passage de l'auto-pilote SSTV.

**Au centre, Satellite suivi** :

- *Suivre un satellite* (QO-100, AO-7…) puis **Suivre** ; **☆** le met en favori.
- **L'encart AMSAT** à côté du nom : ce que les stations ont signalé ; **Entendu** / **Pas entendu** le disent à amsat.org en un clic (votre indicatif et votre locator).
- Azimut, élévation, distance, vitesse radiale ; « AOS dans 8 h 44 » ; **Ciel** ou **Carte** : le passage sur le ciel (et le **plan du rotor**, plus bas) ou sur la carte.
- **● Enregistrer le son** (un WAV au nom du satellite : `SatMe_RS-44_20261013_203051Z.wav`) et *couper à la fin du passage* (même lancé à la main, il s'arrête 30 s après le LOS du passage qu'il a pris).
- **⚡ Préparer le passage** (touche **P**) : pour ce satellite, la source son qui l'entend, les décodeurs de son émetteur (SSTV, APRS, FT8, CW…), l'enregistrement armé pour l'AOS. Réception seulement.
- **Ses prochains passages**, avec leur **⤓ .ics**.

**À droite, Fréquences (Doppler)** :

- l'**émetteur** du satellite (liste) : **tous les émetteurs actifs** du satellite (SatNOGS DB), quel que soit leur mode (« SSDV », « GENESIS FSK »…), chacun avec sa fréquence et le mode que prend le poste — la FSK lente (moins de 1200 bit/s), le SSDV et la « GENESIS FSK » de SO-127 mettent l'IC-9700 en **USB-D** (USB en mode données), plus en FM ; **RX** et **TX** corrigés du Doppler ;
- **Autre fréquence…**, en bas de la liste : une descente en MHz, une montée facultative (SatMe n'émet jamais de lui-même) et le mode du poste (USB, USB-D, LSB, LSB-D, FM, FM-D, CW) ; corrigée du Doppler comme les autres et gardée pour ce satellite, **Oublier** la retire. La page servie au téléphone fait de même (voir [SSDV](SatMe-PC-SSDV-fr#régler-le-poste--tous-les-émetteurs-ou--autre-fréquence-)) ;
- **Calage RX** et **Décalage TX** (−50, −10, +10, +50 Hz) ; **Mémoriser** garde ces deux valeurs pour ce satellite, **Revenir à la référence** les reprend ;
- **Doppler en pause** ;
- pour un transpondeur linéaire, **Dans le transpondeur** (−5 k … +5 k) : où l'on est dans la bande passante ;
- **Poste** et **Rotor** par leur nom, avec une coche verte quand ils sont connectés (un clic mène à leurs réglages) ;
- le panneau **Émission IC-9700** quand le poste est un IC-9700 relié (voir [L'IC-9700 en émission](SatMe-PC-Reglages#lic-9700-en-émission)) ; la petite carte **SatMe-Node** quand un node est associé ; le **Spectre du poste** quand l'option est cochée.

**Le poste suit tout de suite** : changer de satellite suivi réaccorde le poste en CAT aussitôt (sur le milieu de la bande d'un transpondeur linéaire). *Régler le poste même quand le satellite n'est pas visible* (Réglages › Poste et rotor, décoché d'origine) l'accorde avant l'AOS — accord seulement, jamais d'émission. **La molette** (USB, ou de la souris sur les fréquences RX/TX) accorde ; voir [la molette USB](SatMe-PC-Reglages#la-molette-usb-vfo).

### La disposition à ta façon

À la souris, ou au doigt sur une tablette. Gardée dans ce navigateur.

- **Replier un panneau** : un clic sur son titre (▾).
- **Les poignées** : celle entre deux colonnes les élargit ; celle sous le ciel, la carte ou le globe le rend plus haut. Double-clic : la taille d'origine. Les flèches du clavier aussi.
- **⤢** sur l'écran du satellite suivi : les autres colonnes se cachent (encore une fois : elles reviennent).
- **▭** passe *Fréquences (Doppler)* en **compact** : l'émetteur, RX et TX, rien d'autre.
- **⊞ Disposition** (en bas à droite) : les colonnes affichées, les panneaux dépliés, **Rétablir**.

### Le plan du rotor

Avant l'AOS, SatMe prévoit tout le passage : de quel côté de la butée, droit ou **retourné** (un rotor qui monte à 180° suit par-dessus le zénith : az + 180°, 180° − el, sans tour), et s'il le faut le seul moment où le rotor change (retournement, ou **déroulement** : un tour, ~1 min sans réception), joué à la vitesse mesurée du rotor et placé quand le satellite est bas ou caché. Le plan est **dessiné sur le ciel** de Suivi — violet : droit ; ambre : retourné ; rouge pointillé : le changement, avec son heure ; gris : les zones cachées — et dit en une phrase dessous. Le suivi prend la branche du plan d'après l'horloge : plus d'hésitation au bord de la butée. Les réglages (course, butée, 180°, zones cachées, calibration) : [Le rotor](SatMe-PC-Reglages#le-rotor).

<p align="center"><img src="images/pc-rotor-plan.webp" width="49%" alt="Suivi, le ciel de CroCube avant l'AOS (rotor simulé, butée au sud) : le passage passe par la butée, le plan prévoit un déroulement à 21:58 en rouge pointillé ; la zone cachée au sud en gris"></p>

### L'horizon

*Réglages › Ma station › Horizon* : la hauteur des obstacles (toits, arbres, relief) par secteur d'azimut — **Secteurs** 8 × 45° ou 12 × 30°, un nombre par secteur, dessinés vue de dessus —, puis **Enregistrer** (**Tout à 0** vide les champs). Changer le nombre de **Secteurs** ne remet rien à zéro : les obstacles déjà tapés sont **redécoupés** (« redécoupé en 12 secteurs : chacun prend l'obstacle le plus haut de ceux qu'il recouvre ; à vérifier puis enregistrer ») — vérifier les nombres, puis **Enregistrer**. Les passages commencent et finissent alors quand le satellite dépasse les obstacles (l'heure sans obstacle reste en infobulle ✱) ; ceux cachés de bout en bout sont écartés. Même réglage sur le téléphone.

## Enregistrer le son

- **● Enregistrer le son** dans Suivi, Carnet, SSTV et Son, ou la touche **E**, ou la puce **Son** : un WAV au nom du satellite, la source démarrée au besoin.
- **Couper à la fin du passage**, **Enregistrer chaque passage du satellite suivi** (onglet Son), ou les passages du **mode automatique** et des **campagnes SSTV**.
- Un enregistrement arrêté à la main ne repart pas tout seul avant le passage suivant.
- Une carte son qui enregistre garde ses décodeurs quand le récepteur SDR démarre ; le SDR rend en s'arrêtant la carte son qu'il avait prise.
- Les fichiers sont dans `enregistrements/` ; ils servent au [Journal](SatMe-PC-Carnet-et-Journal#journal-des-passages) et au redécodage SSTV.

## L'agenda et le mode automatique

**Où** : Ciel › **Agenda** › sous-onglet **Rendez-vous**.

<p align="center"><img src="images/pc-agenda-auto.webp" width="80%" alt="Onglet Agenda : le mode automatique, les satellites choisis, les passages des 24 h à garder ou écarter, ceux perdus pendant un autre"></p>

- **Agenda** : les rendez-vous (📅 dans la liste des passages de Suivi en ajoute ou en retire un ; l'agenda du téléphone arrive avec sa sauvegarde). *Suivre tout seul le satellite d'un rendez-vous* (cochée). Les passages des campagnes SSTV y sont marqués 🤖, avec **›** pour les ouvrir.
- **Mode automatique : ne manquer aucun passage** : cocher **Actif** ; ajouter des satellites (*Ajouter un satellite : RS-44, SO-50…* puis **Ajouter**, ou **★ favoris** pour tous les favoris) ; **Passages d'au moins N° d'élévation max** ; **Enregistrer le son de chaque passage** (carte son de l'onglet Son). La liste **Passages du mode automatique (24 h)** montre ceux qui seront pris, chacun pouvant être écarté d'une coche.

Ce que fait le mode automatique :

- **5 minutes avant l'AOS**, le satellite du passage devient le satellite suivi : **le poste (CAT, Doppler) et le rotor le suivent** — le rotor va attendre à l'azimut du lever ;
- **le son est enregistré** de 5 s avant l'AOS à 30 s après le LOS, et le passage arrive au **journal**, rejouable avec son son ;
- **deux passages en même temps** : le premier continue, l'autre est marqué « pendant … » ; écarter le premier garde le second ;
- changer de satellite à la main pendant un passage reste possible : le mode automatique ne reprend pas la main avant le passage suivant ;
- la carte dit ce qui manque : poste non connecté, rotor sans « Suivre », carte son arrêtée.

Le même mode est sur le téléphone (*Réglages → Enregistrement / SSTV & NOAA → Mode automatique*).

## Campagnes SSTV : l'auto-pilote

**Où** : Ciel › **Agenda** › sous-onglet **SSTV · auto-pilote** ; l'interrupteur général est aussi dans le **bandeau** (« 🤖 Auto-pilote coupé »).

Un événement SSTV — une série ARISS, un satellite qui envoie ses images quelques jours — s'entre comme un rendez-vous, puis chaque passage assez haut est reçu tout seul.

<p align="center"><img src="images/pc-agenda-sstv.webp" width="100%" alt="Agenda › SSTV · auto-pilote (données simulées) : le formulaire d'une campagne et sa chaîne de réception, l'auto-pilote actif et le prochain passage, l'import d'une affiche, la campagne ARISS SSTV Series 34 sur l'ISS, ses prochains passages prévus, l'historique"></p>

**Créer une campagne** (carte *Campagne SSTV nouvelle*) :

1. **Nom** (« ARISS SSTV Series 34 »), **Satellite** (ISS, UMKA-1…).
2. **Émetteur** du satellite, ou *Fréquence personnalisée…* : la **Fréquence** en MHz (le Doppler est suivi), FM ou NFM (USB ou USB-D pour le SSDV), la largeur en kHz.
3. **Mode SSTV** : *Auto (l'en-tête VIS le dit)* ou un mode.
4. **Début** et **Fin** ; *horaire à confirmer* prend les journées entières.
5. **Élévation** : N° au moins, *préparer N min avant l'AOS* (10° et 2 min d'origine).
6. **Rythme** (« 36 s on / 2 min off », pour mémoire), **Lien** (la galerie, rien n'est envoyé), **Notes**.
7. **Chaîne de réception** : un **Profil** du [Montage](SatMe-PC-Montage-fr#les-fonctions-et-les-profils), ou case par case — **Son** (*Le son du poste (IC-9700 réseau ou carte USB)*, *Le récepteur SDR*, une carte son, *Ne pas toucher au son*), **Poste (CAT, Doppler)** et *le connecter tout seul*, **Rotor suit le satellite** et *le connecter tout seul*, **Enregistrer le son**, **Parquer le rotor après**, **Décodeur SSTV prêt**, **Décodeur SSDV en BLU (SO-127)** (coché de lui-même pour un satellite qui envoie ainsi du SSDV : voir [SSDV](SatMe-PC-SSDV-fr#avec-lauto-pilote--les-campagnes-ssdv) ; le compte rendu du passage dit alors combien de paquets sont arrivés), **Annonce vocale**. *Le connecter tout seul* : le poste seulement par la liaison réseau de l'IC-9700 ou le port USB de l'Icom lui-même ; le rotor seulement par rotctld, ou le contrôleur GS-232 qui était connecté juste avant.
8. **Enregistrer la campagne** (ou **Effacer** le formulaire).

**Importer une affiche** : **🖼 Choisir une image…** (JPEG, PNG, 10 Mo au plus) ou son adresse `https://…` puis **Lire** : l'affiche est lue sur ce PC par **tesseract** (`sudo apt install tesseract-ocr`) ; fréquence, mode, dates, satellite, rythme et lien remplissent le formulaire, **à vérifier** avant d'enregistrer (*Texte lu sur l'affiche* montre ce qui a été lu).

**L'auto-pilote** (case **Actif**, ou la puce du bandeau ; les deux, comme la palette, demandent confirmation avant de l'allumer : « Activer l'auto-pilote SSTV ? … Réception seulement. ») : quelques minutes avant l'AOS de chaque passage assez haut, il prépare la chaîne ; il enregistre de l'AOS à après le LOS, rattache les images reçues à la campagne, puis **remet la réception comme avant**. Pendant le passage, un **bandeau** sous l'en-tête (« 🤖 Auto-pilote : … en cours, LOS … ») avec **Voir** et **■ STOP** (après confirmation).

- **Réception seulement** : il n'émet jamais et ne touche à aucun réglage d'émission. Une émission en cours, la DATV qui tient le récepteur, ou une autre campagne au même moment : le passage est écarté et la raison notée.
- **Campagnes** : chaque ligne avec *active*, **✎** (modifier : le formulaire se remplit) et **✕** (retirer ; son historique reste). **Prochains passages 🤖** et **Historique** (ce qui a été fait à chaque passage, l'enregistrement, les images, ou la raison d'un passage écarté).
- Les passages 🤖 sont aussi dans Suivi, dans l'Agenda et sur la Frise ; la campagne est dans la palette **Ctrl+K**. Les campagnes sont gardées dans `sstv-campagnes.json` et réarmées après un redémarrage.

## Activités à venir : les sources en ligne

**Où** : Ciel › **Agenda** › sous-onglet **Activités à venir** (un compteur ambre sur le sous-onglet quand de nouvelles alertes sont arrivées ; il s'efface à l'ouverture du sous-onglet).

<p align="center"><img src="images/pc-agenda-activites.webp" width="100%" alt="Agenda › Activités à venir : les sources lues (ARISS, AMSAT-UK, AMSAT-F, SatNOGS, écoutes AMSAT), les réglages Prévenir, les dernières alertes ; METEOR-M2-3 et M2-4 vus récemment sur 137,900 MHz ; la série ARISS SSTV 34 de l'ISS sur 437,550 MHz en Robot 36, confirmée par 65 écoutes, en cours, avec les passages de la station et le bouton Préparer la campagne SSTV"></p>

Ce que les satellites vont émettre et que SatMe décode, d'après des sources publiques : la **SSTV de l'ISS** (et d'autres satellites), les **contacts ARISS** avec les écoles (phonie FM), le **SSDV**, les images **METEOR LRPT**. Jamais NOAA APT (arrêtés en 2025).

- **Actif** (coché d'origine) et **Actualiser** (chaque source au plus toutes les 5 min).
- **Les sources**, chacune à son rythme et cochable : l'**agenda ARISS** (toutes les 6 h au plus), les actualités **AMSAT-UK** et **AMSAT-F** (une seule case pour les deux), **SatNOGS** pour METEOR-M2-3 et M2-4 (deux fois par jour ; « vu récemment sur 137,900 MHz », une indication), les **écoutes AMSAT** (toutes les 30 min, seulement pendant une SSTV/SSDV annoncée). Chacune dit quand elle a été lue, ou son erreur. Tout est gardé sur le PC (`activites-cache.json`) : la liste reste hors ligne.
- **La liste**, par jour (et *Vu récemment* en tête) : satellite, type (SSTV, Contact ARISS, SSDV, LRPT), confiance (*annoncé*, *confirmé par écoutes · N*, *vu récemment*), *en cours*, période en heure locale et UTC, fréquence, mode, rythme, **tes passages** pendant l'activité avec leur élévation maximale, sources et liens. Deux sources qui disent la même chose font une seule activité.
- **Prévenir** : *Une nouvelle activité annoncée (une fois)* (un contact ARISS seulement s'il passe ici), *Avant chaque passage utile pendant une activité : N min avant l'AOS* (10), *« Ça émet maintenant »* quand des écoutes AMSAT arrivent. Une bulle en bas à droite de la page (📡, ⏰, 🛰), dite à voix haute si les [annonces](SatMe-PC-Reglages#annonces-vocales) parlent ; les dix dernières dans **Dernières alertes**. Les alertes de [diapo manquante](SatMe-PC-SSTV-fr#options-sstv) passent par le même chemin.
- **Préparer la campagne SSTV** (sur une SSTV annoncée) : ouvre *SSTV · auto-pilote* avec le formulaire rempli (satellite, fréquence, mode, période, rythme, lien) ; **rien n'est enregistré** avant « Enregistrer la campagne ».
- **Activer l'auto-pilote** (sur chaque activité SSTV) : la campagne en un clic. Une confirmation montre le satellite, la fréquence (sans fréquence annoncée : l'émetteur SSTV du satellite), le mode, la période (des jours entiers de 00:00 à 23:59 quand l'horaire est à confirmer ; « dates non annoncées » pour une simple nouvelle), les passages utiles avec l'**Élévation minimale** à partir de laquelle ils comptent — d'origine l'élévation la plus basse du rotor (*Réglages › Poste et rotor*) ou l'élévation minimale de la station, la plus haute des deux ; modifiable, la liste suit — et la chaîne par défaut (sans profil, son du poste, poste et rotor suivis, enregistré, décodé, annoncé). **Réception seulement : rien n'est émis.**
  - **Confirmer** crée la campagne, l'active et **allume l'auto-pilote** s'il était coupé (la confirmation le dit) ; **Modifier avant…** ouvre le formulaire rempli. Un second clic ne crée pas de doublon (il ne reprend que l'élévation confirmée).
  - La carte affiche ensuite **Auto-pilote actif ✓**, le prochain passage reçu, **Suspendre** et **Voir la campagne**. Si l'activité change de dates à une lecture suivante, la campagne suit — sauf si sa période a été modifiée à la main dans *SSTV · auto-pilote* (une activité sans dates n'est jamais déplacée).
  - Un satellite nommé sans son numéro (« UMKA-1 » = « UmKA 1 (RS40S) », « ERMINAZ-2U devient AO-129 ») est cherché dans le catalogue ; sinon la confirmation le fait choisir (les plus probables d'abord) et le choix est retenu (`activites-satellites.json`). Le SSDV, les contacts ARISS et METEOR n'ont pas d'auto-pilote.

## Diplômes

**Où** : Ciel › **Agenda** › sous-onglet **Diplômes**. Les diplômes que la station peut demander — le diplôme ARISS SSTV de chaque session, les certificats annoncés par AMSAT, AMSAT-UK et AMSAT-F, les diplômes permanents (VUCC, DXCC, WAS satellite, AMSAT…) — et où elle en est pour chacun, d'après la galerie SSTV et le carnet. SatMe prépare la demande ; **rien n'est jamais envoyé**. Tout est sur sa page : [Diplômes](SatMe-PC-Diplomes).

## Frise, Sked et Locators

- **Frise** (Ciel › Frise) : les passages des ★ favoris, du satellite suivi et de l'agenda sur une frise de **6 h, 12 h, 24 h ou 48 h** ; 🤖 les passages de l'auto-pilote ; un clic suit le satellite.
- **Sked** (Ciel › Sked) : *Son locator* (IN80, FN31…), le **satellite**, *Il voit au-dessus de N°*, **Chercher** : les fenêtres des 48 h où vous voyez tous deux le satellite (une minute au moins), avec l'élévation maximale de chaque côté. **▶** rejoue une fenêtre sur la carte ou le globe et les deux ciels (⏸, le curseur), **Vidéo** en fait un MP4 à envoyer à l'autre station — voir [Sked](#sked--une-fenêtre-commune-sur-la-carte-ou-le-globe). *Réglages › Services en ligne › Skeds annoncés (hams.at)* montre aussi les skeds annoncés sur hams.at.
- **Locators** (Ciel › Locators) : les locators contactés sur une carte (glisser, molette ; double-clic : recadrer), la liste filtrable (locator, QSO, km, stations), le nombre de locators et de locators à 2 lettres.

<p align="center">
<img src="images/pc-sked.webp" width="49%" alt="Sked : les fenêtres communes avec une autre station, rejouées sur la carte">
<img src="images/pc-carres.webp" width="49%" alt="Locators contactés sur la carte">
</p>

## Sked : une fenêtre commune, sur la carte ou le globe

**Où** : Ciel › **Sked**. Le locator de l'autre station (IN80, FN31…), le satellite, l'élévation au-dessus de laquelle elle le voit, **Chercher** : les fenêtres des 48 h où vous voyez tous deux le satellite (une minute au moins), avec l'élévation maximale de chaque côté. **▶** en rejoue une, avec les deux ciels (*Moi*, *Lui*) ; le curseur et ⏸ la pilotent.

- **Carte** ou **Globe** : la fenêtre rejouée sur la carte (d'origine) ou sur le globe de l'onglet [Orbites](SatMe-PC-Orbites) — les deux stations nommées, la trace du satellite avec en vert la partie où vous le voyez tous deux, son empreinte. Glisser pour tourner, molette pour zoomer, double-clic pour recadrer. Le choix est gardé.
- **Réglages du globe** : le rendu (les six de l'onglet Orbites), la caméra (*les deux stations*, *poursuite du satellite*, *depuis ma station*, *vue du satellite* : la Terre vue à la verticale du satellite — voir [Vue du satellite](SatMe-PC-Orbites#vue-du-satellite)), les détails, les villes et leurs noms, les monuments (leur taille et leurs familles) et les **Traces**.
- **Vidéo** : un MP4 de la fenêtre telle qu'affichée, au format choisi à côté du bouton — **16:9** (1920×1080), **16:9 · 720p** ou **9:16** (téléphone debout) —, sur la carte ou sur le globe avec son rendu, sa caméra et ses réglages : les deux stations nommées (toi en ambre avec indicatif · locator, l'autre avec son locator), le satellite et son empreinte, la trace avec la fenêtre commune en vert, le trait vers chaque station qui le voit, les deux ciels et un bandeau (satellite, date et heures UTC, élévations max, « vous le voyez tous deux », SatMe). Le globe fixe (*les deux stations*, *depuis ma station*) se fait en une dizaine de secondes sur un PC, une à deux minutes sur un Raspberry Pi 4 ; une caméra qui bouge redessine la Terre à chaque image : 30 s à 1 min 30 sur un PC, 5 à 15 min sur un Pi (*Carte ancienne* la plus lente). Il faut ffmpeg.
- **Globe animé (comme à l'écran)** (en Globe) : la vidéo est filmée par le navigateur sur le vrai globe de la page — relief, nuages, monuments, décor animé du dessin animé, le rendu et la caméra des *Réglages du globe* : 24 s du passage puis 3 s de la fenêtre, avec la même bande et les deux ciels. Un panneau montre l'image et l'avancement (**Annuler**) ; **garde l'onglet visible** (≈ 30 s), sinon le navigateur met l'enregistrement en pause. SatMe-PC en fait ensuite un MP4 (H.264) rangé avec les autres ; s'il n'y arrive pas, la vidéo telle qu'enregistrée (WebM ou MP4) se télécharge. Il faut un navigateur récent (Chrome, Edge, Firefox) avec WebGL ; sinon la case est grisée et **Vidéo** fait celle de SatMe.
