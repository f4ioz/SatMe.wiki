🇬🇧 [English version](SatMe-PC-Settings)

# SatMe-PC — réglages, matériel, accès à distance

← [Guide SatMe-PC](SatMe-PC-fr) · *Octobre 2026*

**Où** : espace **Station** (touche **6**) › **Réglages** (ou Ctrl+K, « Réglages › … »). À gauche, la liste des catégories (la dernière ouverte est gardée) ; à droite, ses cartes. Chaque carte a son **Enregistrer** ou s'applique dès qu'on coche.

| Catégorie | Ce qu'on y règle |
|---|---|
| **Ma station** | indicatif, locator, élévation minimale ; horizon |
| **Modules** | les parties de SatMe-PC qui t'intéressent, les profils |
| **Poste et rotor** | le poste (CAT, par USB ou par le réseau ; l'IC-9700 en FI), le TH-D72, le rotor, son plan et sa calibration, les convertisseurs, le journal Doppler / CAT, l'ADALM-PLUTO, le boîtier de [polarisation d'antenne](SatMe-PC-Polarisation-fr) |
| **Satellites** | éléments orbitaux, statut AMSAT, QO-100 au démarrage |
| **Interfaces** | lien satellite (WebSocket), fréquence pour les carnets (rigctld), molette USB |
| **Annonces** | annonces vocales |
| **Services en ligne** | QRZ.com, AMSAT, PSK Reporter, Wavelog / Cloudlog, skeds hams.at |
| **Phonie → texte** | le moteur, le modèle, la traduction, la voix |
| **Téléphone** | reprendre les réglages du téléphone |
| **Accord fin** | loupe, vernier, calage sur la voix (clé SDR) |
| **Émission** | IC-9700 (PTT, minuterie, puissance), coupure si la page se tait, correction I/Q des émetteurs |
| **Démarrage** | accès depuis le réseau, port, dossier des données ; la recherche d'une nouvelle version ; la configuration rapide et « Quoi de neuf » |
| **Accès à distance** | mot de passe des autres machines, HTTPS, mode distant, application, écran allumé |
| **Sauvegarde** | toute la station dans un fichier, et la restaurer ; le déploiement sur un autre PC, le lancement avec la session |

<p align="center"><img src="images/pc-reglages-materiel.webp" width="100%" alt="Réglages : le poste (CAT) et le rotor, leurs ports et leur connexion"></p>

## Ma station

- Carte **Station** : *Indicatif*, *Locator (JN18FS)*, *Passages au-dessus de N° d'élévation*, **Enregistrer**. Indispensable avant toute émission, et pour la planche, la QSL, le carnet.
- Carte **Horizon** : voir [L'horizon](SatMe-PC-Passages-et-Agenda#lhorizon).

## Modules

**Où** : Réglages › **Modules**. Coche ce qui t'intéresse, une case par partie de SatMe-PC : SDR, QO-100, DATV, FT8 / FT4, CW, Phonie → texte, Annonces vocales, APRS / KISS, Télémesure, SSTV (avec la Planche et l'auto-pilote de l'Agenda), Orbites, Météo spatiale, Activités à venir, METEOR, Sondes, Avions, Navires, Montage, SatMe-Node, Téléphone, Polarisation, et **Publication web** (décochée d'origine, voir plus bas).

Le cœur est toujours là : Suivi, Agenda, Frise, Locators, Sked, Carte, le poste, le rotor et le Doppler, le Carnet, le Journal, le Son, les Réglages, l'accès à distance, les mises à jour.

- **Les profils**, en un clic : **Satellites FM/SSB**, **SSTV ARISS**, **Parabole QO-100 / DATV**, **Météo et non-sat**, **Tout**. Aucun profil ne coche **Publication web**, ni ne la décoche quand elle est cochée. Puis on coche ou décoche module par module.
- **Un module décoché** quitte le rail (et un espace vide aussi), la palette (Ctrl+K), les couches de la carte, ses cartes de réglages et ses voyants de la barre d'état. Son adresse affiche « Ce module est désactivé · Réglages › Modules ». Décoché pendant qu'il reçoit ou émet, il s'arrête après confirmation et rend son récepteur.
- **À côté de chaque case**, ce qu'il lui faut : METEOR, Sondes, Avions et Navires passent par le SDR (ou un SatMe-Node).
- Le choix est gardé par SatMe-PC : le même menu dans tous les navigateurs.
- **À la mise à jour**, tout reste coché (sauf Avions, Navires et Sondes s'ils étaient décochés). Un module ajouté plus tard arrive coché, sauf **Publication web** : décochée, à moins que la station ait déjà réglé son site (adresse et jeton). La [configuration rapide](#configuration-rapide) propose les profils.

## Le poste (CAT)

**Où** : *Réglages › Poste et rotor*, carte **Poste (CAT)**.

1. Le **modèle** : *Icom IC-9700*, *Icom IC-9100*, *Icom IC-910H*, *Kenwood TS-2000*, *Deux postes (FT-817 / IC-705)* (un port RX, un port TX, la bande d'émission), *Kenwood TH-D72*, *IC-9700 simulé* ou *TS-2000 simulé* (rien n'est ouvert).
2. La **vitesse** (*vitesse du poste*, ou 4800 à 115200) et le **port** (**↻** relit les ports). Pour l'IC-9700 : la **Liaison** *USB (câble du poste)* ou *Réseau (LAN de l'IC-9700)*, et le **Son** *AF — démodulé par le poste* ou *FI — démodulé par SatMe*.
3. *Régler le poste même quand le satellite n'est pas visible* (décoché d'origine).
4. **Connecter** (ou la puce **Poste** de la barre d'état) ; **Déconnecter**. La carte dit « connecté » ou « déconnecté », RX et TX.

**Choisir le port du bon poste** : le CAT Icom lève RTS/DTR (ses ponts USB en ont besoin). Le TH-D72 se présente comme « CP2102 USB to UART Bridge Controller » ; sur ce câble, le CAT ou le KISS (onglet APRS), pas les deux. Carte **Kenwood TH-D72** : *Émission sur la bande* A ou B, **Relire** ; chaque changement part au poste quand on le demande.

**Journal Doppler / CAT** (carte du même nom, coupé d'origine) : *Noter chaque passage suivi avec le poste connecté* — toutes les 5 s l'heure, l'azimut, l'élévation, la distance, le Doppler prévu sur les deux voies, la fréquence écrite au poste et relue, un CSV par passage dans `doppler/`, relié au passage dans le Journal. *Journal détaillé* : le spectre autour de la descente noté pendant les passages suivis, pour le [rapport de passage](SatMe-PC-Carnet-et-Journal#rapport-de-passage).

**Convertisseurs et transverters** : une table par bande, voir [plus bas](#convertisseurs-transverters-et-calibration). **ADALM-PLUTO (émission DATV)** : le *Gain d'émission maximal* (−10 dB d'origine) et *Couper l'oscillateur d'émission du Pluto quand SatMe s'en sert en réception*.

### L'IC-9700 par le réseau

**Où** : *Réglages › Poste et rotor*, carte **Poste (CAT)** : modèle *Icom IC-9700*, **Liaison** *Réseau (LAN de l'IC-9700)* ; le panneau **IC-9700 par le réseau** s'ouvre dessous (adresse IP du poste, ports 50001 / 50002 / 50003, *Network User1 ID*, mot de passe, *Identifiants codés*, son, tampon, *journal des paquets*, *spectre du poste*, **Enregistrer**), puis **Connecter**.

SatMe-PC rejoint le serveur réseau intégré de l'IC-9700 (trois ports UDP : contrôle 50001, CI-V 50002, son 50003 ; une seule session à la fois), sans câble USB. Il y prend le **CI-V** (le même pilotage Doppler que par USB) et le **son reçu**, proposé comme source « IC-9700 (réseau) » à l'onglet Son, au SSTV, au FT8, à la phonie et à « Écouter ici ».

- **Sur le poste** : *MENU › SET › Network* : DHCP (ou une adresse fixe), **Network Control : ON**, *Network User1 ID* et son mot de passe, *Network Radio Name*, les ports (50001 d'origine). L'adresse du poste s'affiche dans ce même menu ; la taper dans SatMe-PC avec les ports.
- **Réception seulement** d'origine : aucun son n'est envoyé, la voie d'émission n'est pas demandée, toute commande d'émission CI-V (PTT `1C 00`, accordeur `1C 01`, `17`, `28`, même derrière le préfixe `29`) est refusée. Seule exception, cochée sur ce PC : *Émission par le réseau autorisée* laisse passer le PTT (voir [L'IC-9700 en émission](SatMe-PC-Reglages#lic-9700-en-émission)). À la déconnexion, la session est toujours rendue au poste ; un lien perdu est repris en arrière-plan.
- **Son** : PCM 16 bits à 16 kHz d'origine, 8 kHz pour un lien lent ; un tampon de 40 à 300 ms remet les paquets dans l'ordre et redemande ceux qui manquent. La disposition des échantillons (ordre des octets, signé ou non) est reconnue d'après le son lui-même.
- **Identifiants** : le poste attend une forme codée de l'identifiant et du mot de passe. Le plus simple : capturer sur son réseau le début d'une connexion qui marche (port 50001, fichier `.pcap` ou `.pcapng`), taper l'identifiant et le mot de passe en clair, puis *Identifiants codés › Apprendre le codage depuis une trace* : SatMe-PC y relève les champs codés, apprend le codage et dit si le poste avait accepté cette connexion. Le fichier est lu en mémoire puis oublié ; ni les octets codés ni le texte en clair ne sont affichés ni écrits dans un journal. On peut aussi coller les 16 octets codés (hexadécimal).
- *Spectre du poste* (option) : le spectre que le poste envoie par CI-V, en bandeau dans l'onglet Suivi ; remis à OFF sur le poste à la déconnexion. *Journal des paquets* : les en-têtes seulement, dans `icom-reseau-trace.txt`.

**Son AF ou FI.** Le menu *Son* dit ce que le poste envoie sur sa sortie son (USB ou réseau) :

- **AF** (réglage d'usine du poste) : le poste démodule, SatMe reçoit son son. Si le poste envoie en fait sa FI, SatMe le remarque (l'énergie haut dans la bande, une FI repliée vers 4 kHz) et le dit : régler la sortie du poste sur AF.
- **FI** : le poste envoie sa dernière FI, centrée sur 12 kHz, large d'environ 15 kHz ; SatMe la démodule lui-même dans l'onglet SDR, récepteur **« IC-9700 FI »** : cascade, USB, LSB, CW, FM, AM, nettoyage, canaux, enregistrement et décodeurs. Sur le poste : **MENU › SET › Connectors › USB AF/IF Output › Output Select : IF** (AF pour revenir). Par le réseau, le son à 16 kHz replie la FI : ±3,6 kHz utiles autour du cadran ; par la carte son USB (48 kHz) : toute la FI, ±7,5 kHz. Le centre est le cadran RX du poste lu en CAT ; *Recentrer le poste* déplace le décalage RX du poste (réception seulement). *Sens inversé* si les stations montent quand le cadran descend.

<p align="center"><img src="images/pc-reglages-icom-reseau.png" width="50%" alt="Réglages, Poste : l'IC-9700 par le réseau — liaison réseau, son AF, adresse et ports 50001 à 50003, identifiant et mot de passe (vides ici), identifiants codés, son PCM 16 bits 16 kHz, tampon 80 ms"></p>

**Journal Doppler / CAT** (coupé d'origine) : pendant un passage suivi avec le poste connecté, toutes les 5 s l'heure, l'azimut, l'élévation, la distance, le Doppler prévu sur les deux voies, la fréquence que la boucle a écrite et celle relue — un CSV par passage dans `doppler/`, relié au passage dans le Journal. Seul ce que fait déjà la boucle CAT est noté. *Journal détaillé* (décoché d'origine) : le spectre autour de la descente noté pendant les passages suivis, pour le [rapport de passage](SatMe-PC-Carnet-et-Journal#rapport-de-passage).

### L'IC-9700 en émission

**Où** : le panneau **Émission IC-9700** de l'onglet Suivi (et du cockpit QO-100) ; ses réglages dans *Réglages › Émission*, carte **Émission du poste (IC-9700)** : *Émission par le réseau autorisée*, **Minuterie d'émission** (1 à 10 min, 3 d'origine), **Puissance au plus** (%), **Carte son du poste**, *Son par le réseau* (**Vérifier sur une capture (.pcap)**).

Le panneau **Émission IC-9700** (onglet Suivi, et cockpit QO-100 quand il est affiché) pilote l'émission de l'IC-9700 relié en CAT (USB, réseau ou simulé), depuis ce PC ou depuis une autre machine (mode distant, même mot de passe).

- **PTT tenu** : le bouton **PTT** reste enfoncé tant qu'on parle (ou la **barre d'espace**, le panneau sélectionné). SatMe envoie `1C 00 01` puis `1C 00 00` au relâcher. **Un seul client** tient le PTT, tous voient qui (bandeau **TX** rouge en haut de chaque page), et tous peuvent l'arrêter (le bandeau, Échap). Depuis une autre machine, une confirmation par session, comme pour la DATV.
- **Relâché tout seul** : **2 s** sans nouvelles de la page qui le tient (onglet caché, fenêtre quittée, liaison perdue, micro coupé), la **minuterie** écoulée (Réglages › Émission, 3 min d'origine, de 1 à 10), le poste qui ne répond plus (son état TX relu deux fois par seconde), le poste déconnecté (le PTT part avant la fermeture du CAT), SatMe-PC fermé. Un relâcher refusé est renvoyé dès que le poste répond. Rien n'émet au démarrage ni après une reconnexion. Garder aussi la **minuterie du poste** (son menu) : c'est la dernière garde si le PC s'arrête net.
- **Le micro du navigateur** : 48 kHz mono, un compresseur léger, un réglage de niveau, un vumètre, la CAG du navigateur en option ; des trames de 20 ms par une WebSocket à part (`/api/poste/micro/ws`), envoyées seulement pendant le PTT, et jetées par SatMe-PC si ce client ne tient pas le PTT. Vers le poste : sa **carte son USB** (« CODEC », reconnue ou choisie dans Réglages › Émission), ou **par le réseau**. Sur le poste, la source de modulation *DATA OFF MOD* doit être **USB** (ou **LAN** par le réseau), et le **VOX coupé**. Le navigateur ne donne le micro qu'à une page sûre : ce PC (http://localhost), ou **HTTPS** depuis une autre machine (voir [Accès à distance](SatMe-PC-Reglages#accès-à-distance-https-mode-distant)).
- **Puissance** : la puissance RF du poste (CI-V `14 0A`, 0 à 255) en % et en watts estimés pour la bande (100 W sur 144 MHz, 75 W sur 430 MHz, 10 W sur 1200 MHz), un curseur et des préréglages (5, 10, 25, 50, 100 %), lue et écrite sur la bande qui émet (SUB en mode satellite). **Puissance au plus** (Réglages › Émission) : jamais dépassée ; sous ce plafond, le PTT attend que le poste confirme une puissance en dessous.
- **Par le réseau** : **Émission par le réseau autorisée** (Réglages › Émission), décochée d'origine, ne se coche que sur le PC de la station (jamais depuis une autre machine ni par une sauvegarde du téléphone). Cochée, seul le PTT passe la garde (`1C 00`) : boîte d'accord, CW et mémoires vocales restent refusées ; le son d'émission est demandé à la connexion (reconnecter le poste après l'avoir cochée). Décochée pendant une émission : le PTT est relâché aussitôt.
- **Le son d'émission par le réseau n'est pas encore vérifié sur un poste** : il suit le format du son reçu et les descriptions publiques du protocole (paquets de 20 ms, 16 bits, à la cadence de réception). Pour le vérifier : capturer avec Wireshark le logiciel d'Icom qui émet quelques secondes **dans une charge fictive**, puis *Réglages › Émission › Vérifier sur une capture* : SatMe lit ce que ce logiciel demande à la connexion et la forme de ses paquets, compare, et retient la marque et la taille trouvées. Rien de la capture n'est gardé.
- **Accorder en BLU pendant l'émission** : la molette USB, la molette de la souris et le glisser (doigt ou souris) sur les fréquences RX / TX de l'onglet Suivi accordent comme en réception, au pas de la molette USB. Sur un satellite linéaire, la position dans le transpondeur bouge, montée et descente liées, et le Doppler continue. Sans satellite qui pilote le poste (BLU terrestre, Doppler en pause, satellite sous l'horizon), la molette accorde directement le cadran du poste, affiché à la place de la fréquence du satellite.

**Liaison pendant l'émission** (*Réglages › Émission*) : *Couper aussi l'émission lancée depuis ce PC après 2 s sans nouvelles de sa page* — depuis une autre machine c'est toujours 2 s ; ici, sans cette case, 15 s.

**FT8 / FT4** : la carte **Émission FT8/FT4** passe par ce même PTT de l'IC-9700 et ses gardes (minuterie, puissance au plus, émission par le réseau), le temps d'un message, jamais sans geste de l'opérateur ; elle met le poste en USB-D pendant l'émission armée. Voir [FT8 / FT4](SatMe-PC-FT8-FT4-fr#émettre).

## Convertisseurs, transverters et calibration

**Où** : *Réglages › Poste et rotor*, carte **Convertisseurs et transverters** : une table, une ligne par boîte entre l'antenne et un appareil — nom, bande RF (de… à…, en MHz, **côté ciel**), oscillateur local, *Inversé* (oscillateur au-dessus de la bande : spectre retourné), et devant quoi elle se trouve : **Clé SDR**, **CAT RX** (réception du poste), **CAT TX** (émission du poste). Les fréquences restent partout celles du ciel ; SatMe envoie à l'appareil la FI = RF − OL (OL − RF si inversé). Pour chaque appareil, **la première ligne active qui couvre** la fréquence gagne (↑ ↓ pour l'ordre) ; la colonne FI montre ce que l'appareil recevra, ou ce qui ne va pas (FI négative, bande vide).

- **Préréglages** : QO-100 descente par LNB 9750 vers la clé SDR (seul actif d'origine), LNB + convertisseur vers 2 m ou vers 70 cm devant le poste, montée 2400 attaquée en 432 (OL 1968) ou en 144 (OL 2256), transverters 2 m et 70 cm à FI 28 MHz. **Rétablir les préréglages** les remet.
- **Rien de perdu** : au premier démarrage, l'ancien réglage (un convertisseur de descente, un de montée, ceux de la chaîne de station QO-100) devient les lignes « Chaîne QO-100 » en tête de table, les préréglages en dessous, désactivés. La chaîne de station de l'onglet QO-100 et ces lignes restent liées dans les deux sens.
- **Pas de ligne, pas de commande** : une fréquence que le poste ne sait pas recevoir (10 489 MHz sur un IC-9700) et qu'aucune ligne CAT ne convertit n'est **pas envoyée** ; la pastille *Poste* de la barre d'état passe en **jaune** et dit pourquoi au survol. Au survol des fréquences RX / TX du cockpit : « FI envoyée au poste : … MHz » ; de la fréquence de l'onglet SDR : la FI envoyée à la clé.

**Calibrer la clé SDR…** (bouton de la table, ou à côté de l'erreur en ppm de l'onglet SDR) : réception seulement. Choisir une référence — une balise CW ou PSK de QO-100, le ton **FCCH** d'un relais GSM (le canal ARFCN donné, SatMe ajoute 67,708 kHz ; cocher *garder le maximum*, il vient par salves), ou une fréquence connue (balise locale) —, **Accorder la clé** (la clé SDR passe en fréquence manuelle), et SatMe trouve le pic dans la fenêtre choisie (au dixième de case, le milieu des deux lobes pour la balise PSK) ; un clic sur le spectre le choisit à la main. Il donne l'écart, l'erreur de la clé en ppm et la correction à **Enregistrer** dans la clé (en ppm entiers). Derrière un LNB, il donne aussi **l'oscillateur réel** du LNB si la clé est juste, avec **Corriger l'OL de cette ligne** : une seule mesure ne sépare pas les deux erreurs — calibrer d'abord la clé sur une référence terrestre, puis la balise QO-100 ; avec un LNB tenu par un GPSDO, l'écart est celui de la clé. Après avoir corrigé l'OL, remettre à zéro le calage de l'onglet QO-100.

**Aligner…** (onglet Suivi, carte **Fréquences (Doppler)**) : l'alignement d'un transpondeur linéaire pas à pas, gardé **par satellite** (le *Calage RX* et le *Décalage TX* de la carte) : 1) la balise — la choisir, puis déplacer le calage RX jusqu'à l'entendre juste ; 2) un coin libre du transpondeur — **tu passes toi-même en émission** et envoies des points, puis déplaces le décalage TX jusqu'à t'entendre au centre ; 3) **Mémoriser pour ce satellite** (la référence que « Revenir à la référence » retrouve). L'assistant ne passe jamais en émission.

## Le rotor

**Où** : *Réglages › Poste et rotor*, carte **Rotor**.

<p align="center"><img src="images/pc-reglages-rotor.webp" width="45%" alt="La carte Rotor (rotor simulé) : Déconnecter, Suivre le satellite, Parquer, Stop, Aller ; le pylône à 0° / 0° ; Calibrer le rotor… ; les réglages du rotor ouverts : course 450°, butée au nord, 90° au plus, parking, élévation min, écart avant de bouger, attente avant AOS, zones cachées et le petit ciel du plan du prochain passage, la correction logicielle"></p>

1. La **liaison** : *GS-232 (port série)* (le port, la vitesse 9600 d'origine), *rotctld (réseau)* (hôte, port 4533) ou *Rotor simulé*.
2. **Connecter** / **Déconnecter** ; **Suivre le satellite** ; **Parquer**, **Stop**, ou une position *az* / *el* puis **Aller**. La carte montre le **Pylône** et la **Cible**.
3. **Réglages du rotor** (repli) : **Course en azimut** (*360° (un tour)*, *450° (recouvrement 90°)*, *540° (recouvrement 180°)*), **Butée** (*au nord*, *au sud*), **Monte à 180° ?** (*non : 90° au plus*, *oui : 180° (retournement)*), *compte depuis la butée*, *retournement (flip)*, *azimut seul*, **Parking az / el**, **Élévation min**, **Écart avant de bouger** (4° d'origine), **Attente avant AOS (min)**, **Zones cachées** (✕ les efface), puis **Appliquer**.

**Le plan du passage** : la **course en azimut** (360°, ou 450° / 540° avec un recouvrement), **Monte à 180° ?** (seul un rotor qui monte à 180° peut se retourner), la butée nord ou sud, l'**attente avant l'AOS**, et les **zones cachées** (toit, arbre, colline : `170-190<20 ; 300-330<10`, ou tracées en glissant sur le petit ciel) — le plan n'y tient presque pas et y place ses déroulements. Il garde le plus de passage, compté selon l'élévation (une minute à 60° vaut bien plus qu'à 5°), puis la plus petite course, puis le moins de changements. Le petit ciel montre le plan du prochain passage avec les réglages appliqués. La vitesse du rotor est mesurée quand le pylône court loin de sa consigne. Le plan est dessiné sur le ciel de Suivi (voir [Le plan du rotor](SatMe-PC-Passages-et-Agenda#le-plan-du-rotor)).

### Calibrer le rotor

**Calibrer le rotor…** (carte Rotor) ouvre un assistant pas à pas : **1. Sécurité**, **2. Élévation 0°**, **3. Élévation haut**, **4. Azimut**, **5. Vérification**, **6. Correction**.

<p align="center"><img src="images/pc-rotor-calibration.webp" width="80%" alt="L'assistant Calibrer le rotor, étape 2 « Élévation : le zéro » : la lecture brute du contrôleur (C2) et celle de SatMe, le gros bouton STOP, les six étapes, Envoyer O2 (ici = 0°) et Passer, les réponses du contrôleur"></p>

- Tant qu'il est ouvert, **le suivi automatique est arrêté** (il reprend tel qu'il était à la fermeture). En haut : la lecture brute du contrôleur (`C2`) et celle de SatMe (corrigée), et **■ STOP** (commande `S`) toujours à l'écran. **Rien ne bouge sans un clic** : amener le pylône aux butées avec le boîtier de commande, ou avec les boutons de la vérification.
- **Étapes 1 à 3, les commandes de calibration du contrôleur** (celles du GS-232A reprises par le firmware K3NG ; la lettre O, pas le chiffre zéro) : **Envoyer O2 (ici = 0°)** le boom à 0° réels (inclinomètre posé sur le boom) ; en butée haute, taper l'**angle réel en haut** : à 180°, **Envoyer F2 (ici = 180°)** ; sinon, ne pas envoyer F2 (il prendrait cet angle pour 180°) : régler le firmware (`ELEVATION_MAXIMUM_DEGREES`…) ou **Appliquer cette correction logicielle** ; puis **Envoyer O (butée gauche, CCW)** et **Envoyer F (butée droite, CW)** selon la butée réglée. Chaque commande lit le potentiomètre et l'écrit dans l'EEPROM ; SatMe envoie la touche attendue et lit « Wrote to memory ». **Passer** saute une étape. Un autre firmware (`?>`) ou rotctld : seule la correction logicielle s'applique.
- **5. Vérification** : chaque bouton envoie le pylône à une position d'essai (él 45 / 90 / 135, az 90 / 180 / 270 ; l'autre axe ne bouge pas). Une fois immobile, noter l'inclinomètre (élévation) ou la boussole (azimut vrai) dans **Mesuré**, choisir l'axe, **Relever** : le tableau montre l'écart. *une droite (décalage + échelle)* ou *par points*, puis **Créer la correction depuis le tableau**, **Suivant**.
- **6. Correction** : la correction en place ; **Remettre l'élévation à zéro**, **Remettre l'azimut à zéro** ; **Terminer**. Éteindre puis rallumer le contrôleur, reconnecter, relire : l'EEPROM doit avoir gardé la calibration. *Réponses du contrôleur* (repli) montre ce qu'il a répondu.

**Correction logicielle** (Réglages du rotor, ou tirée de l'assistant) : par axe, lecture du contrôleur ↔ angle réel (`lu:réel;…`, par ex. `0:0;180:160` ; un point : un décalage, deux : décalage et échelle, plus : par morceaux) ; **Appliquer la correction**, **Remettre à zéro**. Elle s'applique aux consignes envoyées et aux positions affichées ; les butées restent en degrés réels et le contrôleur ne reçoit jamais plus que sa course. La page servie par le téléphone a le même assistant ; l'écran Rotor du téléphone montre et modifie la correction.

## Satellites

### Éléments orbitaux

Carte **Éléments orbitaux** (voir aussi [Éléments orbitaux](Elements-orbitaux)) : le serveur (*https://gp.f4ioz.fr*, **Essayer**, **Par défaut**), *Uniquement ce serveur : jamais AMSAT ni SatNOGS directement*, les **Sources** (*AMSAT GP (bulletin officiel)*, *Satellites d'images (SSTV, SSDV)*, les groupes *Celestrak* (par le serveur), *SatNOGS DB*), **Enregistrer et télécharger** ; la ligne dessous dit l'âge des éléments. Comme sur le téléphone : le **serveur GP SatMe** d'abord (`https://gp.f4ioz.fr` d'origine), ou ce serveur seulement, et les sources au choix — le bulletin AMSAT, les groupes CelesTrak (par le serveur seulement : le PC ne demande jamais rien à CelesTrak), SatNOGS DB, et **les satellites d'images (SSTV, SSDV)** : LAPAN-A2, ASRTU-1, HADES-SA, Geoscan-2/4/5, 239Alferov, UmKA-1, UTMN2, SONATE-2… la plupart absents du bulletin AMSAT, demandés un par un par leur numéro.

<p align="center"><img src="images/pc-reglages.webp" width="80%" alt="Réglages : éléments orbitaux (serveur, sources), QRZ.com, carnet en ligne avec l'envoi automatique"></p>

- **AMSAT Live OSCAR Status** (*Services en ligne*) : *Signaler tout seul chaque passage où j'ai fait un contact* (« Heard » sur amsat.org, à mon indicatif et mon locator, une fois le passage fini).
- **QO-100 au démarrage** : *Reprendre la réception QO-100 au démarrage* (sinon un bandeau le propose dans le cockpit). Réception seulement.

## Interfaces

### Le lien satellite (WebSocket)

Pour d'autres programmes du PC (un carnet, un tableau de bord, un script) : **Réglages › Interfaces › Lien satellite**, coupé d'origine. Une fois coché, `ws://localhost:8095/` (le port se change) envoie des trames texte en JSON ; sur ce PC seulement, sauf si SatMe-PC est lancé avec `--reseau`. Rien de ce qu'envoie un client n'est exécuté (le ping a sa réponse, la fermeture son écho).

| `type` | Quand | Champs |
|---|---|---|
| `hello` | à la connexion | `app`, `version`, `callsign`, `locator` |
| `satellite` | chaque seconde tant qu'un satellite est suivi | `time`, `name`, `catnum`, `az`, `el`, `rangeKm`, `rangeRateKmS`, `transmitter`, `downlinkHz`, `uplinkHz` (Doppler compris), `dopplerDownHz`, `dopplerUpHz` |
| `passAlert` | le satellite suivi et les favoris ★ | `kind` (`aosSoon` 5 min avant, avec `inS` ; `aos` ; `los`), `name`, `catnum`, `aos`, `los` (ms UTC), `maxEl`, `aosAz`, `losAz` |
| `qsoLogged` | un contact entre au carnet | `time`, `call`, `grid`, `satellite`, `catnum`, `mode`, `rstSent`, `rstRcvd`, `downlinkMHz`, `uplinkMHz`, `az`, `el`, `myGrid` |

```
{"type":"satellite","time":1792089000000,"name":"ISS","catnum":25544,"az":212.4,"el":31.7,"rangeKm":812.3,"rangeRateKmS":-4.512,"transmitter":"FM voice repeater (V/U)","downlinkHz":437806580,"uplinkHz":145987810,"dopplerDownHz":6580,"dopplerUpHz":-2190}
```

### La fréquence pour les carnets (rigctld)

**Réglages › Interfaces › Fréquence pour les carnets**, coupé d'origine : un serveur au protocole réseau rigctld, port 4532 (il se change ; pas celui du rotor), sur ce PC seulement sauf si « Réseau local » est coché et SatMe-PC lancé avec `--reseau`. Un logiciel de carnet ou de modes numériques réglé sur « rigctld » à 127.0.0.1:4532 lit :

- `f` la fréquence du ciel de la réception en cours — le poste quand il est relié en CAT, sinon le récepteur SDR ; sur QO-100 la descente nominale (10 489 750 000), ou la montée si « Noter la montée » est coché ;
- `m` le mode et la bande passante, `v` VFOA, `s` / `i` le split et la fréquence d'émission quand il y en a une (la montée QO-100, l'émission du poste), `t` si SatMe émet en ce moment (DATV, SSTV, calibration I/Q) ;
- `\dump_state`, `\chk_vfo`, `\get_powerstat`, `\dump_caps`, les formes longues, et les réponses étendues (`+`, `;`).

`T` (PTT) et tout réglage d'émission sont toujours refusés (`RPRT -11`). `F` et `M` aussi, sauf si « Autoriser le changement de fréquence » est coché : ils n'accordent alors que le récepteur SDR — jamais le poste, ni quand QO-100 est au poste.

### La molette USB (VFO)

**Réglages › Interfaces › Molette USB**, coupé d'origine, **Linux et Windows** : la molette de volume USB accorde, comme sur le téléphone. Sous Linux, elle est lue dans `/dev/input` ; illisible, la carte donne la règle udev (groupe **plugdev**) à copier dans un terminal. Sous Windows, voir plus bas.

- **Tourner** : un pas (10 Hz, 100 Hz ou 1 kHz). **L'appui** : changer le pas, cible suivante, ou décalage à zéro. Les touches A, B, C d'un petit clavier choisissent la cible (« Apprendre », puis presser la touche).
- **Accorde** : *Auto* (l'onglet SDR accorde le récepteur SDR, le cockpit QO-100 la bande étroite ; ailleurs le poste relié en CAT, sinon le SDR en marche), ou toujours le *Poste* (VFO, décalage RX ou TX), le *SDR*, *QO-100*.
- **Capturer** (option) : SatMe seul lit la molette, le volume du bureau ne bouge plus tant que SatMe-PC tourne ; jamais un clavier complet.
- **Réception seulement** : la molette ne passe jamais en émission et ne lance rien.
- **La règle udev** (Linux), si la carte dit la molette illisible — dans un terminal, puis débrancher et rebrancher la molette (le compte doit être dans le groupe `plugdev`) :

  ```
  echo 'SUBSYSTEM=="input", ATTRS{idVendor}=="2341", ATTRS{idProduct}=="484d", MODE="0660", GROUP="plugdev"' | sudo tee /etc/udev/rules.d/70-satme-molette.rules && sudo udevadm control --reload && sudo udevadm trigger
  ```

  (la carte donne la même ligne avec les numéros de la molette branchée). Une puce dans le bandeau montre la cible et le pas, et les change.
- **Sous Windows** : les touches de volume sont lues par PowerShell (livré avec Windows, rien à installer). Windows ne les distingue pas : ce sont **toutes les touches de volume du PC**, la molette comme celles d'un clavier. **Capturer** les prend toutes pour SatMe : le volume du PC ne bouge plus tant que SatMe-PC tourne (la carte le dit).

<p align="center"><img src="images/pc-reglages-interfaces.png" width="80%" alt="Réglages, Interfaces : le lien satellite (WebSocket, port 8095), la fréquence pour les carnets (rigctld, port 4532, réseau local, montée, changement de fréquence), la molette USB (cible, pas, appui, touches A B C)"></p>

#### Relais vers une autre station

La molette branchée sur **ce** PC accorde **une autre** station SatMe-PC, celle que tu pilotes à distance. Sur ce PC, lancer SatMe-PC, cocher *Accorder avec la molette de volume USB*, puis dans la même carte, **Relais vers une autre station** :

1. L'**adresse** de la station : `https://satme.mondomaine.fr` (derrière nginx) ou `http://192.168.0.65:8090` (à la maison).
2. Son **mot de passe** d'accès à distance (celui de *Réglages › Accès à distance* de la station), **Se connecter**. Il sert une fois à ouvrir une session et **n'est jamais gardé** ; seule la session l'est, sur ce PC (lisible par ton compte seulement).
3. « Relais en marche vers … · N crans envoyés » : chaque cran part à la station, qui l'applique **avec ses propres réglages de molette** (pas, cible, touches apprises), même si elle n'a pas de molette à elle. **Arrêter le relais** : la molette accorde de nouveau ce PC.

La session terminée sur la station (*Fermer les autres sessions*, ou au bout de ses 30 jours) : « Session terminée sur … », et le relais attend le mot de passe. La station doit être une version récente de SatMe-PC. Réception seulement, comme toujours.

## Annonces vocales

*Réglages › Annonces*, carte **Annonces vocales**, case *Annoncer à voix haute ce qui arrive (en français)*, coupée d'origine : ce que fait la station, dit à voix haute en français.

- **Quoi** (chaque annonce a sa case) : le satellite suivi N minutes avant l'AOS, son AOS et son LOS (élévation maximale), une émission DATV / SSTV / I/Q qui commence ou s'arrête et « Émission en cours » toutes les N minutes, LEILA sur QO-100, une nouvelle image SSTV, son propre indicatif décodé en FT8 / FT4 ou en CW, la DATV accrochée ou perdue et l'indicatif lu dans l'image, une fenêtre de diffusion par avion, le rotor en butée ou perdu, le récepteur SDR arrêté de lui-même, le pas de la molette.
- **Comment** : les nombres en toutes lettres, les indicatifs épelés (Alfa, Bravo…), les fréquences chiffre par chiffre ; trois niveaux de détail ; une même phrase jamais deux fois en 30 s, trois en attente au plus.
- **Par où** : la voix du navigateur (une voix française locale), ou une voix du PC (speech-dispatcher, eSpeak NG, Piper), le haut-parleur SDR baissé pendant ce temps. **Tester** ; un haut-parleur dans le bandeau coupe tout de suite.

<p align="center"><img src="images/pc-reglages-annonces.png" width="80%" alt="Réglages, Annonces : voix, détail, vitesse, volume, minutes avant le passage, indicatifs épelés, et une case par événement"></p>

## Services en ligne

- **QRZ.com** : identifiant et mot de passe (abonnement XML nécessaire ; le mot de passe reste sur ce PC et n'est jamais réaffiché), **Enregistrer**, **Essayer** ; *Fiche QRZ dans le carnet : photo, distance, carte*.
- **AMSAT Live OSCAR Status** : voir plus haut.
- **PSK Reporter** (coupé d'origine) : les stations FT8 / FT4 entendues envoyées toutes les 5 minutes avec leur locator, la fréquence et le satellite, avec votre indicatif et votre locator — seulement quand la fréquence est sûre (poste en CAT).
- **Carnet en ligne (Wavelog / Cloudlog)** : l'adresse, la clé d'API (lecture et écriture), **Enregistrer**, **Lire les profils** (« Ici → » le profil de station de l'endroit d'où l'on trafique ; s'il manque, le créer : DXCC, pays, zones CQ et ITU) ; *Envoyer chaque nouveau contact au carnet en ligne* **après** un délai (30 s à 30 min). Seuls les contacts saisis après l'activation partent. Voir [le carnet](SatMe-PC-Carnet-et-Journal#exporter-déposer-importer).
- **Envoyer vers un site web** (seulement avec le module **Publication web** coché) : une adresse de votre site ou un dossier, un jeton facultatif, **Tester**, chaque genre *Sur clic* / *Automatique* / *Jamais*, les parties **En direct**, la file. Voir [Publication web](SatMe-PC-Publication-web).
- **Skeds annoncés (hams.at)** : *Montrer les skeds annoncés sur hams.at* et une clé API facultative (la fenêtre commune avec vous) ; demandés toutes les 5 minutes.

## Phonie → texte, téléphone, accord fin

- **Phonie → texte** : **Modèle**, **Calcul** (*carte NVIDIA si elle répond, sinon processeur*, *carte NVIDIA (CUDA)*, *processeur*), **Python**, **Installer le moteur**, **Vérifier** ; **Traduction** : *Traduire en*, les langues entendues, **Installer la traduction** ; **Traduction parlée** : **Installer la voix**, **Installer la voix clonée**, **Retirer**. Voir [Phonie → texte](SatMe-PC-Modes-numeriques#phonie--texte).
- **Téléphone** : *Reprendre les réglages du téléphone* (son fichier de sauvegarde `.json`).
- **Accord fin (clé SDR)** : *Loupe*, *Vernier* et son **Rapport** (20 Hz, 200 Hz ou 2 kHz par cm), *Caler sur la voix* — elles touchent le décalage logiciel de la clé, jamais le poste.

## Émission

- **Émission du poste (IC-9700)** et **Liaison pendant l'émission** : voir [L'IC-9700 en émission](#lic-9700-en-émission).

### Correction I/Q des émetteurs

Carte **Correction I/Q des émetteurs** : l'**Émetteur** (*ADALM-PLUTO*, *bladeRF 2.0*, *HackRF One*), les curseurs, **Remettre à zéro** ; *Mesure et calibration* : l'atténuation, **Porteuse d'essai** (*la mesurer*), **Calibration automatique**, **Arrêter**. Pour chaque carte d'émission (ADALM-PLUTO, bladeRF, HackRF, par son numéro de série), la fuite de l'oscillateur, l'image et l'erreur du quartz corrigées juste avant l'émetteur, pour la DATV comme pour la SSTV. Neutre d'origine : les échantillons et l'oscillateur exactement comme avant. Des curseurs (appliqués en direct à une émission de cette carte), un ton d'essai et une **calibration automatique en boucle fermée**, en intérieur seulement (1245 MHz, −40 dB au plus, VGA du HackRF à 0) : un autre récepteur SDR de la station entend le ton, la fuite et l'image, et SatMe cherche le fond ; le récepteur prêté par l'onglet SDR est rendu comme il était.

## Démarrage

*Réglages › Démarrage* : trois cartes, **Options de démarrage**, **Mise à jour** et **Configuration rapide**.

<p align="center"><img src="images/pc-demarrage-options.webp" width="100%" alt="Réglages › Démarrage : la carte Options de démarrage (Accès depuis le réseau, Port, Dossier des données, avec En ce moment, d'où vient la valeur, et Au prochain démarrage) ; dessous les cartes Mise à jour et Configuration rapide"></p>

### Options de démarrage

Les options de la ligne de commande, réglées dans la page : **Accès depuis le réseau** (`--reseau`), **Port** (`--port`), **Dossier des données** (`--dossier`). Un tableau à trois colonnes : l'option, **En ce moment** (sa valeur et d'où elle vient : *ligne de commande*, *fichier de démarrage* ou *par défaut*), **Au prochain démarrage** (le choix à enregistrer : *par défaut (non)*, *oui*, *non* pour le réseau ; un port de 1024 à 65534 ; un dossier). **Enregistrer**.

- **L'ordre** : la ligne de commande passe avant le fichier de démarrage, le fichier avant les valeurs par défaut (ce PC seulement, port 8090, `~/.satme` ou `%APPDATA%\SatMe`). Une option donnée dans le lanceur l'emporte donc sur ce réglage : la page le dit, et il faut l'enlever du lanceur pour que le réglage compte. `--local` force « ce PC seulement » quoi que dise le fichier.
- **Le fichier de démarrage** : `~/.config/satme/satme-pc.properties` sous Linux et macOS (`$XDG_CONFIG_HOME/satme/` s'il est défini), `%APPDATA%\SatMe\satme-pc.properties` sous Windows ; son chemin est écrit sous la carte (*Fichier de démarrage : …*, « pas encore écrit » tant qu'on n'a rien enregistré). Hors du dossier des données, puisqu'il dit où il est. Des lignes `port=8090`, `reseau=true`, `dossier=/chemin`, modifiables à la main SatMe-PC arrêté. Voir aussi [Installer SatMe-PC](Installer-SatMe-PC#les-options-de-démarrage--ligne-de-commande-fichier-réglages).
- **Pris en compte au prochain démarrage** (« Enregistré : pris en compte au prochain démarrage de SatMe-PC »). Le bouton **⟳ Redémarrer SatMe-PC** n'apparaît que si SatMe-PC peut se relancer lui-même sans risque : lancé par l'icône sous Windows ou par `lance-satme.sh` sous Linux. Sinon la page dit quoi faire : sous systemd, `systemctl --user restart satme-pc` ; dans un terminal, Ctrl+C puis le relancer. Refusé pendant une émission ; avant, une confirmation rappelle que l'émission, le poste, le rotor et les réceptions sont arrêtés comme à la fermeture. La page revient toute seule (au nouveau port s'il a changé).
- **Accès depuis le réseau** sur *oui* : un avertissement rappelle le mot de passe des autres machines (s'il n'y en a pas encore, un mot de passe sera tiré au démarrage) et que, sans HTTPS, tout passe en clair — réseau de la maison seulement, jamais ouvert sur Internet ; voir [Accès à distance](#accès-à-distance-https-mode-distant). Une confirmation avant d'enregistrer.
- **Dossier des données** : un chemin complet où SatMe-PC peut écrire, hors du dossier actuel. Deux choix apparaissent : *copier mes données dans le nouveau dossier au prochain démarrage* (il doit être vide ou nouveau) ou *commencer avec un dossier vide*. **L'ancien dossier n'est jamais effacé.** Un dossier **dans celui du programme** est refusé (sous Windows, l'installateur le remplace à chaque mise à jour : voir [Sous Windows](Installer-SatMe-PC#sous-windows--les-données-à-labri)).
- **Seulement depuis ce PC** (127.0.0.1, ::1) ou une session ouverte avec le mot de passe de l'accès à distance ; ailleurs les champs sont grisés (« Seulement depuis le PC de la station, ou une session ouverte avec le mot de passe »). Une demande venue d'un autre site est refusée.

### Mise à jour

Carte **Mise à jour** : **Vérifier les mises à jour** (cochée d'origine) — une question à l'API publique de GitHub, sans compte, au démarrage puis une fois par jour ; la réponse est gardée (`mise-a-jour.json`). La ligne d'état dit la version d'ici, la dernière publiée (*plus récente* ou *à jour*) et l'heure de la dernière vérification. **Vérifier maintenant** redemande tout de suite ; **La page de la version** ouvre la page GitHub. Une version plus récente fait apparaître le badge **⬆ 2026.10.NN** dans le bandeau (voir [Prise en main](SatMe-PC-Prise-en-main#une-nouvelle-version)). **Rien n'est téléchargé ni installé tout seul.** Une version faite à la main (développement) ne demande rien.

### Configuration rapide

Carte **Configuration rapide** : **Configuration rapide…** rouvre les cinq étapes du premier lancement (voir [Prise en main](SatMe-PC-Prise-en-main#la-configuration-rapide)), **Quoi de neuf…** les notes de toutes les versions ; la version de ce SatMe-PC à côté.

## Accès à distance, HTTPS, mode distant

*Réglages › Accès à distance*, carte **Accès à distance** : le mot de passe tiré au premier démarrage, *Nouveau mot de passe (8 caractères au moins)* puis **Enregistrer**, **Fermer les autres sessions**, **Supprimer le mot de passe**, **Se déconnecter**. Lancé avec `--reseau` (ou *Accès depuis le réseau* sur *oui* dans [Réglages › Démarrage](#options-de-démarrage)), SatMe-PC demande un **mot de passe** à chaque autre machine (une page de connexion) ; ce PC lui-même entre sans.

- **Au premier démarrage** avec `--reseau`, un mot de passe de quatre mots est tiré, écrit dans le journal de SatMe-PC et montré ici jusqu'à ce qu'on le remplace (8 caractères au moins). Sans mot de passe, les autres machines n'ont rien.
- Une session dure **30 jours** (un cookie). **Cinq essais faux** depuis une adresse : une minute d'attente, puis le double après chaque série (une heure au plus).
- Le mot de passe n'est gardé qu'**haché** (PBKDF2) dans `acces-distant.properties`, jamais dans la sauvegarde ; le changer ferme les autres sessions (**Fermer les autres sessions** aussi). Une émission lancée à distance demande les mêmes confirmations qu'ici.
- **Sans HTTPS**, le mot de passe et la page passent en clair : un réseau de confiance seulement (ou un tunnel chiffré).
- **HTTPS** (carte *HTTPS*, décochée d'origine, réglable sur ce PC seulement) : la même page sur un second port (8443 d'origine), avec un certificat fait par ce PC au premier usage (EC P-256, environ un an, refait seul un mois avant la fin, gardé dans `https/`) pour ses noms et ses adresses. Le navigateur prévient une fois : comparer l'empreinte SHA-256 qu'il montre avec celle de la carte avant d'accepter. La page devient « sûre » : le **micro** (émission IC-9700), l'écran allumé et l'installation y marchent depuis une autre machine. Ouvrir le port : `sudo ufw allow from 192.168.1.0/24 to any port 8443 proto tcp`. *Nouveau certificat* en refait un (les navigateurs préviendront de nouveau). Le http reste comme avant.
- **Pare-feu** (Linux, ufw) : ouvrir le port de la page au réseau de la maison seulement, une fois, dans un terminal : `sudo ufw allow from 192.168.1.0/24 to any port 8090 proto tcp` (adapter la plage). Pour l'appairage du téléphone par QR code, le port suivant : `sudo ufw allow from 192.168.1.0/24 to any port 8091 proto tcp`. **De l'extérieur**, passer par un **VPN** vers la maison (et autoriser la plage du VPN de la même façon) ; ne jamais ouvrir le port sur Internet.
- **Sur cet appareil** : *Garder l'écran allumé* et **Installer l'application** (une fenêtre à part, une icône), pour ce navigateur ; les navigateurs ne les permettent que sur http://localhost ou en HTTPS.

### Mode distant

Pour la page ouverte de loin (un VPN, une autre maison) : le bouton **Distant** en haut, ou **Réglages › Accès à distance › Mode distant**, pour ce navigateur seulement (proposé quand la page s'ouvre depuis une autre machine). Le badge **Mode distant** et son « ? » disent ce qui est allégé.

- **🔈 Écouter ici** prend la voie à **faible latence** : une WebSocket (`/api/son/ws`, derrière la même session), des trames de 20 ms à 8, 12 ou 16 kHz (filtrées puis rééchantillonnées), en PCM 16 bits ou en **µ-law** (moitié moins de débit : 64 kbit/s à 8 kHz). Le lecteur garde un tampon de 60 à 120 ms réglé sur la gigue mesurée (95 % des écarts + 20 ms), remplace une trame perdue par la précédente atténuée, suit la dérive de la carte son (±0,5 %), et affiche la latence estimée, la gigue, l'aller-retour, les trames masquées. Sur ce PC, environ 0,11 s au lieu de 0,6 s par le flux HTTP, qui reste en secours (choix *Voie* : auto, faible latence, flux HTTP).
- En http depuis une autre machine, les navigateurs refusent l'AudioWorklet : le même tampon tourne alors dans un ScriptProcessor (environ 20 ms de plus). Pas d'Opus (il faudrait un codeur natif sur le PC).
- **Allégé** : spectre et cascade SDR à 5 images par seconde (256 points, niveaux sur un octet), loupe, panorama QO-100, bande large et vumètre DATV moins souvent, vidéo DATV en vignette toutes les 2 s (**▶ Vidéo en direct** sur l'image pour la demander), carte, avions et navires toutes les 5 à 10 s, le flux en direct réduit à l'onglet affiché, animations coupées.
- **Réception seule** : cette voie refuse tout son montant et toute commande d'émission (la connexion est fermée). Le micro et le PTT de l'IC-9700 ont leur propre voie (panneau *Émission IC-9700*, voir [L'IC-9700 en émission](SatMe-PC-Reglages#lic-9700-en-émission)), en HTTPS depuis une autre machine.

## Sauvegarde

*Réglages › Sauvegarde*, carte **Sauvegarde générale** : **⤓ Télécharger la sauvegarde** — toute la station dans un fichier (réglages du poste, du rotor, QRZ, carnet en ligne…, carnet, journal des passages, APRS et ses trophées, planches SSTV), *avec les enregistrements, images SSTV, METEOR et radiosondes* (plus lourd) ; la taille est annoncée à côté (« environ 12,3 Mo » : les tailles de SatMe-PC s'écrivent avec la virgule, ici comme dans les listes d'enregistrements). **Elle contient vos mots de passe et clés : gardez-la pour vous.** **Restaurer** : choisir une sauvegarde ; elle est reprise au **prochain démarrage** de SatMe-PC (rien n'est perdu : les réglages remplacés sont gardés à part dans `avant-restauration-…`, le carnet est fusionné, les fichiers déjà là restent ; **Annuler** tant que ce n'est pas fait).

### Déploiement

Carte **Déploiement** : les réglages de la station et les options de démarrage dans un petit fichier JSON, pour préparer un autre PC de la même façon (les PC d'un club, une station portable). Pas le carnet ni les images : la sauvegarde générale les garde.

- **⤓ Fichier de déploiement** : `deploiement.json`. **Sans les secrets** d'origine (mots de passe, clés d'API, identifiants QRZ.com, codes du SatMe-Node) ; la case *avec les secrets (mots de passe, clés, identifiants)* les ajoute — garder alors le fichier pour soi. Le mot de passe de l'accès à distance et le certificat HTTPS n'y sont jamais.
- **Importer sur ce PC** : choisir le fichier ; un **aperçu** montre d'abord ce qui changerait, réglage par réglage (*Réglage*, *Ici*, *Dans le fichier*, les secrets masqués « •••• » et marqués 🔒), et combien sont déjà pareils. Deux cases : *les réglages de la station* (repris au prochain démarrage ; ceux remplacés gardés dans `avant-deploiement-…`) et *les options de démarrage (réseau, port, dossier)*, écrites tout de suite dans le fichier de démarrage. **Importer** (après confirmation) ou **Annuler**. Tant que SatMe-PC n'a pas redémarré, la carte le rappelle, avec **Annuler**.
- Comme les options de démarrage : seulement depuis ce PC ou une session ouverte avec le mot de passe.

<p align="center"><img src="images/pc-demarrage-deploiement.webp" width="100%" alt="Réglages › Sauvegarde : la carte Déploiement, le fichier de déploiement sans secrets, l'aperçu d'un fichier importé réglage par réglage (port et accès depuis le réseau pour le démarrage, l'indicatif, l'élévation minimale, un mot de passe masqué), puis Lancer SatMe-PC avec la session"></p>

### Lancer SatMe-PC avec la session

Même carte, **Lancer SatMe-PC avec la session** : un fichier à installer soi-même — **SatMe-PC n'installe rien**. **⤓ satme-pc.service (Linux)**, une unité systemd `--user` ; **⤓ SatMe-PC-demarrage.cmd (Windows)**, un petit lanceur pour le dossier Démarrage ; **Voir** les montre dans la page. Les options données en ce moment sur la ligne de commande y sont recopiées ; les autres sont lues dans le fichier de démarrage, comme d'habitude.

- **Linux** : dans le dossier du fichier téléchargé,
  ```
  mkdir -p ~/.config/systemd/user && cp satme-pc.service ~/.config/systemd/user/
  systemctl --user daemon-reload && systemctl --user enable --now satme-pc
  ```
  Facultatif : `loginctl enable-linger $USER` pour qu'il démarre dès l'allumage, sans ouvrir de session. Ensuite, pour le relancer : `systemctl --user restart satme-pc` (le bouton *Redémarrer* n'est pas proposé sous systemd).
- **Windows** : touches **Windows + R**, taper `shell:startup`, **Entrée** : le dossier Démarrage s'ouvre ; y mettre `SatMe-PC-demarrage.cmd` (ou un raccourci vers `SatMe-PC.exe` : clic droit › Nouveau › Raccourci).

## Sécurité du matériel

- **Rien ne s'ouvre tout seul.** Un port série ne s'ouvre que choisi, et « Connecter » cliqué. Pas de recherche automatique.
- **RTS et DTR bas** d'origine. Le CAT Icom les lève (ses ponts USB en ont besoin) : **choisir le port du bon poste**. Le TS-2000 les garde bas, et un port qui renvoie nos propres mots (le port PTT d'un RigExpert) est refermé aussitôt.
- Sous Linux le système lève RTS/DTR un instant à chaque ouverture de port, avant que SatMe puisse les baisser : une raison de plus de n'ouvrir que le port voulu.
- **Le CAT n'émet que par le PTT de l'IC-9700** — tenu dans le panneau *Émission IC-9700* (un client, 2 s de garde, minuterie, relâché à la déconnexion et à la fermeture), ou pris par la carte *Émission FT8/FT4* le temps d'un message, jamais sans geste de l'opérateur (chien de garde de présence) ; `TX`, `KY` refusés par le pilote TS-2000. L'APRS par un TNC KISS n'émet que quand on envoie soi-même un message, sa position ou un statut.
- **L'alimentation LNB du MiniTiouner est coupée** tant qu'on ne la choisit pas.
- **L'ADALM-PLUTO et le bladeRF 2.0 n'émettent que depuis les onglets DATV et SSTV**, sur un clic confirmé, dans les règles ci-dessus ; leurs récepteurs n'écrivent jamais le côté émission. DATV et SSTV n'émettent jamais en même temps.
- **L'IC-9700 par le réseau ne fait que recevoir**, sauf *Émission par le réseau autorisée* cochée sur ce PC : alors le PTT seul passe et la voie son d'émission est demandée ; boîte d'accord, CW et mémoires vocales restent refusées avant d'atteindre le poste.
- **Rien ne part sur Internet sans une case cochée** : météo spatiale, partage SatNOGS, PSK Reporter, fond OpenStreetMap, salon de la bande large, envoi au carnet en ligne — tous coupés d'origine. Seule la recherche d'une nouvelle version est cochée d'origine : une question à GitHub par jour, sans rien envoyer de la station ; elle se décoche dans *Réglages › Démarrage › Mise à jour*. Rien n'est jamais téléchargé ni installé tout seul.
- **Les interfaces ne passent jamais en émission** : rigctld refuse le PTT, la molette USB accorde sans jamais émettre, l'ADS-B, l'AIS, le balayage, les mesures et le générateur ne font que recevoir, les profils du Montage ne s'appliquent pas pendant une émission ; le balayage du Soleil ne bouge le rotor qu'après confirmation.
- **Le HackRF One n'émet que depuis l'onglet DATV**, sur un clic confirmé, en essai en intérieur ou sur charge, son amplificateur RF toujours coupé et son gain à 20 dB au plus ; jamais vers QO-100.
- **Échap**, ou le voyant **TX** du bandeau, arrête toute émission (DATV, SSTV, FT8 / FT4, PTT de l'IC-9700, calibration I/Q, mire) ; il n'arrête que, ne démarre jamais rien.
- Une copie d'essai de SatMe-PC à côté de la station : `SATME_SANS_SERIE=1` (aucun port série ouvert).
