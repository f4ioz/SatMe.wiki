🇬🇧 [English version](Release-notes)

# Nouveautés, version par version

Les versions publiées sur Google Play, de la plus récente à la plus ancienne. **SatMe-PC** a ses propres versions (AAAA.MM.NN), publiées sur GitHub : [plus bas](#satme-pc--les-versions-publiées-sur-github). Le [README](https://github.com/f4ioz/SatMe/blob/main/README.fr.md) donne la liste complète des fonctions.

## SatMe-PC : les versions publiées sur GitHub

Chaque version sur [github.com/f4ioz/SatMe/releases](https://github.com/f4ioz/SatMe/releases) : `satme-pc.tar` (Linux), `satme-pc-windows.msi` (installateur Windows), `satme-pc-windows.zip` (Windows, portable), le manuel en PDF (`SatMe-manuel-fr.pdf`, `SatMe-manuel-en.pdf`), `SHA256SUMS`. SatMe-PC montre lui-même ces notes (fenêtre **Quoi de neuf**) et dit quand une version plus récente est publiée.

### SatMe-PC 2026.10.34

[La page de la version](https://github.com/f4ioz/SatMe/releases/tag/satme-pc-2026.10.34) — la publication web vers votre propre site, le SSDV de SO-127, d'IO-86 et des Geoscan, un Journal dont la vidéo suit l'aperçu (son accéléré, bilan de fin), les données de Windows à l'abri, le manuel en PDF.

- **[Publication web](SatMe-PC-Publication-web)** (module facultatif, **décoché d'origine**, qu'aucun profil n'active) : SatMe-PC envoie ce que vous choisissez — images SSTV et SSDV, planches, rapports, contacts, vidéos du journal, passages FT8/FT4 — à **une adresse de votre site** (PHP, WordPress, un petit serveur Python…) ou **dans un dossier** de ce PC (site statique, Nextcloud, Syncthing, miroir rsync ou FTP). **Tester** d'abord, puis chaque genre **Sur clic** (d'origine), **Automatique** ou **Jamais**. Une **API documentée et versionnée** (v1), des récepteurs prêts à l'emploi en PHP et en Python. **En direct**, en option et partie par partie : auto-pilote, spectre QO-100, image DATV, FT8/FT4, satellites favoris, diplômes ; le site ne se connecte jamais à la station.
- **[SSDV](SatMe-PC-SSDV-fr)** : celui de **SO-127 (HADES-SA)** décodé en BLU (*Télémesure › SSDV en BLU*, l'IC-9700 en USB-D ; **Capturer les bits**, **Relire** un WAV, **Essai**), celui d'**IO-86** par l'AFSK 1200 de son répéteur, les images des satellites **Geoscan** ; les images SSDV des trois derniers jours dans *SSTV › Images* ; les **campagnes SSDV** de l'auto-pilote. Vérifié sur des signaux fabriqués : à confirmer sur un vrai passage.
- **Fréquences (Doppler)** : [tous les émetteurs actifs](SatMe-PC-Passages-et-Agenda#suivi--les-passages-et-le-satellite-suivi) avec leur fréquence et le mode que prend le poste (SSDV, FSK lente, GENESIS FSK : **USB-D**) ; **Autre fréquence…** pour taper la sienne, corrigée du Doppler et gardée pour ce satellite.
- **[Journal](SatMe-PC-Carnet-et-Journal#un-passage-ou-plusieurs--le-même-éditeur)** : **la vidéo suit exactement l'aperçu**, et sa **durée est annoncée** ; trois vitesses nommées par où elles s'appliquent — **Hors passage** (avant l'AOS et après le LOS, même pour un seul passage), **Pendant le passage**, **Image ou contact** ; *Options › Son* : **Son accéléré** (jusqu'à ×4, la hauteur gardée, seulement là où quelque chose est entendu) et **Sauter les silences** ; un **bilan de fin** (chiffres, trajectoire, images en grille à leur taille) et sa **Durée du bilan**.
- **[SSTV](SatMe-PC-SSTV-fr)** : les numéros des diapos de la **série 33** lus (« SLIDE 6/12 », jaune et fin), le numéro de série aussi ; **Relancer l'analyse** sur les seules images de l'événement de la planche ou sur toutes ; l'**encart du satellite suivi** à côté de l'image en direct (ciel, petit globe, AOS/TCA/LOS).
- **[FT8/FT4](SatMe-PC-FT8-FT4-fr)** : la carte **Passages FT8/FT4 sur le site** (avec la Publication web).
- **[Windows](Installer-SatMe-PC#sous-windows--les-données-à-labri)** : une mise à jour par le MSI **n'efface plus rien** ; installé, SatMe-PC garde ses données dans `%APPDATA%\SatMe`, jamais dans le dossier du programme. **Avant d'installer celle-ci** par-dessus la 2026.10.33 ou plus ancienne, copiez ailleurs un dossier `donnees` posé dans le dossier du programme.
- **« Locator »** au lieu de « carré » (l'onglet **Locators**, « 37/100 locators »…) et **« pylône »** au lieu de « mât », partout.
- **[Le manuel en PDF](SatMe-PC-fr#le-manuel-en-pdf)** joint à chaque version ([français](https://github.com/f4ioz/SatMe/releases/latest/download/SatMe-manuel-fr.pdf), [anglais](https://github.com/f4ioz/SatMe/releases/latest/download/SatMe-manuel-en.pdf)) ; **⤓ Télécharger le manuel (PDF)** en haut du manuel intégré (F1).

### SatMe-PC 2026.10.33

[La page de la version](https://github.com/f4ioz/SatMe/releases/tag/satme-pc-2026.10.33) — FT8 / FT4 en émission, les diplômes, le Sked sur le globe, la vue du satellite, la DATV pour pointer, l'échelle des satellites du SDR.

- **[FT8 / FT4 en émission](SatMe-PC-FT8-FT4-fr)** (onglet **FT8/FT4**, carte **Émission FT8/FT4**) : par l'IC-9700 que SatMe tient déjà, en terrestre ou par un transpondeur linéaire (RS-44, QO-100) avec le Doppler. **Double-clic sur une ligne** pour répondre, **📣 Appeler CQ**, Tx1–Tx6 modifiables, séquence automatique jusqu'à RR73/73, **✓ Noter le QSO**. **Pas de QSO sans opérateur** : un QSO ne commence que par ton geste, un chien de garde de présence (3 min) arrête l'émission, **■ Arrêter l'émission** et **Échap** toujours là ; refus si l'horloge dérive. **Mode données (USB-D)** mis tout seul pendant l'émission armée, le mode d'avant remis à l'arrêt. L'onglet tient sur une page ; en réception, « R-12 », les reports sur deux chiffres et le texte libre sont lus.
- **SSTV** : le **compte à rebours de la prochaine image** (anneau, « Prochaine image dans 1:24 », 🔔 bip 5 s avant) ; une image **n'est plus coupée en deux** quand la synchro se perd au milieu, **⧉ Réunir** / **↶ Séparer** pour celles d'avant.
- **🤖 Auto-pilote dans les listes** : un passage qu'une campagne SSTV va recevoir porte un 🤖 à côté de son heure (Suivi, bandeau, Agenda, Orbites).
- **Journal › décodages FT4 / FT8 sur le rejeu** (*Options › Décodages FT4/FT8*) : un cadre posé sur la vue, à placer et dimensionner, repris par la vidéo (16:9 et 9:16) avec les vrais drapeaux ; **Redécoder depuis l'enregistrement**.
- **Sked sur le globe** : la fenêtre commune rejouée aussi sur le globe d'Orbites (rendus, caméras, **Réglages du globe**), sa **vidéo** sur la carte ou le globe en **16:9 ou 9:16**, et **Globe animé (comme à l'écran)** filmé par le navigateur.
- **Orbites** : la caméra **Vue du satellite** (aussi dans le Sked et le Journal), le curseur **Traces**, **📺 ISS en direct** (vidéo NASA, source trouvée toute seule), le logo en plein écran ; le **Tableau** : fiches jamais coupées, en *Vitrine* le globe à côté de l'encart (taille et côté réglables) et plus de « venez écouter » d'office, le globe déplaçable.
- **[Agenda › Diplômes](SatMe-PC-Diplomes)** : les diplômes à obtenir (ARISS SSTV, certificats AMSAT, VUCC, DXCC, WAS…) comparés aux images et au carnet, alertes, **Préparer la demande** — rien n'est envoyé.
- **Agenda › Activités à venir › Activer l'auto-pilote** : une campagne SSTV créée et activée en un clic, à partir de l'élévation la plus basse du rotor (ou l'élévation minimale de la station), modifiable dans la confirmation ; réception seulement.
- **DATV, réception** : **Pointage** (MER en très gros, tendance, maximum, son), **historique** de qualité, **niveau** d'après les AGC, **calage auto sur la balise**, **Mon spectre** (un SDR sur la même tête), réglages LongMynd et décodage tolérant ; sous-titres : **traduction parlée**, **affichage** réglable, **résumé** de la station reçue.
- **DATV, émission** : **créneaux** libres ou occupés, **résumé du signal**, **Tester l'encodeur**, source **Horloge en direct**, **rampe** du gain et **puissance calibrée** par débit.
- **SDR** : l'**échelle des satellites** entre le spectre et la cascade (Doppler compris, clic pour suivre, Ctrl + molette pour la correction). **Convertisseurs et transverters** : une table par bande et par appareil ; **Calibrer la clé SDR…** et **Aligner…** un transpondeur.
- **Télémesure › Images SSDV** complétées sur **plusieurs passages**, gardées sur le disque, **Importer des paquets…**.
- **Réglages › Services en ligne › Site web** : la première façon d'envoyer images, planches, rapports, contacts et vidéos à son site ; devenue la [Publication web](SatMe-PC-Publication-web) dans la 2026.10.34.

### SatMe-PC 2026.10.32

[La page de la version](https://github.com/f4ioz/SatMe/releases/tag/satme-pc-2026.10.32) — QO-100 en émission bande étroite, la polarisation d'antenne, la démonstration, la légende compacte des vidéos, la DATV plus sûre.

- **[QO-100, émission bande étroite](SatMe-PC-QO-100-fr)** (cockpit › sous-onglet **Émission**) : l'ADALM-PLUTO en direct sur 2,4 GHz en BLU (micro du navigateur, ou une carte son pour FT8 depuis WSJT-X) et en CW, son oscillateur garé sous le transpondeur, le plan de bande AMSAT-DL par mode, PTT avec chien de garde 2 s et minuterie, essai sur charge à chaque démarrage, coupure si LEILA est entendue ; profils **Fixe / Portable** (PIRE estimée, puissance conseillée) ; l'**IC-9700 + convertisseur** avec son OL mesuré sur sa propre descente.
- **[Polarisation d'antenne](SatMe-PC-Polarisation-fr)** (nouveau module) : un boîtier ESP32 en USB commande un commutateur WiMo (V, H, droite, gauche) ; **Suivi › Polarisation**, le profil à l'AOS, **Sonder H/V** et ce que ça apprend ; un **ESP32 virtuel** pour tout essayer.
- **[Démonstration](SatMe-PC-Demo-fr)** : `satme --demo`, une station fictive (QF4DMO) ; l'archive `satme-demo.tar.gz` pour une VM ou un Raspberry Pi.
- **Journal, vidéo 16:9** : la légende ne prend plus que 19 % de l'image, en trois colonnes.
- **DATV** : sous-titres comme à la télé, rien de coupé ; les indicatifs lus dans l'image suivent la station (**Vus avant**) ; les listes le plus récent en haut ; **Essayer aussi** d'autres débits, **Relance automatique**, la **Marge (D)**.

### SatMe-PC 2026.10.31

[La page de la version](https://github.com/f4ioz/SatMe/releases/tag/satme-pc-2026.10.31) — un seul éditeur dans le Journal (16:9 ou 9:16), Orbites en direct, le tableau et sa Vitrine, les fiches des satellites avec photo, les modules.

- **Journal : un seul éditeur, pour un passage comme pour plusieurs.** Une session regroupe des passages ; un passage ouvert, c'est une session d'un passage. Même aperçu, mêmes onglets (**Moments**, **Options**, **Fabriquer**, **Ajouter**), mêmes réglages, mêmes fichiers. Le ciel et la carte montrent les passages l'un après l'autre, le globe tous ensemble. **🌍 Plusieurs passages** en tête d'un passage, **Ouvrir seul** depuis plusieurs.
- **Format écran 16:9 ou téléphone 9:16** : le cadre est dessiné sur l'aperçu (*Fabriquer*) ; l'**image SSTV** et les **incrustations** se placent à la souris ou au doigt, et la vidéo, le GIF et l'image les reprennent à la même place.
- **Commencer avant l'AOS, finir après le LOS** (0 à 30 min) : on voit arriver le satellite, sur la page comme dans les fichiers.
- **Deux zooms** (de loin hors des passages, de près pendant), la caméra passe de l'un à l'autre en douceur ; **satellites en plus** (favoris, avec leurs taches au sol en option) ; la lecture ralentit à l'approche d'un passage ou d'une image.
- **L'aperçu est le fichier** : la page joue aux vitesses de la vidéo (×20 dans un passage, temps réel avec le son là où un contact est entendu ; vitesse ×1 pour écouter tout le passage) et montre ce qui est coché pour la vidéo (RX, S-mètre, fiche du correspondant, cartes d'ouverture, du passage suivant, mosaïque).
- **Exports** d'un passage ou de plusieurs : vidéo MP4 avec le son des contacts, GIF animé, image du moment, son WAV (bout à bout), fichiers des passages dans un ZIP.
- **Orbites toujours à l'heure présente** : en ouvrant l'onglet ou le tableau, on est à ×1, jamais en pause ni sur un passage rejoué. La vue **Passage** suit **en direct** le passage en cours, sinon le prochain avec son compte à rebours (**▶ Rejouer en accéléré** reste à un clic).
- **⛶ Tableau** : Orbites en plein écran, six **thèmes** — *Dessin animé* (le globe tourne seul), *Classique radioamateur* (carte à plat, ligne grise), *Nuit*, *Rétro*, *Pédagogique* (bulles qui viennent une à une, fiches, « Le savais-tu ? ») et **Vitrine** pour un stand ou un forum des associations (grandes cartes qui tournent seules : « l'ISS passe au-dessus de nous dans 12 min — venez écouter ! », photo d'un satellite, le radioamateur en quatre phrases, le club et son lien en QR code). Panneaux au choix : heure, prochains passages, satellite choisi, station, lever et coucher du Soleil, **Lune**, météo spatiale, bandeau.
- **Fiches des satellites avec une vraie photo** (sous la liste d'Orbites, panneau du tableau) : pays, lancement, mission, orbite, anecdote, fréquences, résumé Wikipédia ; photo libre (auteur et licence affichés) demandée une fois à Wikimedia Commons puis gardée, un dessin sans Internet.
- **Près de 250 monuments**, dessinés selon leur famille : *aucun / principaux / tous*, **Types ▾** et **Taille** (petite à très grande).
- **Suivi à ta façon** (souris ou doigt) : panneaux **repliables**, **poignées** pour élargir les colonnes et grandir le ciel / la carte / le globe, *Fréquences* en **compact**, **⊞ Disposition**.
- **Modules** (Réglages › Modules) : coche ce qui t'intéresse — QO-100, DATV, SSTV, SDR, FT8, APRS, METEOR, avions, navires… — ou prends un profil. Un module décoché quitte le menu, ses réglages et la barre d'état. À la mise à jour, tout reste coché.
- **Nouvelle version** : sa fenêtre s'ouvre d'elle-même, une fois par version. **Portable** s'affiche dans le bandeau quand SatMe-PC tourne depuis son dossier `donnees`. Le bandeau de l'**auto-pilote SSTV** compte l'AOS et le LOS à la seconde.

### SatMe-PC 2026.10.30

[La page de la version](https://github.com/f4ioz/SatMe/releases/tag/satme-pc-2026.10.30) — les orbites en 3D, les sessions du journal, la molette en relais, SatMe-PC portable.

- Nouvel onglet **Orbites** (espace *Ciel*) : la **Terre en 3D** avec tes satellites favoris (ou ceux cochés dans *Tous*) sur leur orbite, leur **empreinte** au sol et un trait vers la station quand ils sont levés. Six rendus (*Réaliste*, *Dessin animé* d'origine, *Hologramme*, *Globe à points*, *Radar rétro*, *Carte ancienne*) ; le satellite choisi se distingue (anneau, ★, orbite épaisse) ; le temps de ×1 à ×1200. Voir [Orbites](SatMe-PC-Orbites).
- **Détails** (simples, normaux, riches) : villes, relief ombré, et sur le dessin animé des **montagnes** sur les vrais sommets (relief ETOPO1 de la NOAA), des **monuments**, des bateaux, en riche des baleines, des forêts et des manchots. **Villes** : toutes, les **capitales** (nom, **drapeau** ou les deux), ou aucune. **Contacts** du carnet en points, avec l'indicatif, ou en carrés locators.
- *Carte 2D* : les mêmes satellites à plat, empreintes, trace au sol, jour et nuit. *Passage* : les passages des 36 prochaines heures, **▶ Jouer le passage** en accéléré (AOS, culmination, LOS, ciel, élévation, azimut, distance, Doppler), trois caméras et une **hauteur** réglable.
- Onglet *Suivi* : un bouton **Globe** à côté de *Ciel* et *Carte*.
- **Journal** : une vue **Globe** rejoue le passage autour de la Terre, les contacts à leur heure (station → satellite → correspondant), les images SSTV près de la station ; le globe se **déplace** en le glissant, et la vidéo le garde où il est. Image, GIF et vidéo en vue Globe. Voir [La vue Globe](SatMe-PC-Carnet-et-Journal#la-vue-globe).
- **Journal › 🌍 Session** : un satellite et deux dates, tous ses passages animés à la suite sur le globe (passages enchaînés ou temps continu), trois vitesses (hors passage, pendant le passage, sur une image ou un contact), la frise de la session, les images SSTV qui arrivent une à une ; **▶ Animer la session de l'événement** depuis un passage ; la **vidéo de la session** (carte d'ouverture, passages, cartes entre eux, mosaïque des images). La taille des textes des vidéos se règle, et leur légende donne l'AOS, la TCA et le LOS. Voir [Session](SatMe-PC-Carnet-et-Journal#session--plusieurs-passages-animés).
- **Molette en relais** : la molette USB branchée sur un autre PC accorde ta station à distance (*Réglages › Interfaces › Molette USB › Relais vers une autre station* : l'adresse et le mot de passe de la station, qui sert une fois et n'est jamais gardé). **Molette sous Windows** : les touches de volume sont lues aussi, et peuvent être capturées. Voir [La molette USB](SatMe-PC-Reglages#la-molette-usb-vfo).
- **SatMe-PC portable** : un dossier `donnees` à côté du programme garde tous les réglages et fichiers, rien n'est écrit ailleurs sur le PC. Voir [SatMe-PC portable](Installer-SatMe-PC#satme-pc-portable-sur-une-clé-usb).
- Tout est calculé dans le navigateur, sans Internet.

<p align="center"><img src="images/pc-orbites-globe.webp" width="49%" alt="L'onglet Orbites : la Terre en dessin animé, l'ISS choisie et les favoris"> <img src="images/pc-journal-session.webp" width="49%" alt="Journal, Session : quatre passages de l'ISS animés sur le globe"></p>

### SatMe-PC 2026.10.29

[La page de la version](https://github.com/f4ioz/SatMe/releases/tag/satme-pc-2026.10.29)

- **Planche SSTV stylée**, comme l'affiche d'une série ARISS : dans *Textes*, **Titres stylés** (*Série ARISS*, *Néon rétro*, *Écusson doré*, *Titre chrome*, ou *Titre simple* pour revenir) habille le titre en un clic, le numéro tiré du nom de l'événement ; chaque texte reste modifiable.
- Pour chaque texte : une **Police** (sept polices libres livrées avec SatMe : Orbitron, Exo 2, Audiowide, Russo One, Michroma, Bungee, Monoton), un **Effet** (contour, relief, néon, chrome, or, dégradé), la **Seconde couleur**, l'**Italique**, les **Filets lumineux**, l'**Espacement des lettres**.
- *Décor* : le **Cadre des images** (*Fin, blanc*, *Arrondi, ombré*, *Néon* et sa couleur) ; sept nouveaux fonds, cinq photos NASA (l'ISS au-dessus de la Terre et devant la Terre, ses panneaux solaires, la Terre de nuit, la nébuleuse du Papillon W40) et deux dessinés (*Nébuleuse*, *Orbite*).
- **+ Affiche ISS** : une planche stylée toute prête, fond NASA, titre chrome et néon, douze cases au cadre néon. Voir [La planche stylée](SatMe-PC-Planche#la-planche-stylée).
- Avec moins d'images sur la planche, les cases se placent entre le titre et les textes du bas, plus jamais par-dessus.

<p align="center"><img src="images/pc-planche-affiche.webp" width="100%" alt="La planche Affiche ISS : « SSTV » en chrome, « SÉRIE » en néon, « 34 » en chrome, douze cases au cadre néon sur l'ISS au-dessus de la Terre ; à droite les Titres stylés"></p>

### SatMe-PC 2026.10.28

[La page de la version](https://github.com/f4ioz/SatMe/releases/tag/satme-pc-2026.10.28) — le démarrage et les mises à jour.

- **Configuration rapide** au premier lancement : indicatif et nom, locator (vérifié) ou latitude et longitude (le carré calculé sans Internet), élévation minimale, heure UTC ou locale, langue, accès depuis le réseau et port, en quatre étapes ; **Passer** à tout moment. Toujours dans *Réglages › Démarrage*. Voir [La configuration rapide](SatMe-PC-Prise-en-main#la-configuration-rapide).
- **Quoi de neuf** : une fois après une mise à jour (jamais sur une installation neuve) ; ensuite dans l'aide (**?**), la palette (**Ctrl K**) et *Réglages › Démarrage*.
- **Nouvelle version disponible** : SatMe-PC regarde une fois par jour la dernière version publiée sur GitHub ; un badge **⬆ 2026.10.NN** en haut, ses notes, la page de la version et le bon fichier (`.msi` sous Windows, `satme-pc.tar` sous Linux), **Masquer**. Rien n'est téléchargé ni installé tout seul ; se coupe dans *Réglages › Démarrage › Mise à jour*. Voir [Une nouvelle version](SatMe-PC-Prise-en-main#une-nouvelle-version).
- **Réglages › Démarrage** : *Accès depuis le réseau* (`--reseau`), *Port* (`--port`) et *Dossier des données* (`--dossier`) se règlent dans la page, avec d'où vient chaque valeur ; gardés dans `satme-pc.properties`, pris en compte au prochain démarrage, **⟳ Redémarrer SatMe-PC** quand le lanceur le permet. La ligne de commande passe toujours avant ; nouvelle option `--local`. Changer de dossier des données : copier ses données ou commencer vide, l'ancien jamais effacé. Voir [Options de démarrage](SatMe-PC-Reglages#options-de-démarrage).
- **Déploiement** (*Réglages › Sauvegarde*) : les réglages et les options de démarrage dans un fichier, sans les secrets (sauf case cochée), importé sur un autre PC après un aperçu réglage par réglage ; `satme-pc.service` (systemd) ou `SatMe-PC-demarrage.cmd` (Windows) pour lancer SatMe-PC avec la session, à installer soi-même. Voir [Déploiement](SatMe-PC-Reglages#déploiement).
- **Installation guidée** (`installe-satme.sh`) : la case *Page ouverte aux autres machines du réseau* écrit dans le fichier de démarrage, et `lance-satme.sh` y lit le port ; relancer le script pour refaire les lanceurs. Voir [Installer SatMe-PC](Installer-SatMe-PC#le-plus-simple--linstallation-guidée).

<p align="center"><img src="images/pc-demarrage-configuration-rapide.webp" width="49%" alt="La fenêtre Configuration rapide, première étape"> <img src="images/pc-demarrage-nouvelle-version.webp" width="49%" alt="Le badge 2026.10.29 et sa fenêtre Nouvelle version disponible"></p>

### SatMe-PC 2026.10.27

[La page de la version](https://github.com/f4ioz/SatMe/releases/tag/satme-pc-2026.10.27) — le détail de chaque point est dans [En cours](#en-cours-après-la-2083), plus bas.

- **SSTV, la galerie par diapo** : les copies d'une même diapo ensemble, une note de 0 à 100 par image, le numéro lu au bas des diapos ARISS ; **Brute | Corrigée | Fusion** dans la visionneuse — l'image reçue n'est jamais modifiée. Voir [SSTV](SatMe-PC-SSTV-fr#les-images).
- **Le décodeur SSTV** plus solide : chaque image **re-décodée à la fin** depuis son propre son (gardée seulement si elle est mieux notée) ; le décodeur en direct ne se piège plus après un moment bruité.
- **Planche SSTV** liée à son événement, *Remplir par diapo*, la version de chaque case, le **rapport de l'événement** en page web ou en PDF avec le dessin du Montage. Voir [Planche SSTV](SatMe-PC-Planche).
- **Journal** : les versions SSTV et les éléments du rapport dans les images, GIF et vidéos du passage ; *Supprimer* un passage.
- **Options SSTV** : qualité de réception en direct, alerte de diapo manquante, son de chaque passage et sa rétention, image QSL, pack du diplôme ARISS.
- **Montage** : plusieurs plans de la même station. **Rotor** : *Calibrer le rotor…*, un assistant pas à pas (K3NG) et une correction logicielle. Voir [Calibrer le rotor](SatMe-PC-Reglages#calibrer-le-rotor).

## En cours (après la 20.83)

Sur la branche principale, pas encore dans une version publiée pour le téléphone. Côté PC, ces nouveautés sont dans [SatMe-PC 2026.10.27](#satme-pc-20261027) (et les versions de SatMe-PC d'avant).

- **Le guide de SatMe-PC** refait en douze chapitres — chaque fonction et où cliquer : [Guide de SatMe-PC](SatMe-PC-fr) ; aussi en un manuel PDF.
- **Activités à venir** (*Agenda › Activités à venir*) : la SSTV de l'ISS et d'autres satellites, les contacts ARISS, le SSDV, METEOR, lus dans l'agenda ARISS, les actualités AMSAT-UK et AMSAT-F, SatNOGS et les écoutes AMSAT ; tes passages pendant chaque activité ; des alertes (nouvelle activité, passage utile, « ça émet maintenant ») ; **Préparer la campagne SSTV** en un clic. La SSTV de l'ISS est sur 437,550 MHz FM en Robot 36. Voir [Activités à venir](SatMe-PC-Passages-et-Agenda#activités-à-venir--les-sources-en-ligne).
- **SSTV, la galerie par diapo** : les copies d'une même diapo ensemble, une **note** de 0 à 100 par image, le numéro lu au bas des diapos ARISS (badges « 2/12 », « 2/12✎ », « ≈2/12 »), **⟳ Relancer l'analyse** ; la carte **Diapos de la série** (reçues, manquantes, horaire ajusté, passages à venir et diapos attendues). Voir [SSTV](SatMe-PC-SSTV-fr#les-images).
- **SSTV, l'image corrigée** : **Brute | Corrigée | Fusion** dans la visionneuse, re-décodée depuis son enregistrement, taches retirées, copies fusionnées — l'image reçue jamais modifiée. **Options SSTV** : qualité de réception en direct (niveau, synchro, S/B, note estimée), alerte de **diapo manquante attendue**, le son de chaque passage SSTV et sa **rétention** (rien n'est supprimé d'origine), **image QSL**, **pack du diplôme ARISS**. Voir [SSTV](SatMe-PC-SSTV-fr#image-corrigée--re-décodée-nettoyée-fusionnée).
- **Planche SSTV** : son **événement** (campagne, activité ou série de la galerie), **Remplir par diapo** strictement par place, la **version de chaque case** (Auto, Reçue, Corrigée, Fusion), un modèle exporté et importé en fichier **.satme-planche**, le **rapport de l'événement** en page web ou en **PDF A4**. Voir [Planche SSTV](SatMe-PC-Planche).
- **Le rapport de l'événement dessine la chaîne de réception** : avec *Ajouter la chaîne de réception*, **Chaîne : Dessin du montage** (d'origine) ou **Chaîne simple**, et le plan choisi (d'origine, celui qui dessine le mieux la réception SSTV de l'événement) — dessiné comme *Station › Montage*, allumé pour ce que le pilote met en place, avec tes photos détourées là où *Photo à la place du dessin* est cochée ; en page web comme en PDF, les fonctions sous le matériel à l'impression. Le logo SatMe en tête du rapport et de chaque page du PDF (aussi sur le téléphone, dont le rapport garde la chaîne simple). Voir [La chaîne de réception dessinée](SatMe-PC-Planche#la-chaîne-de-réception-dessinée).
- **Journal, les images SSTV et les éléments du rapport** (*Fabriquer*, gardés avec le passage) : la **version par défaut du passage** — Brute (reçue) d'origine, Auto (meilleure note), Corrigée, Fusion — puis image par image, **Créer la fusion**, **Marquer corrigée/fusion** ; les **éléments du rapport** de l'événement (montage de réception, grille des diapos, ciel du passage, profil d'élévation, bilan SSTV, planche de l'événement, logo SatMe), chacun **incrusté** et placé à la souris et/ou en **carte** dans la vidéo et le GIF, tous décochés d'origine ; le **Rapport du passage** montre la version choisie. Sur le téléphone aussi (*Partager*), chaque élément à sa place d'origine. Voir [Images SSTV et éléments du rapport](SatMe-PC-Carnet-et-Journal#images-sstv-et-éléments-du-rapport).
- **SSTV, le décodeur** : **Re-décoder chaque image à la fin** (cochée d'origine, PC et téléphone) — chaque image re-décodée de son propre son en arrière-plan, la version corrigée gardée seulement si elle est mieux notée, l'image reçue jamais modifiée ; le décodeur en direct ne se piège plus après un moment bruité ou un saut du son ; le re-décodage recale les grands sauts du son ; moins de grain coloré sur les images faibles. Sur 42 images ISS de la série 34 (une station, Robot 36) : note moyenne 82,8 → 90,2 ; voir la [comparaison avec OscarWatch et QSSTV](SatMe-PC-SSTV-fr#comparaison-avec-dautres-décodeurs).
- **Corrections et retouches de SatMe-PC** :
  - *Planche* : un bouton **Supprimer** (après confirmation ; les images SSTV restent dans la galerie, aussi sur le téléphone) ; l'indicatif, le locator et les dates tapés dans **Textes** gardés avec la planche (aperçu, PNG, SSTV, rapport — pas dans un modèle exporté) ; **+ Case** s'arrête à 60 ; l'image d'une série ARISS (JPEG, PNG) déposée sur la page devient un modèle ; **Remplir par diapo** suit le filtre de satellite et le vrai nombre de diapos de la série ; les mots du PC (pas du téléphone), et « tu ».
  - *Journal* : **Supprimer** un passage (seule son entrée : enregistrements, images SSTV et contacts restent) ; les options gardent dans ce navigateur seulement ce que tu changes, le reste suit les réglages du journal de la station ; *Fichier du passage avec ses contacts* décochée est respectée ; l'*Image de ce moment* nommée `…_moment.png` ; un contact refusé dit pourquoi.
  - *Visionneuse SSTV* : **⟳ Redécoder en nouvelle image** et **⟳ Version corrigée depuis l'enregistrement** (nommés à part) ; la liste **Diapo** suit le nombre de diapos de la série ; la suppression nomme le son, le GIF, la version corrigée et la marque « à garder » ; une QSL ou un pack ARISS refusé le dit dans la page. *Options SSTV* : « écrire « reçu avec SatMe » ».
  - *Raccourcis* : sur le Montage, **E** ne fait que « Modifier » ; **Échap** relâche aussi le PTT de l'IC-9700. *Horizon* : changer le nombre de secteurs redécoupe les obstacles au lieu de les effacer. *Montage* : **Tout remplacer** prévient que les pièces, câbles et photos sont effacés. *Agenda* : **Actif** demande confirmation. Les tailles s'écrivent « 12,3 Mo ».
- **Montage** : **plusieurs plans** de la même station, *Afficher le plan de ce qui tourne*, la **chaîne détectée** gardée comme plan ; les décodeurs nourris par le son du poste allument le poste. Voir [Montage](SatMe-PC-Montage-fr#plusieurs-plans).
- **Rotor** : **Calibrer le rotor…**, un assistant pas à pas (les calibrations O2, F2, O, F du contrôleur à la manière du firmware K3NG, une vérification à l'inclinomètre et à la boussole), et une **correction logicielle** par axe. Voir [Calibrer le rotor](SatMe-PC-Reglages#calibrer-le-rotor).
- **Journal** : l'image SSTV de la vidéo déplacée et dimensionnée à la souris. **DATV** : la bande large de la station sol par Internet, avec **ma réception** superposée (le MER du MiniTiouner face au niveau de la station sol).
- **SatMe-Node dans SatMe-PC** : une page **Station › SatMe-Node** — santé du Pi (température et bridage, charge, mémoire, microSD, réseau et flux I/Q, cartes USB), **rôle de chaque carte** (réception DATV, récepteur SDR, émetteur), services, version face à celle du PC, journal ; **redémarrer ou éteindre le Pi**, après confirmation. Le SDR du node comme récepteur du PC, son émetteur (décoché au départ, autorisé seulement sur le node) ; le Montage dessine le node et propose le câblage d'un LNB Twin. Le guide d'installation refait : quel Pi pour quelles cartes, LNB Twin, bladeRF et Pluto, Java sur Debian 13. Voir [SatMe-PC › SatMe-Node](SatMe-PC-DATV-fr#satme-node--son-sdr-son-émetteur-sa-santé) et [Installer SatMe-Node](Installer-SatMe-Node).
- **DATV** : l'alimentation LNB du node gardée quand on change de station, depuis le PC comme depuis le téléphone ; SatMe-PC retrouve seul un node qui reçoit. Sur le téléphone, les stations de la bande large à recevoir d'un toucher et l'image en plein écran (voir [QO-100](QO-100-fr#la-datv-par-un-satme-node)) ; sur le PC, **Émis | Reçu** : l'image émise à côté de l'image reçue, chacune agrandie.
- **Planche SSTV** : moins d'images que le modèle, choisies et rangées, disposées le plus grand possible ; une seule copie de chaque diapo d'une série envoyée en boucle ; un onglet **Décor** : un fond (intégré, quatre images NASA ou la vôtre, ajustée à la planche) et jusqu'à trois écussons glissés et redimensionnés, leur contour enlevé. Sur le téléphone et sur le PC. Voir [Images SSTV](Images-SSTV#planche-sstv).
- **Activités à venir, téléphone** : les trois alertes (nouvelle activité, avant chaque passage utile, « ça émet maintenant ») sont **coupées par défaut** — plus de notifications imposées après une mise à jour ; à allumer dans *Activités à venir*, rubrique *Prévenir*. Celles que tu avais allumées toi-même restent allumées.
- **L'IC-9700 émet depuis SatMe-PC** : PTT tenu (un seul client, 2 s de garde, minuterie), le micro de la page vers le poste (carte son USB ou réseau), puissance plafonnée ; HTTPS pour la page ouverte d'une autre machine. Voir [SatMe-PC › L'IC-9700 en émission](SatMe-PC-Reglages#lic-9700-en-émission).
- **SSTV** : une image finit quand il ne reste que le bruit FM ; les images nommées d'après le son qui les a faites (QO-100 quand c'est la clé sur QO-100) ; le satellite d'une image corrigé depuis la visionneuse.
- Corrigé : les contacts d'un passage ne se dessinent plus les uns sur les autres dans le carnet.
- **Planche SSTV stylée** (téléphone et poste de commande ; côté PC, dans la [SatMe-PC 2026.10.29](#satme-pc-20261029)) : **＋ Affiche ISS**, **Titres stylés**, la police et l'effet de chaque texte, le cadre des images, sept nouveaux fonds. Voir [Images SSTV](Images-SSTV#planche-sstv).

<p align="center">
<img src="images/pc-satme-node.webp" width="100%" alt="SatMe-PC, Station › SatMe-Node : la santé du Pi, les rôles des cartes, les services avec Redémarrer le Pi et Éteindre le Pi, la version, le journal">
</p>
<p align="center">
<img src="images/pc-planche-decor.webp" width="58%" alt="La planche dans SatMe-PC, onglet Décor : six images de l'ISS ajustées en grand sur un modèle de douze cases, le fond NASA « Lueur de la Terre », l'écusson de l'Expédition 75, contour enlevé">
<img src="images/pc-datv-emis-recu.webp" width="40%" alt="DATV, Émis | Reçu (états simulés pour la capture) : la mire émise à gauche, l'image reçue à droite, MER 7,4 dB">
</p>

## 20.83 (bientôt sur Google Play)

- **CAT** : le poste se cale aussitôt sur le nouveau satellite (linéaire ou FM). Voir [Pilotage du poste (CAT)](Pilotage-CAT).
- **Rotor** : le passage planifié avant l'AOS, retournement à 180° plutôt que le grand tour. Voir [Rotor](Passages-et-suivi#rotor).
- **Carnet** : le satellite noté d'après le poste ; satellite, date et heure modifiables ; indicatifs composés (EA3/M5JFS) et drapeaux. Voir [Carnet de trafic](Carnet-de-trafic).
- **QO-100** : le calage sur la balise suit un LNB qui dérive ; FT8 tolère la dérive. Voir [QO-100](QO-100-fr#un-lnb-qui-dérive).
- **SatMe-PC** : nombreuses nouveautés (Montage, IC-9700 par le réseau, télémesure, campagnes SSTV…), voir [SatMe-PC](SatMe-PC-fr).

## 20.82

- **Images METEOR (LRPT)**, en bêta, voir [Images METEOR](Images-METEOR) : METEOR-M2-3 et M2-4 décodés sur le téléphone depuis une clé RTL-SDR — couleur de jour et infrarouge, nord en haut, un aperçu pendant le passage ; démarrage à la main ou tout seul une minute avant chaque passage ; un enregistrement WAV I/Q brut décodé aussi. Vérifié sur l'enregistrement d'un vrai passage, pas encore en direct. Sur la page d'un METEOR, une **carte METEOR** remplace la SSTV avec un bouton, **Recevoir les images** ; la voie LRPT 72 kbps est choisie d'office.
- **Côtes et frontières sur les images METEOR**, tracées d'après l'orbite du satellite (interrupteur sur la page METEOR, activé par défaut) ; au rejeu d'un enregistrement, l'orbite donne aussi le sens du passage.
- **Rotor : plus de claquements de relais en continu**, voir [Rotor](Passages-et-suivi#rotor) : un axe à la fois, le mât un peu en avance du satellite, au plus une consigne toutes les 6 s, et jamais deux fois la même tant que le mât reste où le contrôleur l'a laissé (un G-5400 s'arrête à quelques degrés de sa consigne) ; une consigne que le contrôleur n'a pas prise repart au bout de 10 s ; le réglage s'appelle maintenant **Écart avant de bouger** (4° par défaut). La recherche automatique du CAT n'ouvre plus le port du rotor ni une carte Arduino.
- **Icom IC-910H et IC-9100** en mode satellite, voir [Pilotage du poste (CAT)](Pilotage-CAT) : éprouvés au banc.
- Corrigé : un enregistrement arrêté à la main pendant que le rotor était connecté pouvait rester affiché en cours.

## 20.81

- **Rotor : un passage par la butée est planifié**, voir [Rotor](Passages-et-suivi#rotor) : les antennes passent de l'autre côté du zénith, ou basculent par-dessus avec 180° d'élévation, plutôt que de repartir à la butée ; un tour seulement s'il vaut la peine, jamais pendant une image SSTV attendue ni en émission (message). Un **cadran** avec la butée, la zone morte, le recouvrement, le câble et le chemin prévu ; une **jauge d'élévation** ; la carte **Mécanique** (butée nord/sud, course, zone morte).
- **Le trajet du rotor sur la boussole**, en blanc, derrière une icône sur la page du satellite (rotor connecté).
- **Kenwood TS-2000 en mode SAT**, voir [Pilotage du poste (CAT)](Pilotage-CAT#kenwood-ts-2000) : Doppler sur les VFO A et B, mode de chaque côté, CTCSS, S-mètre.
- La recherche du rotor au branchement n'ouvre plus une interface de poste.

## 20.80

- **Le journal des passages sur le PC**, voir [Journal des passages](Journal-des-passages#le-journal-sur-le-pc-à-partir-de-la-2080) : active le poste de commande, ouvre l'adresse qu'il affiche (câble USB ou Wi-Fi, même code). Les passages rejoués en grand avec leur son, sur le ciel ou une carte OpenStreetMap (empreinte, ta station, les stations contactées ou entendues reliées au satellite) ; le moment avec la fréquence RX, le S-mètre, l'image SSTV qui arrive et la fiche de la station ; une frise à cliquer, glisser (un QSO entier) et zoomer ; la lecture accélérée et ses réglages ; le son, une image, une vidéo, un GIF ou le fichier du passage fabriqués par le téléphone et téléchargés sur le PC.
- **La planche SSTV sur le PC**, voir [Images SSTV](Images-SSTV#la-planche-sur-le-pc-à-partir-de-la-2080) : le modèle en grand, encadré à la taille de l'écran, cases et textes déplacés à la souris ou aux flèches, images glissées dans les cases, textes tapés au clavier, modèle importé depuis le PC, planche téléchargée en pleine résolution.
- La page du poste de commande est plus compacte ; le pupitre, la planche et le journal sont reliés, sous un seul code.

## 20.79

- **Journal des passages**, voir [Journal des passages](Journal-des-passages) :
  - passages gardés **même page fermée** (SSTV automatique, chaque passage en CAT, enregistrement laissé en route), avec une notification discrète qui ouvre le passage ;
  - **signets** ⚑ pendant le passage, avec une note, ou mis au carnet à leur heure ;
  - le **S-mètre** de l'IC-9700 (lu une fois par seconde, jamais en émission) et la **fréquence RX** au repos, au rejeu et dans la vidéo ; ton locator écrit sur la carte ;
  - **aller directement à un moment** (un indicatif, une image, une trame, un signet) ; **lecture accélérée** (×5 à ×50) qui ralentit autour de ce qui est consigné et là où quelque chose a été entendu ;
  - **+ Contact ici** : un contact pour le carnet à n'importe quel moment du passage, rempli avec ce que le passage savait ;
  - plusieurs enregistrements pour un passage ; l'onglet **Bilan** avec la carte de toutes les stations contactées et entendues ;
  - la page par thème, derrière des icônes ; un rejeu fluide sur le téléphone, S-mètre affiché.
- **Passages retrouvés depuis Wavelog / Cloudlog** par lieu de station, date, satellite et locator ; les contacts manquants ajoutés au carnet du téléphone, marqués déjà en ligne. Une station sur une ligne de carrés (« JN06,JN16 ») a son point entre ses carrés.
- **Partager**, en un seul parcours : le passage entier ou un moment (un QSO entier), en image, vidéo avec son son, GIF ou son. **Un passage en un fichier** (icône de sauvegarde) : son, images, signets, ses contacts si tu le veux, pour qu'une autre station SatMe le rejoue — chaque fichier garde son heure.
- **CAT** connecté tout seul : il reste activé et n'ouvre le port qu'une fois ; un poste muet 15 s voit sa liaison rouverte. Voir [Pilotage du poste (CAT)](Pilotage-CAT).
- **Enregistrement › Place prise sur le téléphone** : les enregistrements de plus de 30 jours qui ne servent à rien, proposés à la suppression.
- « Antennes » au lieu de « mât » partout.

## 20.78

- **Enregistrer chaque passage en CAT** ne passe plus pour la SSTV automatique : plus d'avertissement « SSTV automatique » en changeant de satellite, la case SSTV automatique reste décochée, le transpondeur du satellite n'est pas touché, la notification porte son nom (« … : enregistrement de chaque passage (CAT) »). Voir [Enregistrement audio](Enregistrement-audio).
- **Décodage SSTV continu** activé par défaut (activé une fois pour tous ; le décocher reste gardé) : une image démarre sur ses tops de synchronisation même si son en-tête a été perdu au lever du satellite. Voir [Images SSTV](Images-SSTV).

## 20.77

- **Journal des passages** (menu ⋮), voir [Journal des passages](Journal-des-passages) : chaque passage suivi gardé sur le téléphone — la trajectoire réelle, les fréquences du poste, les antennes, les enregistrements — sur le ciel ou une carte OpenStreetMap avec l'empreinte ; contacts et trames APRS en points avec leur indicatif, images SSTV en tronçons de trajectoire ; rejeu avec le son, l'image SSTV qui se dessine en arrivant, fiches des stations (carnet, APRS, QRZ.com) ; export de ce qui est affiché en image, vidéo (trois tailles, avec ou sans son) ou GIF, avec un titre d'ouverture et un récapitulatif de fin ; anciens passages retrouvés d'après le carnet, les images, les trames APRS et les enregistrements.
- Annonce vocale des anciens enregistrements estimée : le son et les images re-décodées reviennent à l'heure de leur réception (ils avaient une dizaine de secondes de retard).
- **Enregistrer chaque passage en CAT** (option) : de 5 s avant l'AOS à 5 s après le LOS quand le poste est piloté en CAT, l'entrée audio écoutée à l'armement. Voir [Enregistrement audio](Enregistrement-audio).
- Page SSTV en quatre onglets ; la planche s'ouvre sur les images en grand, un toucher en place une, les images manquantes de la série sont listées. Voir [Images SSTV](Images-SSTV).
- Un seul User-Agent pour tous les services interrogés.
- **CAT connecté tout seul** quand il le faut : SSTV automatique armée, une minute avant chaque passage armé (de nouveau s'il est tombé), câble du poste branché. Voir [Pilotage CAT](Pilotage-CAT).
- Exports du journal toujours en UTC, marqués ; le son du rejeu calé sur la fin de l'enregistrement, jamais son annonce vocale (un passage commencé avant l'enregistrement avance sans son jusqu'à son début).

## 20.76

- **Préparer n'importe quel passage** : une icône fusée + clé à côté de la cloche, sur chaque passage et sur le prochain passage, ouvre [Préparer le passage](Passages-et-suivi#préparer-le-passage) pour ce passage-là (le grand bouton, qui semblait réservé au premier passage, disparaît). Avec le CAT connecté, le poste se met sur le satellite préparé — à l'ouverture, au choix d'un autre passage, avant le test.
- **Tester la station** : un bouton interroge le matériel lui-même — le poste (les deux côtés d'une paire), le rotor, 2 s de niveau audio, l'âge du point GPS, le carnet en ligne. En lecture seule : rien n'émet, rien ne bouge.
- **SSTV**, voir [Images SSTV](Images-SSTV) :
  - images nettoyées des lignes et traits perdus dans le bruit (une case à décocher pour l'image brute) ;
  - chaque image garde son propre son : l'écouter, la re-décoder seule, la partager ou l'enregistrer ;
  - une vidéo de l'image qui arrive avec son son, légère (pour un message) ou HD, avec un bandeau et le logo SatMe ;
  - un GIF animé de l'image qui arrive (sans son, accéléré, en boucle), pour les réseaux qui font tourner les GIF ;
  - images exportées avec ou sans ce bandeau ;
  - re-décoder un enregistrement garde l'heure et le lieu de réception de l'image, et affiche la date du re-décodage ; un second décodage ne remplace plus le premier ;
  - **Planche SSTV** : les images d'une série, dans l'ordre choisi, sur un modèle importé (ARISS…) ou un fond SatMe, avec indicatif et logo, nom @ locator et dates.
- Vidéos, sons, carte de sked et bilan APRS : **partager ou enregistrer** sur le téléphone.

## 20.75

- **Préparer le passage** (première version) : neuf voyants — satellite, position, CAT, Doppler, pointage, audio, enregistrement, carnet, carnet en ligne — OK, à vérifier, erreur ou non requis, chacun menant à ce qui le corrige ; profils de station (Fixe, Portable et les vôtres) avec leurs postes, leur boussole et leur source du son ; passages simultanés marqués ⇄.
- **SSTV automatique sur n'importe quel satellite favori**, plus seulement l'ISS : choisis le satellite parmi tes favoris, puis son transpondeur (ceux marqués SSTV en tête ; un événement SSTV ponctuel passe souvent par un transpondeur non marqué). Le satellite reprend ensuite son transpondeur d'avant, et l'avertissement suit le satellite armé. Voir [Images SSTV](Images-SSTV).
- **PDF de la sélection** : une fenêtre demande combien de prochains passages de chaque satellite sélectionné mettre dans le PDF — seulement les cochés, ou les 1 à 20 prochains, cherchés jusqu'à deux semaines. Voir [Passages et suivi](Passages-et-suivi).
- Barre de sélection sur deux lignes (le bouton PDF était écrasé en français) ; jours dans la langue de l'appli ; quelques libellés traduits.

## 20.74

- **APRS (bêta)**, une page complète avec un bandeau d'état et six onglets : carte OpenStreetMap, messages et APRS Thursday, émission, paquets, trophées, réglages. Réception pendant l'enregistrement, par un poste KISS (Kenwood TH-D72, passé en KISS et réglé par SatMe) ou un Yaesu FT3D ; émission par l'IC-9700 ou le poste KISS ; sur l'ISS (145,825 MHz) ou en terrestre (144,800 MHz). Voir [APRS](Guide-APRS).
- **SSTV de l'ISS automatique** : chaque passage enregistré et décodé tout seul, de 10 s avant le lever à 5 s après le coucher, écran éteint compris.
- **Postes** : Kenwood TH-D72 en full duplex avec son pupitre ; un Yaesu FT-817 ou un Icom IC-705 de chaque côté, ou avec une clé SDR ; le transpondeur APRS de l'ISS (AFSK) met le poste en FM ; réglages CAT rangés. Voir [Pilotage CAT](Pilotage-CAT).
- **ISS à l'heure** : d'une source à l'autre, les éléments du moment les plus frais l'emportent (jamais une prévision pour plus tard), et le bulletin TLE d'AMSAT est lu avec son JSON. Voir [Éléments orbitaux](Elements-orbitaux).
- **Noms courts et statuts AMSAT** quelle que soit la source (correspondance par numéro NORAD).
- SSTV depuis un WAV ou un MP3 (carte SD du poste) ; liste des satellites fluide avec SatNOGS.

## 20.73

- SatMe comme radio dans Wavelog / Cloudlog ; envoi automatique des contacts.
- Pupitre du PC : corriger, mettre en pause ou supprimer un contact ; nouveaux carrés et doublons pendant la frappe ; profils Wavelog ; prochains passages.
- Poste réglé avant l'AOS par défaut ; paire FT-817 + IC-705 ; identifiants QRZ.com gardés au redémarrage.
- Serveur GP SatMe et source SatNOGS DB.

## 20.72

- Le retour ramène à la page d'où l'on vient ; réglages sans doublons ; accessibilité ; cartes de passage compactes.
- SSTV « Écouter et décoder » ; satellites muets masqués ; agenda du téléphone ; annonce vocale en tête des enregistrements.
