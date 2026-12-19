🇬🇧 [English version](SatMe-PC-SSTV)

# SatMe-PC — SSTV

← [Guide SatMe-PC](SatMe-PC-fr) · *Octobre 2026*

Recevoir la SSTV (ISS, cubesats, QO-100), ranger les images par diapo, les noter, les corriger, en faire une QSL ou le pack du diplôme ARISS ; émettre une image ; la mire d'essai. La planche a sa page : [Planche SSTV](SatMe-PC-Planche). Les campagnes reçues toutes seules : [Campagnes SSTV : l'auto-pilote](SatMe-PC-Passages-et-Agenda#campagnes-sstv--lauto-pilote).

**Où** : espace **Modes** (touche **4**) › **SSTV**. À gauche, toujours en vue : l'**image en direct**, l'état du décodeur, la qualité de réception, **● Enregistrer le son** et un raccourci d'émission (**ÉMETTRE** / **ARRÊT**). À droite, cinq sous-onglets : **Réception**, **Émission**, **Mire**, **Images**, **Réglages**.

<p align="center"><img src="images/pc-sstv-diapos.webp" width="100%" alt="SSTV, sous-onglet Images : la carte Diapos de la série (ARISS série 34, diapos reçues, horaire ajusté, passages à venir et diapos attendues) et la galerie rangée par diapo, chaque image notée"></p>

## Recevoir

**Où** : SSTV › **Réception**.

1. Cocher **Décoder la SSTV en direct** (aussi dans l'onglet Son, ou la puce **Son** du bandeau).
2. **Source** : *Auto : la clé SDR si elle joue, sinon la carte son*, *carte son (onglet Son)*, ou *Clé SDR*. Sans son, la colonne de gauche le dit (« Pas de son ») et propose le bouton qui le répare (« ▶ Démarrer le récepteur SDR », ou la carte son du poste).
3. **Mode** : *Auto (VIS)* — l'en-tête VIS dit le mode — ou un mode imposé (Robot 36, PD 120…). En mode imposé l'en-tête n'est plus attendu ; **⚡ Caler maintenant** commence l'image tout de suite sur la prochaine impulsion de synchro, **✕ Arrêter l'image** la finit (gardée si elle a assez de lignes) et réécoute.
4. Le petit spectre montre les tons (1200 synchro, 1500 noir, 1900 VIS, 2300 blanc) : le signal doit tomber entre 1500 et 2300 Hz.
5. **Calage automatique …** (coupé d'origine) : l'écart des tons est mesuré sur l'en-tête (lu sur ±1 kHz) et sur les tops de synchro, et la réception — la clé SDR, ou le poste quand la boucle CAT le pilote — est recalée de 20 Hz par seconde au plus, jusqu'à ±2 kHz. **↺ Remettre à zéro** rend l'accord d'avant et oublie les mesures.

L'image en direct est dessinée à sa vraie taille dès la première ligne (les lignes à venir sombres, celle qui arrive marquée). Chaque image est gardée dès un huitième de ses lignes, **avec son propre son** (`sstv/<nom>.png`, `.meta` et `.wav`) : elle pourra être redécodée ou corrigée plus tard. Le décodeur en direct ne se piège plus sur une durée de ligne fausse après un moment bruité ou un saut du son. La SSTV de l'ISS est sur **437,550 MHz FM en Robot 36** depuis les séries de 2026.

### Le satellite suivi, dans un encart

À côté de l'image en direct (au-dessus des sous-onglets ; dessous sur un téléphone), un encart rappelle **le satellite suivi** : son nom, le 🤖 quand une campagne de l'auto-pilote prend le passage, le mode SSTV et la fréquence de la descente quand on les connaît, la réception corrigée du Doppler ; le **ciel** du passage comme dans Suivi (l'arc, AOS, LOS, le point le plus haut, le satellite maintenant), un petit **globe** (trace au sol, empreinte, la station) ; **AOS, TCA, LOS** en heure locale et UTC, élévation max, azimut et élévation maintenant, distance, temps restant — ou le prochain passage. **▾** le replie, **✕** le masque (le remettre : *SSTV › Réglages › Affichage*), gardés par navigateur. Sans satellite suivi : « Aucun satellite suivi » et un lien pour en choisir un.

### La qualité de réception, en direct

Sous l'image en direct, pendant la réception (mesurée sur le son, sans rien changer à l'image décodée) :

- **Son** : le niveau en dBFS et sa crête ; « ⚠ Le son sature : baisser le volume ou le gain », « Son fort, près de saturer », « ⚠ Son trop faible : monter le volume », « Aucun son ».
- **Chaque ligne** de l'image en cours en petite barre : teinte claire si sa synchro est nette, ambre bruitée, rouge perdue.
- **S/B ≈ N dB (3 kHz)**, mesuré dans les tops de synchro (sous 10 dB : « synchros noyées dans le bruit »), et le compte des synchros nettes.
- **note ≈ N** : la note que l'image aura dans la galerie, estimée sur ses lignes reçues (à 4 points près d'habitude) ; « dernière ≈ N » après l'image.

<p align="center"><img src="images/pc-sstv-options.webp" width="100%" alt="SSTV : à gauche la qualité de réception sous l'image en direct (son −24 dBFS, une barre par ligne, S/B 28 dB, note ≈ 89) ; à droite le sous-onglet Réglages, Options SSTV : l'alerte de diapo manquante et les prochaines alertes, l'enregistrement de chaque passage, la rétention, l'image QSL, le pack ARISS de la série"></p>

## Les images

**Où** : SSTV › **Images**. Deux listes en tête : le **satellite** (*tous les satellites*, ou un seul) et la **vue** : *par diapo* (d'origine) ou *par réception* (toutes les images, la plus récente d'abord). **Planche SSTV ›** mène à la [planche](SatMe-PC-Planche). Les **images SSDV** des trois derniers jours y sont aussi, en cours ou complètes, avec leurs paquets reçus et manquants et les passages qui les ont apportées (voir [SSDV](SatMe-PC-SSDV-fr)).

### Par diapo : groupes, notes, badges

Une série ARISS envoie ses 12 diapos en boucle pendant des jours : une semaine de passages en donne des dizaines de copies. La vue **par diapo** les range :

- **Un groupe par diapo** : « Diapo 7/12 (lue) · ISS · 5 réceptions · meilleure ★★★★☆ 87 », la meilleure copie en tête ; un clic sur l'en-tête déplie le groupe (« ▸ voir les 5 » / « ▾ replier »). Les groupes de la série en cours d'abord, dans l'ordre des diapos ; les groupes sans numéro (« Diapo ? ») après. Les images sont comparées en petit, ciel sombre commun laissé de côté, avec n'importe quel décalage vertical (une image commencée en retard est le bas de la diapo) : les copies d'une même diapo se retrouvent ensemble.
- **La note de 0 à 100** sur chaque vignette (pastille en haut à gauche ; jaune à partir de 70, orange de 40 à 69, rose sous 40) : 100, moins la part de lignes manquantes, moins 1,1 × la part de lignes abîmées (moucheté d'un FM faible, bandes vertes, traînées), moins 4 par glissement de synchro (20 au plus). Le survol détaille : « Note 87/100 · 2 % manquant · 5 % de lignes abîmées · lue 7/12 ».
- **Le badge de la diapo** (en haut à droite, aussi sur la planche et dans la visionneuse) : **« 2/12 »** lu au bas de la diapo (les « SLIDE n/12 » des diapos ARISS, comparés aux chiffres vus — pas d'OCR ; chaque série a sa façon : **série 34** blanc et gras, **série 33** jaune et fin, souvent coupé par le bas de l'image ou remonté au milieu quand l'image a commencé en retard — 31 images sur 34 numérotées pour les 3 et 4 octobre 2026, une copie illisible prenant le numéro des autres copies de sa diapo) ; **« 2/12✎ »** donné à la main (trait ambre) ; **« ≈2/12 »** estimé d'après l'horaire de la série (gris, penché).
- **Le numéro de série** (« СЕРИЯ 33 ») est lu aussi : une image d'une autre série n'est plus comptée dans l'événement d'une série (« ARISS SSTV Series 34 »).
- **✨** sur une vignette : une version corrigée existe (à part).
- **⧉ Fusionner** dans l'en-tête d'un groupe de 2 copies ou plus ; une fois faite, « ⧉ fusion 96 » l'ouvre.

**⟳ Relancer l'analyse** mesure à nouveau chaque image, relit les numéros et refait les groupes ; les numéros et groupes donnés à la main restent. **Maj + clic** sur ce bouton les oublie aussi (après confirmation). Le tri se met à jour seul (« tri : N images à mesurer… »). Sur la page [Planche](SatMe-PC-Planche), on choisit à côté du bouton : **seulement les images de l'événement** de la planche (d'origine quand elle en a un) ou **toutes les images**.

### La carte « Diapos de la série »

En tête du sous-onglet, pendant une série annoncée dans [Activités à venir](SatMe-PC-Passages-et-Agenda#activités-à-venir--les-sources-en-ligne) ou une campagne de l'auto-pilote (et trois jours après) :

- **Les diapos** 1 à 12 en pastilles : vertes reçues (un clic ouvre la meilleure copie ; « ≈ » si le numéro est estimé), rouges manquantes.
- **L'horaire** : les diapos passent dans l'ordre, une toutes les 36 s + 2 min (156 s annoncées) ; chaque image numérotée est un repère, la période est ajustée sur eux (« Une diapo toutes les 158,99 s (± 0,03, ajustée ; annoncée 156 s) · 38 repères, écart moyen 7,1 s · boucle relancée 2 fois… · en ce moment : diapo 4 »). Un repère loin de la droite (plus de 40 s) est une relance de la boucle à bord : l'horaire repart de là.
- **Numéroter une image** : choisir l'image dans la liste (heure, passage et sa place dans le passage), le numéro, **Numéroter** — c'est le repère quand rien n'est lu. Le numéro vaut pour tout le groupe.
- **Manquent** : chaque diapo manquante et ses prochains bons passages (« 5 : aucun passage ne l'envoie en entier d'ici la fin »).
- **Le tableau des passages à venir** jusqu'à la fin de la série : pour chacun, les diapos attendues — en entier quand elles passent pendant que l'ISS est au-dessus de 5° (ou de l'élévation minimale des Réglages, si plus haute), entre parenthèses celles coupées par l'AOS ou le LOS —, les manquantes en rouge, et l'incertitude (±) qui grandit avec le temps.

C'est **une estimation** : ARISS fait des pauses, relance la boucle ou change l'ordre sans prévenir. Une nouvelle image numérotée (lue ou à la main) remet l'horaire à jour.

## La visionneuse

Un clic sur une vignette (ou une pastille de diapo, ou l'image en direct hors réception) ouvre la **visionneuse** : **‹ ›** ou les flèches **← →** passent d'une image à l'autre (en boucle), **Échap**, **Fermer** ou un clic à côté la ferment.

<p align="center"><img src="images/pc-sstv-visionneuse.webp" width="80%" alt="La visionneuse SSTV : la diapo 1/12 de la série 34, sa note 98/100, les listes Diapo et Groupe, les boutons QSL, Voir la QSL, Pack ARISS, Gardée, et Brute, Corrigée, Fusion, Brute | Corrigée, Corriger à nouveau, Refaire la fusion"></p>

De haut en bas :

- La ligne d'info : « 1/120 · ISS · Robot 36 · 2026-10-24 02:12 UTC » (partielle, redécodée, relecture I/Q le cas échéant) ; **⤓ Enregistrer** télécharge la version montrée.
- **Le son de l'image** (lecteur), quand il est gardé ; **⟳ Redécoder en nouvelle image** le repasse dans le décodeur en direct et ajoute **une image de plus** à la galerie (une copie de plus de la même diapo, marquée « redécodée ») — pour une version corrigée à côté de la reçue, c'est **⟳ Version corrigée depuis l'enregistrement** (plus bas) ; **🎞 GIF** (l'image qui arrive, en boucle, sans son) puis **⤓ GIF** ; **🛰 Satellite…** corrige le satellite écrit sur l'image (une image de QO-100 reçue par la clé portait le nom du satellite suivi) ; **🗑 Supprimer** (après confirmation, qui les nomme : l'image, son son, son GIF, sa version corrigée et sa marque « à garder », retirée aussi).
- **Note** et **Diapo** : le numéro de la diapo à la main (*lue 7/12*, *≈7/12* ou *—* pour revenir à l'automatique ; vaut pour tout le groupe) — la liste compte les diapos de la série de l'image (1/12… pour une série de 12, 1/36… pour une de 36) ; **Groupe** : *celui-ci*, *à part*, *avec Diapo n…* (un autre groupe du même satellite), ou *tri automatique*. Ces choix sont gardés dans le fichier compagnon de l'image (lignes `slide=` et `group=`).
- **🪪 QSL**, **Voir la QSL**, **🏅 Pack ARISS**, **☆ À garder / ★ Gardée** (voir plus bas).
- **La correction** : **Brute**, **Corrigée**, **Fusion** (celles qui existent), **Brute | Corrigée** (ou **Brute | Fusion**) côte à côte ; **✨ Corriger** (puis *Corriger à nouveau*), **⟳ Version corrigée depuis l'enregistrement**, **⧉ Fusionner les copies (N)** (puis *Refaire la fusion*).

### Image corrigée : re-décodée, nettoyée, fusionnée

L'image reçue n'est **jamais modifiée** : une version traitée est un fichier à part (`sstv/corrigees/<nom>_corrigee.png`, `<groupe>_fusion.png`, avec un fichier compagnon : méthode, note avant → après, copies utilisées), toujours marquée « Traitée », jamais rangée avec les réceptions.

- **✨ Corriger** : re-décodée depuis le son gardé de l'image quand il existe (et si le résultat est meilleur), sinon ses taches retirées. **⟳ Version corrigée depuis l'enregistrement** force le son : une version corrigée à part, pas une image de plus dans la galerie (c'est la différence avec *⟳ Redécoder en nouvelle image*). Le re-décodage prend toute l'image d'un coup : durée de ligne cherchée sur toutes les synchros (horloge qui dérive, image penchée), chaque ligne recalée sur ses voisines, l'accord lu sur les synchros propres, la couleur de Robot 36 votée sur toute l'image, l'échelle des tons recalée (un signal faible ne vire plus au vert), chaque point la médiane de sa durée (plus de moucheté) ; un saut du son de plus de ±25 ms est recalé de chaque côté. Puis les taches retirées — sur une image faible (sous 18 dB environ), la couleur lissée plus large (5×5, 7×7 sous 12 dB), moins de grain coloré ; rien n'est inventé ni accentué.
- **⧉ Fusionner les copies** : les copies d'une diapo, chacune re-décodée de son son quand il est gardé, calées sur la meilleure, puis chaque point la médiane pondérée des copies. Utile surtout quand aucune copie n'est propre.
- Après une correction, la visionneuse passe d'elle-même en **Brute | Corrigée** : **glisser** sur l'image (ou le curseur) déplace la séparation. La ligne d'état dit ce qui a été fait (« Traitée — Re-décodée depuis son enregistrement (horloge +x ppm, bruit y Hz), taches retirées · note 49 → 79 »). Une seule correction à la fois pour toute la station.
- Les images reçues avant que SatMe ne garde leur son : « Le son de cette image n'est pas gardé » — taches seulement.

Mesuré sur la série 34 (23–24 octobre 2026) : note moyenne 91,6 → 95,8 sur les 40 images dont le son est gardé ; des images mal décodées en direct 24 → 91, 49 → 79 ; les plus faibles 17 → 44 (le texte revient, la photo reste bruitée).

### Re-décoder chaque image à la fin

**Re-décoder chaque image à la fin** (cochée d'origine ; sur le PC dans SSTV › **Réglages**, carte **Décodage** ; sur le téléphone dans la carte **Options SSTV** de l'écran SSTV) : chaque image reçue en direct, une fois gardée avec son son, est re-décodée de ce son en entier puis corrigée comme par **✨ Corriger**, toute seule, **en arrière-plan** (un fil de basse priorité, une image à la fois) : le décodage en direct et l'image suivante ne l'attendent jamais.

- L'image reçue **n'est jamais modifiée** ; la version corrigée est gardée à côté (`corrigees/`) **seulement si sa note est meilleure**, jamais à la place d'une version faite à la main. La galerie, l'**Auto** des planches et du journal, et **Brute | Corrigée** la prennent ensuite.
- Sur le téléphone, elle est sautée en **économie d'énergie**.

### Comparaison avec d'autres décodeurs

Une mesure, pas un classement : **une seule station** (F4IOZ, JN18), **un seul mode** (Robot 36), la série 34 de l'ISS des 23–24 octobre 2026 — **42 émissions** reçues (une image chacune). Chaque décodeur a reçu **les mêmes WAV** ; leurs images ont été jugées avec **la même règle** : la note de SatMe (0–100, voir plus haut ; une image non trouvée compte 0) et la **distance à une référence** (l'écart à la fusion des autres copies de la même diapo, en moyenne sur les images où elle se mesure ; plus bas, plus proche).

| Décodeur | Note moyenne | Distance |
|---|---|---|
| SatMe, en direct (images gardées les 23–24/10) | 82,8 | 13,2 |
| SatMe, en direct, nouveau décodeur | 84,4 | 12,2 |
| SatMe, en direct + re-décodage à la fin (meilleure version gardée) | **90,2** | **10,1** |
| Un autre décodeur (40 images trouvées sur 42) | 79,2 | 15,0 |
| QSSTV 9.5.8 (39 sur 42) | 85,5 | 17,0 |

Sur les signaux forts (≥ 23 dB, 30 images), tous se tiennent à quelques points (92,5 à 96,4) ; l'écart vient des images faibles. La note est celle de SatMe : elle compte ce que SatMe sait mesurer (lignes manquantes ou abîmées, glissements) et peut l'avantager ; la distance, elle, ne dépend d'aucun décodeur. D'autres stations, d'autres modes et d'autres réglages des autres logiciels peuvent donner autre chose.

### QSL, image à garder, pack ARISS

- **🪪 QSL** télécharge l'image doublée d'un **bandeau dessous** ou **incrusté** en bas : indicatif · locator (ceux de l'image, sinon *Réglages › Ma station*), date et heure UTC, satellite, fréquence et mode, élévation à la réception et maximum du passage, série et diapo n/12, et « reçu avec SatMe » si coché. PNG, ou JPEG si coché (`<nom>_QSL.png`). **Voir la QSL** l'ouvre dans un onglet. Un nouveau fichier : l'original n'est jamais touché. La mise en page se règle dans **SSTV › Réglages**, *Options SSTV* (plus bas). Quand la station refuse (pas de fichier, image introuvable…), la raison s'affiche dans la page (« Pas de fichier : … ») au lieu d'un fichier vide ; de même pour les packs ARISS.
- **☆ À garder** : l'image et le son de son passage ne seront jamais supprimés par la rétention (★ Gardée ; `sstv-gardes.txt`).
- **🏅 Pack ARISS** : un zip `SatMe_ARISS_<indicatif>_<date>.zip` avec `original/` (les images octet pour octet), `qsl/`, `LISEZMOI.txt` et `resume.html` : indicatif, locator, date et heure UTC de chaque capture, satellite, fréquence, mode, série, diapo, le passage, la note, le matériel du plan [Montage](SatMe-PC-Montage-fr) qui reçoit, et les étapes du dépôt. **🏅 Pack ARISS de la série** (Options SSTV) : la meilleure copie de chaque diapo, 12 images au plus, jamais une version traitée. **Rien n'est envoyé.**

Le diplôme ARISS SSTV, tel que lu le 24 octobre 2026 (vérifier la page de la série en cours) : recevoir **au moins une image** de la session (partielle acceptée si reconnaissable), la déposer par le [formulaire de la galerie ARISS SSTV](https://ariss-usa.org/ARISS_SSTV/submit.php) — **image originale seulement, sans texte ajouté** (donc pas la QSL) ; png, jpg ou gif, 800 ko et 800×800 au plus — puis demander le diplôme ([événements SSTV ARISS](https://www.ariss.org/upcoming-sstv-events.html), [diplôme SSTV, PZK](https://ariss.pzk.org.pl/sstv/)).

## Options SSTV

**Où** : SSTV › **Réglages** › carte **Options SSTV** (tout en réception seule ; chaque changement est gardé aussitôt).

- **Prévenir quand une diapo manquante est attendue** (cochée) : *N* **min avant la diapo** (15), aussi pour une diapo reçue avec une note sous *N* (60 ; 0 : seulement les manquantes). D'après l'horaire de la série, une alerte par passage qui envoie **en entier** une diapo voulue : « Diapo 5 attendue à 04:32 UTC (≈ 06:32 heure locale), 49° — passage ISS (74° max) ». Elle arrive avec les [alertes des activités](SatMe-PC-Passages-et-Agenda#activités-à-venir--les-sources-en-ligne) (bulle, *Dernières alertes*, et à voix haute quand les annonces parlent) ; coupée si « Activités à venir » l'est. Les **Prochaines alertes** sont listées dessous. Un passage dont l'estimation est trop lâche (plus d'un tiers de période) n'est jamais annoncé.
- **Enregistrer le son de chaque passage SSTV** (décochée) : chaque passage du satellite de la série, quand il est suivi et la SSTV décodée, de l'AOS à 30 s après le LOS. Les campagnes de l'auto-pilote ont leur propre case « Enregistrer le son », cochée d'origine — d'où les WAV de l'ISS dans `enregistrements/`. Chaque image note son enregistrement (`recording=`) pour être redécodée.
- **Garder les enregistrements SSTV** : *N* **jours** et/ou *N* **Mo au plus** — **les deux à 0 d'origine : rien n'est jamais supprimé**. Seuls les enregistrements de passages SSTV sont candidats ; jamais ceux d'une image utilisée dans une planche ou marquée « à garder », jamais ceux de moins d'un jour, ni (case **Garder aussi ceux du journal des passages**, cochée) ceux que nomme le journal. Le bilan dit combien seraient supprimés ; **Appliquer maintenant** le fait après confirmation (liste des fichiers). Une fois réglée, la rétention passe aussi toute seule chaque heure. Chaque suppression est notée dans `enregistrements/retention-sons.log`.
- **Image QSL** : *bandeau dessous* ou *incrusté* ; **écrire « reçu avec SatMe »** (sur la QSL) ; **JPEG**.
- **🏅 Pack ARISS de la série**.

Les autres cartes du sous-onglet Réglages :

- **Décodage** : **Décodage continu …** (une image démarre sur ses tops de synchro même sans en-tête, le mode reconnu à la durée des lignes) ; **Nettoyer les images** (répare les lignes et traits perdus dans le bruit) ; **Re-décoder chaque image à la fin** *(version corrigée gardée si meilleure)*, cochée d'origine (voir [plus haut](#re-décoder-chaque-image-à-la-fin)).
- **Décoder un enregistrement** : choisir un WAV du PC (`enregistrements/`), **⟳ Décoder** (avec le mode imposé et le décodage continu choisis ; **Annuler** pendant) : les images trouvées reprennent l'heure de leur réception et arrivent dans la galerie, marquées « redécodée ». Les MP3 du téléphone se décodent sur le téléphone.

## Émettre une image

**Où** : SSTV › **Émission** (et **ÉMETTRE** / **ARRÊT** dans la colonne de gauche). Avec l'**ADALM-PLUTO** ou le **bladeRF 2.0** (ou par l'émetteur d'un [SatMe-Node](SatMe-PC-DATV-fr#satme-node--le-récepteur-à-côté-de-lantenne)).

1. **Émetteur** : ADALM-PLUTO ou bladeRF 2.0.
2. **Image** : *Mire SatMe + indicatif*, *Planche SSTV* (choisir la planche), ou *Fichier image* (**Parcourir…** : les dossiers du PC en lecture seule, ou un fichier envoyé depuis ce navigateur).
3. **Mode** (tous les modes SSTV), **×** 1 à 3 envois, *indicatif en CW à la fin*. L'**indicatif est écrit en haut** de l'image.
4. **Modulation** : *FM étroite* (±5 ou ±2,5 kHz, *préaccentuation*), *BLU haute (USB)*, *BLU basse (LSB)* ; **Fréquence (MHz)** ; **Gain TX (dB)**.
5. **ÉMETTRE**, puis confirmer. L'émission s'arrête seule une fois l'image partie ; **ARRÊT**, **Échap** ou le **TX** du bandeau l'arrêtent avant.

**Régler la réception** met le récepteur de l'onglet SDR sur notre propre émission (même fréquence, NFM pour la FM, USB ou LSB) pour l'écouter avec un autre SDR.

**Les règles, dans le code** :

- un **indicatif** (*Réglages › Ma station*) ; **ÉMETTRE** puis une confirmation ; jamais au démarrage ;
- toute la bande occupée dans une bande amateur (144–146, 430–440, 1240–1300, 2300–2450 MHz) ;
- les sous-bandes satellites (145,8–146, 435–438, 1260–1270 MHz) seulement en cochant **Vers un satellite** ; **jamais 145,800 MHz** (ISS) ;
- la bande étroite de QO-100 en BLU haute seulement, dans son segment numérique ou mixte — jamais l'urgence ni les balises, et jamais plus fort que la balise (boucle fermée quand SatMe entend sa propre descente) ;
- 15 min au plus ; arrêt quand la page se tait ;
- **Test sur charge** (toute fréquence, gain bridé à −40 dB, sortie sur une charge fictive) et **Essai en intérieur** (23 cm ou 13 cm hors sous-bandes satellites, −40 dB au plus, 5 min ; **1245** remplit la fréquence) comme pour la [DATV](SatMe-PC-DATV-fr#lessai-en-intérieur).

## La mire SSTV

**Où** : SSTV › **Mire**. Une image de référence envoyée en SSTV pour éprouver un décodeur sans satellite (celui de ce PC, d'un téléphone, ou toute une chaîne radio). **Rien n'est émis** : le son part sur la **Sortie** choisie. Le mode, des **Conditions** (bruit 20 à 8 dB, fading léger ou fort, coupures, profil du passage ; préréglages **ISS typique** et **Propre**), **▶ Jouer**, **■ Stop**, ou **⤓ WAV**. Jamais vers l'entrée micro d'un poste avec VOX (il passerait en émission).
