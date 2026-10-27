🇬🇧 [English version](SatMe-PC-SDR)

# SatMe-PC — le récepteur SDR

← [Guide SatMe-PC](SatMe-PC-fr) · *Octobre 2026*

Le récepteur de la station : clé RTL-SDR, ADALM-PLUTO, bladeRF 2.0, la FI de l'IC-9700, le SDR d'un SatMe-Node, un fichier I/Q ou le générateur d'essai. Spectre, cascade, mémoires, balayage, nettoyage du son, I/Q, mesures. **Réception seulement** : l'onglet SDR n'émet jamais.

## Le récepteur

<p align="center"><img src="images/pc-sdr.png" width="100%" alt="Onglet SDR avec le générateur d'essai : 145,800 MHz, la loupe, le spectre de 176 kHz et la cascade avec une porteuse, une CW, une BLU, une FM, un appel FT8 et une image SSTV fabriqués ; à gauche l'écoute, la démodulation et le nettoyage du son"></p>

**Où** : espace **Station** (touche **6**) › **SDR**.

**Écouter, pas à pas** :

1. Carte **La clé** : le **Récepteur** — *Clé RTL-SDR (rtl_tcp)*, *ADALM-PLUTO (réseau)*, *bladeRF 2.0 (USB)*, *IC-9700 FI (son du poste)*, *SDR du SatMe-Node (réseau)*, *Fichier I/Q (relecture)*, *Générateur d'essai* — et sa liaison (repli *Liaison rtl_tcp* : hôte et port, *Lancer rtl_tcp sur ce PC*, *Alimenter l'antenne (bias-tee)* ; *Liaison ADALM-PLUTO* : 192.168.2.1, port 30431 ; *bladeRF 2.0 (bladeRF-cli)* : **Détecter** ; *SDR du SatMe-Node* : la carte et le débit du flux) ; **Gain**, *CAG numérique*, **Erreur** en ppm (**Appliquer**).
2. **Démarrer** (en haut de la carte du récepteur).
3. **Écoute** : *Le satellite suivi* et *Corriger le Doppler*, ou *Sinon (MHz)* une fréquence puis **Écouter** (ou Ctrl+K : « 145,8 »).
4. **Démodulation** : **Mode** (*celui de l'émetteur*, NFM, USB, LSB, AM), **Largeur**, **Silencieux**, **Sous-ton** ; *Désaccentuation* (à couper pour la SSTV et la télémesure) ; *Haut-parleur*. Le son va aussi aux décodeurs (SSTV, APRS, FT8) et à l'enregistrement, à la place de la carte son.

Au-dessus du spectre : **Largeur vue** (12 à 176 kHz), **Caler sur le pic**, **Recentrer**, **🗣 Caler sur la voix**, **Affichage**, **Mémoires**, **＋**, **Balayage**, **Mesures**, **I/Q**, **⟲ crêtes** ; dessous, le **Vernier** et la **Loupe** (3 à 20 kHz autour de l'écoute ; Maj + clic : notch).

L'onglet **SDR** : l'écoute (le satellite suivi, Doppler corrigé, ou une fréquence), la démodulation (NFM, USB, LSB, AM ; largeur, silencieux, désaccentuation), le spectre et la cascade, le vernier et la loupe. Le spectre : un clic s'y accorde, la molette zoome, glisser déplace la vue dans les 176 kHz que voit le récepteur, les bords de la bande passante se tirent ; la cascade : la molette accorde ; au clavier ← → un pas, ↑ ↓ dix pas. **Réception seulement.**

### L'échelle des satellites

**L'échelle des satellites** (entre le spectre et la cascade) : chaque descente connue dans la vue, là où ta station l'entend maintenant (Doppler et correction manuelle du satellite compris). **Vert** : au-dessus de l'horizon ; **blanc** : lever dans les 5 min ; **gris** : couché (sa trace peut rester visible). Un transpondeur linéaire est une bande dont les bords suivent le Doppler (**bleue** quand il est levé). L'émetteur suivi est mis en valeur, les favoris en gras ; au survol : nom, mode, Doppler, élévation/azimut, temps jusqu'à l'AOS ou au LOS. Un clic sur un nom suit cet émetteur ; dans une bande, s'y accorde en gardant la place dans la bande quand le Doppler la déplace ; ailleurs, une fréquence fixe. Le rectangle orange est la bande passante : la molette dessus accorde finement (**Alt** : dix fois plus vite) ; ailleurs la molette zoome, glisser déplace la vue, pincer zoome sur un téléphone. **Ctrl + molette** ou **Ctrl + glisser** sur un satellite règle sa *correction manuelle* (gardée pour lui, la même que la calibration RX du panneau du satellite). La démonstration (`--demo`) met les signaux de son générateur d'essai sur les satellites levés dans la vue.

**Calibrer la clé SDR…** (à côté de l'erreur en ppm, ou dans la table des convertisseurs) : sur une balise QO-100, le ton FCCH d'un relais GSM ou une fréquence connue, SatMe trouve le pic et donne l'erreur de la clé en ppm, à enregistrer d'un clic, et derrière un LNB son oscillateur réel. Le détail : [Convertisseurs, transverters et calibration](SatMe-PC-Reglages#convertisseurs-transverters-et-calibration).

### CTCSS

- **CTCSS** : en NFM, le sous-ton entendu (les 50 tons de 67,0 à 254,1 Hz) est lu sous la voix en moins d'une seconde et affiché à côté du niveau (« CTCSS 67,0 Hz », sa déviation au survol). **Sous-ton** (carte Démodulation, *aucun* d'origine) : le silencieux sur sous-ton — le son (haut-parleur, décodeurs, phonie) ne passe que tant que ce ton est entendu. Réception seulement ; le générateur d'essai peut en mettre un sous son signal FM.

### Mémoires et plan de bandes

**Mémoires** (et **＋** pour la fréquence écoutée) : des fréquences nommées avec leur mode, leur largeur, leur sous-ton CTCSS, une **étiquette** et une couleur, rangées dans des **dossiers** (un niveau de sous-dossiers).

- Un clic sur une mémoire y accorde le récepteur : dans la vue, par le décalage ; au-delà, le récepteur y va et ne suit plus le satellite.
- Glisser-déposer d'un dossier à l'autre, renommer, supprimer (les mémoires passent au dossier parent), trier, chercher, modifier dans la ligne ; une mémoire peut être **écartée du balayage**.
- Sur le spectre, de **petits drapeaux** : clic pour s'y accorder, clic droit pour la modifier. Filtre par étiquette.
- Gardées par SatMe-PC (`memoires-sdr.json`) ; **Exporter** / **Importer** en JSON, sans doublons, d'un PC à l'autre.
- **Plan de bandes** : un liseré coloré en haut du spectre — IARU Région 1 pour 2 m, 70 cm, 23 cm, 13 cm et 3 cm, et celui de QO-100. Il se remplace bande par bande avec un fichier `plan-bandes.json` dans le dossier de SatMe-PC (le plan d'origine se télécharge depuis **Affichage** comme modèle).
- **Pile de bandes** : les boutons de bande (2 m, 70 cm, 23 cm, 13 cm, 3 cm / QO-100) gardent les trois dernières fréquences, modes et largeurs restés plus de 5 s ; appuyer encore sur la bande passe de l'une à l'autre.

### Balayage

**Balayage** (onglet SDR), réception seulement :

- **Ce qui est balayé** : les mémoires d'un dossier, une plage canal par canal (pas et mode au choix), ou une plage jugée tranche par tranche sur le spectre large.
- **S'arrêter** sur un niveau au-dessus du bruit ou sur l'ouverture du silencieux ; **repartir** quand le signal tombe, après un temps, ou à la main ; un **canal prioritaire** revu toutes les N secondes ; les canaux écartés sautés ; les signaux trouvés gardés comme mémoires.
- Les pas du balayage ne sont jamais écrits dans les réglages ; à l'arrêt, la fréquence est gardée une fois, ou celle d'avant rendue (*revenir à la fréquence d'avant*, et toujours quand rien n'a été trouvé). Refusé quand la DATV, l'ADS-B, QO-100, une sonde ou METEOR tient le récepteur ; un accord à la main l'arrête.

<p align="center">
<img src="images/pc-sdr-balayage.png" width="49%" alt="Le menu Balayage : mémoires, plage canal par canal ou par le spectre, pas et mode, seuil, reprise, canal prioritaire, et à l'arrêt rester sur le signal ou revenir">
<img src="images/pc-sdr-mesures.png" width="49%" alt="Mesures du récepteur, la balise QO-100 sur 24 h : son niveau au-dessus du bruit et l'erreur du LNB, du soir au soir">
</p>

### Affichage

Le bouton **Affichage** règle le spectre et la cascade, gardé dans ce navigateur (**défaut** revient à l'origine) :

- **Moyenne** sur 2 à 16 trames ; **crêtes tenues** (fixes ou descendant de 1, 3 ou 10 dB/s) et **minimum tenu**, effacés par ⟲ ;
- **Niveaux** : *auto* (le bas sur le bruit, le haut sur le plus fort signal), ou une référence et une plage (30 à 120 dB) ;
- **Cascade** : sept palettes, contraste, luminosité, noir posé sur le bruit, vitesse ;
- **Accord** : molette *à inertie* (un tour rapide lance l'accord, qui ralentit), pas en BLU / CW (1 à 100 Hz) et en FM / AM (100 Hz à 12,5 kHz) ;
- **Repères** : le plan de bandes, les drapeaux des mémoires.

### Nettoyage du son

Sous la démodulation (onglet SDR et cockpit QO-100), réglé pour chaque mode (USB, LSB, NFM, AM) et gardé ; **tout est coupé au départ**.

- **NB** (antiparasite) : les claquements très courts (alimentation à découpage, alimentation du LNB) repérés sur les échantillons I/Q bruts et effacés avant tout filtre ; seuil et largeur dans *Réglages fins du nettoyage*.
- **Notch auto** : jusqu'à trois porteuses fixes qui sifflent dans la voix, creusées ; en CW une note doit tenir 2 s avant d'être creusée, la manipulation passe.
- **Notch** : un creux étroit à la fréquence audio donnée ; **Maj + clic** sur le spectre ou la loupe le pose sur une porteuse.
- **Réduction de bruit** légère, moyenne ou forte : le souffle baisse entre les mots et sous la voix (29 ms de retard, en pause silencieux fermé).
- **CAG** du son en BLU et AM : lente, moyenne ou rapide.

### I/Q : remonter le temps, enregistrer, rejouer

Le bouton **I/Q** garde les échantillons bruts du récepteur (1,0584 Méch/s : 127 Mo par minute depuis une clé RTL, 254 Mo depuis le Pluto, le bladeRF ou le générateur), au format **SigMF** (`.sigmf-data` et `.sigmf-meta` : fréquence, date, satellite, mode).

- **Remonter le temps** (coupé d'origine) : les 1 à 10 dernières minutes gardées en permanence dans un fichier de taille fixe sur le disque ; **Garder les dernières minutes** en fait un enregistrement — le signal entendu trop tard n'est pas perdu.
- **● Enregistrer** : de 1 à 60 minutes au plus.
- **Rejouer** : le *Récepteur* **Fichier I/Q** prend l'enregistrement comme récepteur ; spectre, démodulation et décodeurs (SSTV, CW, FT8, phonie) travaillent dessus. Pause, position, vitesse ×1 / ×2 / ×4, en boucle, et *tranches FT8* (repartir calé sur les créneaux de 15 s). Des fichiers bruts (`.cu8`, `.cs8`, `.cs16`, `.cf32`) déposés dans le dossier se rejouent aussi.
- Ce qui est décodé d'un enregistrement est marqué « relecture » (daté de l'enregistrement), jamais pris pour une vraie réception : ni journal, ni planche, ni PSK Reporter, ni SatNOGS, ni « nouvelle image » ; les trames APRS sont comptées, jamais gardées, et aucun enregistrement automatique de passage ne démarre.

### Générateur d'essai

Le *Récepteur* **Générateur d'essai** : un faux récepteur, sans antenne ni matériel — du bruit (fort, moyen, faible) et des signaux autour de la fréquence écoutée, chacun avec son décalage et son S/B : porteuse, CW manipulée (texte et vitesse au choix), BLU (voix de synthèse), ton FM (avec un sous-ton CTCSS au choix), appel FT8 dans les créneaux pairs, images SSTV en FM étroite, PSK31, RTTY, « Paquets 9600 » (télémesure et image SSDV). **Écouter** règle le mode et le décalage pour l'entendre. Rien n'est émis ; les images SSTV s'affichent sans être gardées, rien ne part à PSK Reporter.

### Mesures

Le bouton **Mesures** (onglets SDR et QO-100), réception seulement :

- **Niveau dans le temps** : le canal écouté, un **repère** posé à quelques kHz de l'écoute (il suit le Doppler), le plancher de bruit, ou la balise QO-100 au-dessus du bruit ; sur 10 min, 1 h ou 24 h, en **CSV** (moyenne, minimum, maximum, UTC).
- **Bruit solaire** (facteur Y) : viser le **ciel froid**, *Mesurer*, puis le **Soleil**, *Mesurer* ; le rapport Soleil / ciel froid face à l'attendu, calculé d'après le diamètre et le rendement de la parabole, la T<sub>sys</sub> et le flux solaire du jour (SFU à 10,7 cm, tapé à la main : rien n'est pris sur Internet). **Balayer** : une grille autour du Soleil par le rotor (rotctld ou simulé), après confirmation, dans ses butées ; « Arrêter » stoppe le rotor.
- **Balise QO-100 · 24 h** : un point par minute tant que la balise est suivie — son niveau au-dessus du bruit et l'erreur du LNB ; la dérive de la nuit au jour.

## Matériel SDR

Le *Récepteur* de l'onglet **SDR** choisit le récepteur ; tout marche pareil avec chacun : Doppler, QO-100 (derrière le LNB, FI vers 739 MHz, ou derrière un convertisseur), le cockpit, la cascade et le panorama, le classement des signaux, le son pour les décodeurs (FT8, SSTV, APRS, phonie, LEILA), METEOR, les radiosondes. L'**accord fin** comme sur le téléphone : le vernier (N Hz par cm, avec élan), la loupe autour de la fréquence écoutée, le calage sur la voix en BLU (Réglages › Accord fin). La BLU et l'AM ont une CAG à maintien.

| Matériel | Liaison | Reçoit | Émet |
|---|---|---|---|
| Clé **RTL-SDR** | rtl_tcp, sur ce PC (démarré pour vous) ou sur le réseau | environ 24 MHz – 1,7 GHz | — |
| **ADALM-PLUTO** | réseau (câble USB : 192.168.2.1, port 30431 ; ou Wi-Fi / Ethernet) | 70 MHz – 6 GHz | DATV, SSTV |
| **bladeRF 2.0** micro | USB 3, par bladeRF-cli (Linux) | 70 MHz – 6 GHz | DATV, SSTV |
| **HackRF One** | USB, par hackrf_transfer | — | essais DATV seulement (intérieur, charge) |
| **MiniTiouner** | USB, par LongMynd (ou un SatMe-Node) | DVB-S / S2 | — |
| **IC-9700 FI** | le son du poste réglé en FI (réseau ou carte son USB) | la FI de 12 kHz, ±3,6 ou ±7,5 kHz | — |

### ADALM-PLUTO

Rien à installer : SatMe parle directement à son serveur IIO. Sur son câble USB il répond sur **192.168.2.1** (port 30431) ; en Wi-Fi ou Ethernet, donner son adresse.

- **Le récepteur ne fait que recevoir.** Il règle l'oscillateur RX, le débit, la bande analogique et le gain, et rien d'autre : il n'ouvre jamais l'émetteur, n'écrit jamais ses réglages, ne touche ni à son disque USB ni à son `config.txt`. Seul le code de l'émetteur (DATV, SSTV) écrit du côté émission.
- Il tourne à 2,1168 MS/s, ramenés aux 1,0584 MS/s de la clé ; ses 12 bits sont gardés jusqu'au démodulateur. Environ 8,5 Mo/s sur le câble.
- **Gain** : *automatique* est la CAG lente de l'AD936x ; sinon de 0 à 71 dB. La ligne d'état montre la carte et son micrologiciel. Débranché, ou muet trois secondes : la réception s'arrête et dit pourquoi.

### bladeRF 2.0 (USB)

Un **Nuand bladeRF 2.0** (micro xA4…) sur un port **USB 3**, piloté par l'outil **bladeRF-cli** en mode interactif, les échantillons (SC16 Q11) passant par un tube nommé.

- **Installation (Linux)** : `sudo apt install bladerf` (bladeRF-cli, libbladeRF et la règle udev). Le **FPGA** se charge tout seul à l'ouverture depuis `~/.config/Nuand/bladeRF/hostedxA4.rbf` (ou `/usr/share/Nuand/bladeRF/`) : y déposer le fichier `.rbf` de son modèle. La règle udev du paquet donne l'accès au groupe **plugdev** : `sudo usermod -aG plugdev $USER`, se reconnecter, débrancher et rebrancher. Vérifier avec `bladeRF-cli -p`.
- **Détecter** (onglet SDR ou carte Émission) lance `bladeRF-cli -e info -e version` : lecture seule, il affiche le modèle, le numéro de série, le FPGA et le micrologiciel ; ce numéro sert ensuite à ouvrir la carte. Le dossier de bladeRF-cli se donne dans l'onglet SDR (vide : le PATH).
- **En réception** : comme le Pluto, 2,1168 MS/s ramenés à 1,0584 MS/s, 12 bits gardés ; gain *automatique* (CAG de l'AD9361) ou de 0 à 60 dB. Seulement des commandes RX1 ; muet trop longtemps ou débranché, la réception s'arrête et dit pourquoi.
- **En émission** : les règles du Pluto (même AD9361), QO-100 compris. Le gain est une atténuation (bladeRF-cli reçoit 66 + gain), **−50 dB d'origine**, jamais au-dessus du maximum des Réglages, **bridé à −40 dB** sur charge et en intérieur. Chaque réglage est vérifié dans la réponse de bladeRF-cli avant `tx start` ; une fois le flux parti, le gain est relu. Arrêt : `tx stop`, tube fermé, `quit`, puis l'outil terminé. Un bladeRF qui reçoit n'émet pas, et inversement.
- **Windows** : bladeRF-cli.exe ne peut pas écrire dans un tube nommé : le bladeRF n'est pour l'instant utilisable que sous Linux ; la page le dit.

### HackRF One (émetteur d'essai)

L'*Émetteur* de la carte Émission DATV propose aussi un **HackRF One**, pour essayer un récepteur — **jamais vers QO-100** : son convertisseur prend des échantillons de 8 bits, ses harmoniques et raies parasites demandent un filtre, et QO-100 demande un amplificateur. Le HackRF n'émet qu'en **essai en intérieur** et en **test sur charge**.

SatMe le pilote par `hackrf_transfer`, les échantillons sur son entrée standard en I/Q signés 8 bits, aux débits du Pluto, avec le filtre de bande de base le plus étroit qui laisse passer le signal :

`hackrf_transfer [-d NUMÉRO] -t - -f FRÉQ_HZ -s DÉBIT -b FILTRE_HZ -x VGA -a 0 -p 0`

- **Installation.** Linux : `sudo apt install hackrf` (il apporte `hackrf_transfer`, `hackrf_info` et les règles udev : débrancher et rebrancher le HackRF ensuite). Windows : les outils HackRF pour Windows (`hackrf_transfer.exe`, `hackrf_info.exe`) et le pilote WinUSB du HackRF ; donner leur dossier dans *Outils HackRF* s'ils ne sont pas dans le PATH.
- **Détection, en lecture seule.** *Détecter* lance seulement `hackrf_info` (il liste les cartes, n'émet rien). Rien d'autre ne tourne avant **ÉMETTRE** confirmé.
- **Faible puissance seulement.** L'amplificateur RF est **toujours coupé** (`-a 0` sur chaque ligne de commande ; une ligne sans lui, ou avec toute autre option, est refusée par le code), l'alimentation du port d'antenne coupée (`-p 0`), le gain VGA d'émission de 0 à **20 dB** au plus (le HackRF va jusqu'à 47).
- **Oscillateur décalé** (coché d'origine) : l'OL est accordé à côté du signal et la bande de base décalée en numérique, si bien que la fuite de l'OL tombe hors de la bande occupée ; en intérieur, l'OL et l'image restent dans la même bande amateur.
- **Arrêt** : l'entrée de l'outil fermée d'abord, puis il est terminé, puis tué. Arrêt quand l'outil meurt, dit le HackRF absent ou pris, ne prend plus d'échantillons depuis 3 s, à la fin du temps permis, quand la page se tait depuis 15 s, et à la fermeture de SatMe-PC.
