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

**Calage** · **Qualité** · **Balise** · **Mémoires** · **Poste & chaîne** · **Pointage**, à droite sous la saisie du carnet (et le panneau *Émission IC-9700* quand le poste en est un).

- **Calage** : **Caler sur la mesure** ; **Calage automatique** (la balise médiane mesurée toutes les 5 s, la dérive du LNB suivie par petits pas, jamais sur une mesure faible) ; **Verrouillage sur la balise** (coupé d'origine, voir plus bas) ; l'*Écart mémorisé* ; *À la main* : taper où tombe vraiment la balise (MHz ciel), **Appliquer** ou **Remettre à zéro**.
- **Qualité** : balise sur le bruit, écart, erreur et dérive du LNB sur l'heure, plancher de bruit ; **Stations entendues** (un clic : s'y accorder).
- **Balise** : la télémesure de la balise médiane (BPSK 400 bit/s, trames codées de 256 octets à la manière d'AO-40, blocs non codés de 512 octets). **Décoder la balise** pose un canal des *Décodeurs multiples* sur elle, **Retirer le canal**, **Essai** (un signal fabriqué), *octets bruts*. Les trames sont gardées dans `telemesure/`.
- **Mémoires** : les fréquences mémorisées ici (étiquette « QO-100 »), *Nom* puis **Mémoriser ici**, **Oublier**.
- **Poste & chaîne** : **Appliquer au poste** (le poste en CAT suit le cockpit ; le Doppler du satellite suivi est en pause et le carnet note sur QO-100) et **Appliquer à la clé SDR** ; le **Transpondeur** et *Balayer tout QO-100* (écoute) ; la **Chaîne de station** (une ou plusieurs, *Nouvelle chaîne…* puis **Ajouter**), l'**OL descente** et l'**OL montée** des convertisseurs ; *Mesurer un oscillateur* (une référence WebSDR et votre poste sur un même signal).
- **Pointage** : réglage initial, pointage de la parabole et Soleil.

<p align="center"><img src="images/pc-qo100-calage.webp" width="40%" alt="Cockpit QO-100, sous-onglet Calage : le calage automatique et le verrouillage sur la balise cochés, « balise cherchée » tant que le récepteur ne tourne pas, l'écart mémorisé"></p>

## Un LNB qui dérive

Un LNB sans référence extérieure bouge avec la température : quelques hertz par seconde après sa mise sous tension ou au soleil, parfois des sautillements de ±25 Hz en une seconde. Les tons de FT8 sont à 6,25 Hz les uns des autres : un tel LNB suffit à ne plus rien décoder. SatMe-PC fait trois choses, toutes en réception :

- **Le calage qui suit** : quand le *Calage automatique* voit une dérive réelle (plus de 1 Hz/s), la balise est mesurée chaque seconde et l'erreur prise sur la droite des 30 dernières secondes. Pendant que FT8 ou FT4 décode, les pas ne tombent que dans la dernière seconde du créneau.
- **Verrouillage sur la balise** (sous-onglet *Calage*, coupé d'origine) : la balise médiane suivie par une boucle de phase dans le flux I/Q brut ; ses sautillements sont ôtés de tout le transpondeur, sans à-coup ; correction bornée à ±250 Hz, qui lâche pour 30 s si elle s'agite trop. État : *balise cherchée*, ou *tient · N Hz rms ôtés*.
- **FT8 qui tolère la dérive** : la dérive commune d'un créneau (jusqu'à ±15 Hz/s) est cherchée sur les synchros, puis ôtée avant une seconde lecture.

Cela **atténue** le problème sans le régler : **la vraie réponse est un LNB tenu par une référence** — par exemple un LNB Twin dont la PLL prend un 25 MHz externe, donné par un GPSDO Leo Bodnar ; une sortie vers le MiniTiouner (qui alimente le LNB en 18 V), l'autre vers le bladeRF par un injecteur qui bloque le continu. Le [Montage](SatMe-PC-Montage-fr) sait dessiner ce plan.

## Émettre sur QO-100

- **En BLU / CW avec l'IC-9700** et ses convertisseurs : *Poste & chaîne* › **Appliquer au poste**, puis le panneau **Émission IC-9700** (PTT tenu, micro de la page) : voir [L'IC-9700 en émission](SatMe-PC-Reglages#lic-9700-en-émission).
- **En SSTV** (BLU haute, segments numérique ou mixte) avec un Pluto ou un bladeRF : [SSTV › Émettre une image](SatMe-PC-SSTV-fr#émettre-une-image).
- **En DATV** (bande large) : [DATV : émission](SatMe-PC-DATV-fr#émission).
