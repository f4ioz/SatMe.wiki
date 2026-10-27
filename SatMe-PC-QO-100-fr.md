🇬🇧 [English version](SatMe-PC-QO-100)

# SatMe-PC — le cockpit QO-100

← [Guide SatMe-PC](SatMe-PC-fr) · *Octobre 2026*

Le transpondeur à bande étroite de QO-100 sur un écran : le récepteur, le décodeur et la saisie du carnet côte à côte, la cascade du transpondeur dessous. La bande large (DATV) a sa page : [DATV](SatMe-PC-DATV-fr). Voir aussi [QO-100](QO-100-fr) pour le téléphone.

**Où** : espace **QO-100** (touche **2**).

<p align="center"><img src="images/pc-qo100-cockpit.webp" width="100%" alt="Cockpit QO-100, récepteur arrêté : les quatre étapes, le récepteur et son accord, le décodeur, la saisie du carnet, le plan de bande et ses segments sur la cascade, le calage automatique sur la balise"></p>

## En quatre gestes

1. **▶ Démarrer la réception QO-100** : un clic démarre le récepteur (clé RTL-SDR, ADALM-PLUTO, bladeRF, ou le SDR d'un SatMe-Node — derrière le LNB ou un convertisseur ; la liste à côté choisit lequel), le met sur QO-100 et envoie son son aux décodeurs et au carnet. **■ Arrêter** l'arrête. Si la DATV tient ce récepteur : **■ Arrêter la DATV, puis QO-100**.
2. **Cliquer un signal** dans la cascade : SatMe s'y accorde dans son mode (BLU, CW, FT8, SSTV, PSK31, RTTY) et ouvre le bon décodeur en bas.
3. **Noter le contact** à droite : le satellite QO-100, les fréquences et le mode sont déjà là.
4. La **balise médiane** est la référence : si l'écart est grand, cocher le *Calage automatique* (sous-onglet **Calage**).

**Comment ça marche** (encadré, **Compris ✕** le range ; **? Aide** le rouvre) rappelle ces gestes. **Schéma** montre par-dessus l'onglet la chaîne en œuvre, dessinée par le [Montage](SatMe-PC-Montage-fr).

## Le récepteur

- **Descente (ciel)**, **Montée**, **Niveau**, **Mode** (BLU, CW, FT8, FT4, SSTV, PSK31, RTTY).
- Accord : **−1 k**, **−100**, **+100**, **+1 k**, **Balise médiane**, **Centre**, *Aller à* (MHz ciel) puis **Aller** ; au clavier **← →** 100 Hz, **↑ ↓** 1 kHz ; la molette USB.
- **Haut-parleur du PC**, **🔈 Écouter ici** (dans ce navigateur), **Volume**, **Silencieux**, **CAG**.
- **Reprise après un arrêt** : un bandeau « 📡 Tu recevais QO-100 quand SatMe s'est arrêté » propose **Reprendre QO-100** ou **Non merci** ; *Réglages › Satellites › QO-100 au démarrage* le fait tout seul. Réception seulement.

## La cascade du transpondeur

Carte **Transpondeur à bande étroite** : **Affichage** (palette, contraste, luminosité, drapeaux des mémoires), **Mémoires**, **Mesures** (voir [SDR](SatMe-PC-SDR-fr#mesures)), **Largeur** (500 à 20 kHz).

- **Classement des signaux** : chaque signal nommé sur la cascade (BLU, CW, FT8, FT4, PSK31, RTTY, SSTV, porteuse, balises, numérique large, inconnu), coloré par classe avec sa confiance. Il ne tourne que tant que la page le regarde.
- **Plan de bande** (AMSAT-DL) sur la réglette, la règle de chaque segment au survol. **Fréquence d'urgence** (10 489,858 – 10 489,865) : contour et bandeau rouges ; SatMe n'y envoie jamais la montée au poste de lui-même — seulement accordée à la main.
- **⚠ LEILA** : quand la sirène de la station sol est entendue (la station écoutée émet plus fort que les balises), un avertissement rouge 10 s.
- **Bande large DATV — station sol, par Internet** (case sous la cascade, décochée d'origine) : la bande large sous le transpondeur étroit ; un clic sur un signal y accorde le récepteur DATV.

## Le décodeur

Sous le récepteur, **Décodeur** : **Auto** (celui du signal cliqué), **Phonie**, **CW**, **FT8 / FT4** (**▶ Décoder**, *Onglet FT8 complet ›*), **SSTV** (*Caler maintenant*, *Onglet SSTV ›*), **PSK31 / RTTY**, **Multiples**.

- **PSK31 / RTTY** : *Décoder*, le mode, la fréquence audio (auto), pour RTTY 45,45 / 50 / 75 Bd, 170 / 425 / 850 Hz, *inversé*, le silencieux ; **⧉** copier, **⤓** enregistrer, **✕** effacer. Lignes horodatées, votre indicatif en rose, les autres un clic pour la saisie.
- **Décodeurs multiples** (bouton **Multiples**, coupé d'origine) : jusqu'à **4 canaux** pris dans ce que voit le récepteur, chacun avec son décodeur (FT8, FT4, CW, SSTV, phonie, balise BPSK, ou simple écoute ; une seule SSTV, une seule phonie, une seule balise). Préréglages « FT8 + CW + phonie » et « FT8 + FT4 » ; **clic droit** (ou Maj + clic) sur un signal de la cascade : « Ajouter un décodeur ici ». Le son reste celui de l'accord principal, sauf le canal coché 🔈 ; un clic sur la fréquence d'un canal y accorde le récepteur principal.

<p align="center"><img src="images/pc-qo100-multiples.png" width="49%" alt="Cockpit QO-100 : le menu Décodeurs multiples, jusqu'à quatre canaux, les préréglages FT8 + CW + phonie et FT8 + FT4"></p>

## Les sous-onglets

**Calage** · **Qualité** · **Balise** · **Mémoires** · **Poste & chaîne** · **Émission** · **Pointage**, à droite sous la saisie du carnet (et le panneau *Émission IC-9700* ou *Émission Pluto* quand la montée passe par l'un d'eux).

- **Calage** : **Caler sur la mesure** ; **Calage automatique** (la balise médiane mesurée toutes les 5 s, la dérive du LNB suivie par petits pas, jamais sur une mesure faible) ; **Verrouillage sur la balise** (coupé d'origine, voir plus bas) ; l'*Écart mémorisé* ; *À la main* : taper où tombe vraiment la balise (MHz ciel), **Appliquer** ou **Remettre à zéro**.
- **Qualité** : balise sur le bruit, écart, erreur et dérive du LNB sur l'heure, plancher de bruit ; **Stations entendues** (un clic : s'y accorder).
- **Balise** : la télémesure de la balise médiane (BPSK 400 bit/s, trames codées de 256 octets à la manière d'AO-40, blocs non codés de 512 octets). **Décoder la balise** pose un canal des *Décodeurs multiples* sur elle, **Retirer le canal**, **Essai** (un signal fabriqué), *octets bruts*. Les trames sont gardées dans `telemesure/`.
- **Mémoires** : les fréquences mémorisées ici (étiquette « QO-100 »), *Nom* puis **Mémoriser ici**, **Oublier**.
- **Poste & chaîne** : **Appliquer au poste** (le poste en CAT suit le cockpit ; le Doppler du satellite suivi est en pause et le carnet note sur QO-100) et **Appliquer à la clé SDR** ; le **Transpondeur** et *Balayer tout QO-100* (écoute) ; la **Chaîne de station** (une ou plusieurs, *Nouvelle chaîne…* puis **Ajouter**), l'**OL descente** et l'**OL montée** des convertisseurs — liés dans les deux sens aux lignes « Chaîne QO-100 » de la [table des convertisseurs et transverters](#convertisseurs-calibration-et-alignement) ; *Mesurer un oscillateur* (une référence WebSDR et votre poste sur un même signal).
- **Émission** : le profil de montée (Fixe, Portable…), la PIRE estimée et la puissance conseillée, les réglages du Pluto ; voir [Émettre sur QO-100](#émettre-sur-qo-100).
- **Pointage** : réglage initial, pointage de la parabole et Soleil.

<p align="center"><img src="images/pc-qo100-calage.webp" width="40%" alt="Cockpit QO-100, sous-onglet Calage : le calage automatique et le verrouillage sur la balise cochés, « balise cherchée » tant que le récepteur ne tourne pas, l'écart mémorisé"></p>

## Convertisseurs, calibration et alignement

- **La table des convertisseurs et transverters** (*Réglages › Poste et rotor › Convertisseurs et transverters*) : une ligne par boîte entre l'antenne et un appareil — bande RF (côté ciel), OL, *Inversé*, et devant quoi : **Clé SDR**, **CAT RX**, **CAT TX**. La première ligne active qui couvre la fréquence gagne ; préréglages QO-100 (LNB 9750 vers la clé, LNB + convertisseur vers 2 m ou 70 cm, montée 2400 depuis 432 ou 144). L'ancien réglage du cockpit y devient les lignes « Chaîne QO-100 », liées à *Poste & chaîne*. **Sans ligne qui convertit, rien n'est envoyé au poste** (10 489 MHz n'est pas une fréquence d'IC-9700) : la pastille *Poste* passe en jaune. Au survol des fréquences RX / TX du cockpit : « FI envoyée au poste : … MHz ». Détails : [Réglages](SatMe-PC-Reglages).
- **Calibrer la clé SDR…** (bouton de la table, ou à côté de l'erreur en ppm de l'onglet SDR) : sur une balise CW ou PSK de QO-100, le ton FCCH d'un relais GSM ou une fréquence connue, SatMe trouve le pic, donne l'erreur de la clé en ppm (**Enregistrer**) et, derrière un LNB, son **oscillateur réel** (**Corriger l'OL de cette ligne**). Une seule mesure ne sépare pas les deux erreurs : calibrer d'abord la clé sur une référence terrestre, puis la balise. Ensuite, remettre à zéro le calage du cockpit.
- **Aligner…** (onglet **Suivi**, carte **Fréquences (Doppler)**) : pour un transpondeur linéaire, pas à pas et gardé par satellite — la descente sur la balise (calage RX), puis la montée avec tes points (décalage TX ; **tu passes toi-même en émission**, l'assistant jamais), **Mémoriser pour ce satellite**.

## Un LNB qui dérive

Un LNB sans référence extérieure bouge avec la température : quelques hertz par seconde après sa mise sous tension ou au soleil, parfois des sautillements de ±25 Hz en une seconde. Les tons de FT8 sont à 6,25 Hz les uns des autres : un tel LNB suffit à ne plus rien décoder. SatMe-PC fait trois choses, toutes en réception :

- **Le calage qui suit** : quand le *Calage automatique* voit une dérive réelle (plus de 1 Hz/s), la balise est mesurée chaque seconde et l'erreur prise sur la droite des 30 dernières secondes. Pendant que FT8 ou FT4 décode, les pas ne tombent que dans la dernière seconde du créneau.
- **Verrouillage sur la balise** (sous-onglet *Calage*, coupé d'origine) : la balise médiane suivie par une boucle de phase dans le flux I/Q brut ; ses sautillements sont ôtés de tout le transpondeur, sans à-coup ; correction bornée à ±250 Hz, qui lâche pour 30 s si elle s'agite trop. État : *balise cherchée*, ou *tient · N Hz rms ôtés*.
- **FT8 qui tolère la dérive** : la dérive commune d'un créneau (jusqu'à ±15 Hz/s) est cherchée sur les synchros, puis ôtée avant une seconde lecture.

Cela **atténue** le problème sans le régler : **la vraie réponse est un LNB tenu par une référence** — par exemple un LNB Twin dont la PLL prend un 25 MHz externe, donné par un GPSDO Leo Bodnar ; une sortie vers le MiniTiouner (qui alimente le LNB en 18 V), l'autre vers le bladeRF par un injecteur qui bloque le continu. Le [Montage](SatMe-PC-Montage-fr) sait dessiner ce plan.

## Émettre sur QO-100

Quatre façons de monter au satellite :

- **Bande étroite en BLU, CW ou FT8** — depuis le sous-onglet **Émission** du cockpit, par l'**ADALM-PLUTO en direct sur 2,4 GHz** ou l'**IC-9700 avec un convertisseur** : ci-dessous.
- **FT8 / FT4 par l'IC-9700** — depuis l'onglet **FT8/FT4** (carte **Émission FT8/FT4**), le poste mis en USB-D tout seul, jamais sans opérateur : [FT8 / FT4 en émission](SatMe-PC-FT8-FT4-fr). Dans le segment numérique, plus faible que la balise.
- **SSTV** (BLU haute, segments numérique ou mixte) avec un Pluto ou un bladeRF : [SSTV › Émettre une image](SatMe-PC-SSTV-fr#émettre-une-image).
- **DATV** (bande large) : [DATV : émission](SatMe-PC-DATV-fr#émission).

> **Où on en est (octobre 2026)** : l'émission bande étroite est écrite et essayée avec le poste simulé et le Pluto tenu sur son essai sur charge. Elle n'a **pas encore été essayée sur l'air avec le vrai matériel**. Avance pas à pas (voir [Un premier essai](#un-premier-essai-pas-à-pas)) et regarde ton propre signal face à la balise.

<p align="center">
<img src="images/pc-qo100-emission.webp" width="49%" alt="Cockpit QO-100 (démonstration, générateur d'essai du SDR) : les signaux nommés sur la cascade, le plan de bande, le panneau Émission IC-9700 et le panneau Émission Pluto bridé à -40 dB sur charge, montée 2400,200 MHz liée au cockpit">
<img src="images/pc-qo100-profil.webp" width="49%" alt="Le sous-onglet Émission, carte Profil de montée : Fixe ou Portable ; ADALM-PLUTO en direct sur 2,4 GHz, hélice 20 tours circulaire droite sans parabole (15 dBi), 10 W, 1,5 dB de pertes ; PIRE estimée 23,5 dBW, 10 W conseillés à la sortie de l'ampli">
</p>

### Deux chaînes

- **ADALM-PLUTO en direct sur 2,4 GHz** — le panneau **Émission Pluto** (colonne de droite) tient le PTT. **BLU** (bande latérale haute) depuis le **micro du navigateur** ou une **carte son de ce PC** : pour **FT8**, la sortie son de WSJT-X vers une carte son virtuelle ou une boucle, source « carte son du PC ». **CW** : un texte envoyé à la vitesse choisie (le PTT pris et rendu tout seul), ou **Touche** maintenue : une porteuse 700 Hz au-dessus du cadran, manipulée sans clics. La montée suit le cockpit (**liée**, pendant l'émission aussi) ou se tape à la main.
- **IC-9700 + convertisseur** — le panneau **Émission IC-9700** ([L'IC-9700 en émission](SatMe-PC-Reglages#lic-9700-en-émission)). Montée = fréquence du poste + OL du convertisseur (la ligne *CAT TX* de la [table des convertisseurs](#convertisseurs-calibration-et-alignement), liée à *Poste & chaîne* ; mesuré), affichée à l'écran ; montée et descente liées sans inversion ; le calage sur la balise ne corrige que la descente. *Appliquer au poste* coché, **le PTT est refusé sur une balise** ou hors du plan, et **LEILA entendue le relâche**. **Mesurer l'OL sur ma descente** : SatMe passe l'IC-9700 en CW (une porteuse), la retrouve sur la descente et garde l'oscillateur réel du convertisseur dans la chaîne.

### Le plan de bande

Le **plan de bande AMSAT-DL** est appliqué par mode, au signal entier : BLU dans les segments phonie et mixte, CW dans le sien et le mixte, numérique dans les siens et le mixte. **Jamais** sur une balise, la diffusion ni la fréquence d'urgence. Quand la montée tombe dehors, le panneau dit pourquoi et un bouton accorde le cockpit sur la fréquence de départ du mode.

### La correction du Pluto

L'**oscillateur du Pluto est garé sous le transpondeur** (2399,6 MHz) et le signal y est monté numériquement : ni sa fuite ni son image n'arrivent au satellite. Son quartz se trompe un peu — **1 ppm = 2,4 kHz sur QO-100** — d'où sa **correction** : saisie en Hz à 2400 MHz, ou **mesurée sur la descente** (sur l'air, en CW touche enfoncée : la porteuse retrouvée par le récepteur calé sur la balise).

### Les profils de montée : Fixe et Portable

Le sous-onglet **Émission** choisit un **profil de montée** : la chaîne, l'antenne, l'ampli (sa puissance, son gain s'il est connu) et les pertes de câble. **Fixe** / **Portable** d'un clic, d'autres à volonté (*Modifier ce profil*).

| Antenne | Usage type |
|---|---|
| parabole 80 cm + source POTY | la station fixe |
| parabole 35 cm + hélice | le portable |
| hélice 20 tours circulaire droite, sans parabole | un début simple, fixe ou portable |
| une autre | son gain saisi |

SatMe en tire une **PIRE estimée** et une **puissance conseillée** pour rester sous la balise (3 dB sous elle en BLU, 6 en CW, 10 en numérique). C'est un **ordre de grandeur**, dit comme tel : la vraie mesure reste ton propre signal comparé à la balise sur la descente. **Voir au Montage** ouvre un plan qui dessine le profil (« QO-100 fixe : Pluto + hélice 20 tours », « QO-100 portable : Pluto + parabole 35 cm » ; rien n'est remplacé) — le catalogue du [Montage](SatMe-PC-Montage-fr) a l'hélice 2,4 GHz et la parabole de 35 cm.

### Sécurité

- **Rien n'émet tout seul** : ni au démarrage, ni depuis un réglage, ni après une reconnexion. Le Pluto est mis en route à chaque appui et coupé (oscillateur éteint) à chaque relâche.
- **PTT** tenu par le bouton (ou la barre d'espace), ou **maintenu** (un clic émet, un autre relâche — pour FT8). Relâché par **2 s** sans nouvelles de la page, la **minuterie** (1 à 10 min), une fréquence devenue interdite, et **LEILA** : entendue, l'émission est coupée tout de suite et aucun nouvel appui n'est pris pendant 15 s. **Échap** et le bandeau TX rouge coupent tout.
- **Essai sur charge d'abord** : *sur charge* bride le gain du Pluto à **−40 dB** sous un bandeau rouge. Chaque démarrage de SatMe-PC y revient ; le quitter (sur le PC de la station seulement) demande une confirmation, et le premier PTT sur l'air aussi.
- **Plafond** : le gain Pluto le plus haut, sous celui de la station (*Réglages › Poste et rotor › ADALM-PLUTO*, *Gain d'émission maximal*). Depuis une autre machine : seulement avec *émission par le réseau autorisée*. Indicatif obligatoire.
- **Ton signal vs balise** : pendant l'émission, le panneau compare ton niveau à celui de la balise quand SatMe entend la descente (une clé SDR derrière le LNB). Jamais plus fort que la balise.
- Pendant que le Pluto émet, il ne reçoit pas, et DATV, SSTV, la correction I/Q et l'IC-9700 attendent (et inversement). Un Pluto absent est recherché toutes les 5 s tant que la page est ouverte ; le panneau le dit.

### Un premier essai, pas à pas

1. **Recevoir d'abord** : la descente doit être entendue par un autre récepteur (une RTL-SDR ou un bladeRF derrière le LNB, ou un SatMe-Node), le calage sur la balise en marche (*Calage*). C'est lui qui montrera ton signal.
2. **Réglages** : ton indicatif dans *Réglages › Ma station* ; l'adresse du Pluto dans l'onglet **SDR** ; le gain d'émission maximal dans *Réglages › Poste et rotor › ADALM-PLUTO*.
3. **Sur charge** : la sortie du Pluto (ou de l'ampli) sur une charge fictive, *sur charge* coché. Choisis le profil, un mode, puis essaie le PTT : le panneau, le bandeau TX, Échap, la minuterie, l'onglet fermé (relâché au bout de 2 s). Une clé SDR à côté, ou la sortie du Pluto par un atténuateur, montre la porteuse là où elle doit être.
4. **La correction** : saisis l'erreur du Pluto si tu la connais ; sinon garde-la pour la première porteuse sur l'air.
5. **Sur l'hélice** (ou la parabole) : décoche *sur charge* (confirmation), gain bas, **CW** dans le segment CW, une courte **Touche**. Retrouve ta porteuse sur la descente, puis **mesure la correction** dessus.
6. **Monte doucement**, en regardant *ton signal vs balise* : sous la balise, toujours. Puis la BLU, puis FT8 avec *maintenu*.
7. Si **LEILA** retentit, tu étais trop fort : le PTT est déjà relâché ; baisse le gain avant de réessayer.
