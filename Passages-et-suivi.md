🇬🇧 [English version](Passes-and-tracking)

# Passages et suivi

Tout un passage sur une seule page : où pointer, quand, sur quelles fréquences, et les prochains passages du même satellite. Les passages sont calculés sur le téléphone (SGP4) à partir des [éléments orbitaux](Elements-orbitaux).

<p>
<img src="images/fr-02-pass.webp" width="270" alt="Page du passage"> <img src="images/fr-03-pass-freq.webp" width="270" alt="Fréquences et carte"> <img src="images/fr-05-pass-doppler.webp" width="270" alt="Prochains passages">
</p>

*Passage en direct · fréquences, décalages et carte du monde · les prochains passages du satellite*

## Ouvrir un passage

Touche un passage sur l'écran d'accueil. La barre du haut contient :

| Icône | Action |
|---|---|
| 📷 | photo QRV : une image avec le satellite, ton locator et ton indicatif |
| ★ | suivre / ne plus suivre le satellite |
| 🔒 | verrouiller l'écran contre les touches involontaires sur le terrain |
| ● (rouge) | enregistrer le passage — voir [Enregistrement audio](Enregistrement-audio) |
| ⚙ | réglages de cette page |

Dessous : le badge d'état du satellite et son numéro NORAD, puis la date et les heures du passage. L'icône calendrier ajoute le passage à l'agenda du téléphone (AOS/LOS, azimuts, élévation max — sans autorisation). Pendant le passage, le **drapeau ⚑** violet note le moment pour le [journal](Journal-des-passages#signets-à-partir-de-la-2079) : un indicatif entendu, un signal étrange, sans rien écrire au carnet (à partir de la 20.79).

## La carte polaire et la visée

La carte polaire montre la trajectoire dans ton ciel, de l'AOS (●) au LOS (○), et la position actuelle du satellite.

- **TEMPS** : compte à rebours avant l'AOS, puis avant le LOS pendant le passage. **ÉL MAX** : l'élévation la plus haute.
- **AZ / ÉL** : azimut et élévation du satellite en direct.
- L'aiguille montre où pointe ton téléphone. La flèche dit à quelle distance tu es : **magenta** = loin, **ambre** = proche, **verte** = dans l'axe, avec l'écart restant en azimut et en élévation (`←151° ↓48°`). Une courte vibration confirme l'alignement.
- **Paramètres › Visée** : *Tranche* (téléphone à plat, visée par le bord) ou *Dos* (style viseur), boutons de mode à l'écran, visée plein écran.

Avec un rotor, la carte suit les antennes à la place — voir [Rotor](#rotor) plus bas.

## Rotor

**Réglages › Rotor** : un contrôleur Yaesu GS-232 (G-5500 et compatibles) par câble USB, ou rotctld de Hamlib par le réseau. *Simulé* ne bouge rien sur le toit : regarde d'abord le suivi. Reste à portée de l'arrêt d'urgence du contrôleur.

<p>
<img src="images/fr-62-rotor-dial.webp" width="270" alt="Cadran du rotor">
<img src="images/fr-63-rotor-path.webp" width="270" alt="Trajet du rotor sur la boussole">
</p>

*À gauche : le cadran du passage de l'ISS du 8 octobre (butée sud, 450°). À droite : le même passage sur la page du satellite, le trajet des antennes en blanc.*

**Mécanique** (la carte de ce nom) : où est la **butée** (nord ou sud), la **course en azimut** (360°, 450°…), l'**élévation maximale** (90°, ou 180° pour un rotor qui bascule par-dessus), si le contrôleur compte **depuis sa butée**, et la **zone morte** — l'écart toléré avant de considérer le satellite perdu ; le faisceau est large.

**Le cadran** (à partir de la 20.81) :
- **rouge** : la butée ; **orange** : la zone morte de part et d'autre ;
- **cyan** : le passage, son point au départ ; **blanc** : les antennes, **pointillés** : la cible ; **points blancs** : le chemin prévu ;
- **arc bleu** : le recouvrement d'un rotor 450° (les azimuts qu'il atteint deux fois) ; **arc rose** : le câble enroulé depuis la butée ;
- à côté, la jauge d'**élévation** (0–90° ou 0–180°), et une ligne qui dit si le passage franchit la butée, comment, et le plus grand écart prévu.

**Un passage par la butée** (à partir de la 20.81). Avant le passage, SatMe calcule tout le trajet des antennes, à la vitesse réelle du rotor (mesurée quand il tourne), pour manquer le satellite le moins possible **sur le ciel** :
- près du zénith, un grand écart d'azimut est un petit écart : les antennes passent **de l'autre côté du zénith**, levées, plutôt que de repartir à la butée ;
- avec **180° d'élévation**, elles **basculent par-dessus** : le pylône vise à l'opposé et la butée tombe là où le pylône ne va pas. Avec 360° en azimut et 180° en élévation, aucun passage ne demande de tour ;
- un tour complet (environ une minute à balayer le ciel) seulement s'il vaut vraiment la peine — un passage bas qui reste longtemps derrière la butée — et **jamais pendant une image SSTV** : les images attendues se déduisent du rythme des dernières (l'ISS les envoie à intervalle régulier) ;
- **jamais en émission** : le tour attend, et un message le dit.

**Moins de claquements de relais** (à partir de la version qui suit la 20.81). Chaque consigne démarre un moteur et l'arrête. En deçà de l'**Écart avant de bouger** (4° par défaut ; 4 à 6° suffisent pour le lobe d'une antenne de satellite) rien ne part ; au-delà, seul l'axe qui doit bouger reçoit une nouvelle valeur, le pylône part un peu **en avance** du satellite sur sa trajectoire pour être rattrapé puis dépassé avant le mouvement suivant, et au plus une consigne part toutes les 6 s, sauf si l'écart dépasse le double (un tour, un nouveau passage).

**Le trajet sur la boussole** : rotor connecté, l'**icône trajet** à côté du calendrier, sur la page du satellite, dessine en blanc le trajet des antennes sur le passage (désactivée par défaut ; grise : masqué).

## Transpondeur et fréquences

La carte du transpondeur nomme l'émetteur choisi (d'après SatNOGS), indique **NORMAL** ou **INVERSE**, et combien d'émetteurs compte le satellite. Touche-la pour en choisir un autre (balise, relais FM, transpondeur linéaire, APRS, SSTV…).

| Élément | Signification |
|---|---|
| Barre de bande passante | ta place dans un transpondeur linéaire |
| **RX ↓ / TX ↑** | descente et montée, **corrigées du Doppler en direct** |
| Doppler RX / calibration | le décalage actuel, et ta propre correction pour ce satellite |
| **Offset RX / Shift TX** | ajuste les fréquences de ±10 Hz à ±1 kHz ; mémorisé par satellite |
| **Doppler du passage** | la courbe du Doppler sur tout le passage |

Avec un poste branché, SatMe le règle pour toi — voir [Pilotage CAT](Pilotage-CAT).

## Carte du monde et prochains passages

Plus bas, une carte du monde montre la **trace au sol** sur une orbite, le **footprint** (la zone où l'on entend le satellite) et ton QTH. Dessous, les **prochains passages de ce satellite**, avec EN COURS sur le passage actuel et 👁 sur les passages visibles.

## Timeline

Le bouton **Timeline** (barre du haut de l'accueil) montre l'élévation de chaque satellite suivi sur les **3 h, 6 h, 12 h ou 24 h** à venir, une ligne par satellite, avec l'élévation maximale. Les satellites qui restent trop bas sont listés en bas.

<p><img src="images/fr-31-timeline.webp" width="270" alt="Timeline"></p>

*Timeline sur 6 heures*

## Notifications

**Paramètres › Notifications › Notifier les passages** : une alerte 5, 10 ou 15 minutes avant l'AOS.

- Tous les satellites suivis, ou **Passages ciblés** : touche la 🔔 des passages qui t'intéressent, seuls ceux-là sonnent.
- Toucher la notification ouvre le satellite.

## Préparer le passage

Avant un passage, la station est-elle prête ? Touchez l'icône **fusée + clé** à côté de la 🔔 de n'importe quel passage (ou à côté du nom du prochain passage).

<p>
<img src="images/fr-36-passes-prepare.webp" width="270" alt="L'icône sur chaque passage">
<img src="images/fr-37-prepare.webp" width="270" alt="Préparer le passage">
</p>

*L'icône sur chaque passage · la vérification de la station.*

- **Prochains passages** : les puces du haut passent à un autre passage ; les passages simultanés sont marqués ⇄.
- **Profil de station** : Fixe, Portable, et ceux que vous ajoutez (**+ Profil**, ou **Depuis la station actuelle**). Chaque profil dit ce qu'il attend (CAT, pointage, enregistrement, carnet en ligne) et son matériel : poste ou paire de postes, boussole, source du son. Choisir un profil l'applique.
- **Neuf voyants** : satellite, position, CAT, Doppler, pointage, audio, enregistrement, carnet, carnet en ligne — OK, à vérifier, erreur, ou non requis pour ce profil. Toucher une ligne mène là où on la corrige.
- **Tester la station** : interroge le matériel lui-même — la fréquence du poste (les deux côtés d'une paire), la position des antennes, 2 s de l'entrée audio (silence, bon niveau ou saturation), l'âge du dernier point GPS, le carnet en ligne. En lecture seule : rien n'émet, rien ne bouge.
- **Avec le CAT connecté**, le poste se met sur le satellite préparé : à l'ouverture, quand vous choisissez un autre passage, et avant le test, pour que le test relise sa fréquence.
- **Aller au passage** ouvre la page du satellite sur ce passage.

## Préparer et imprimer

- **⋮ › Filtrer par dates** : choisis une date de départ et de retour, la liste ne montre que cette période.
- **⋮ › Sélection pour export** : coche des passages, puis **Enregistrer** ou **PDF**. Une fenêtre demande combien de passages mettre : **Cochés seulement**, ou les **1, 2, 3, 5, 10 ou 20** prochains passages de chaque satellite sélectionné (cherchés jusqu'à deux semaines, au-delà des 48 h de la liste). Coche un passage de chaque satellite voulu, choisis le nombre, **Créer le PDF**. Le dernier choix est reproposé la fois suivante.
  - Le PDF : 6 passages par page A4, carte polaire, fréquences RX/TX, bande passante ou CTCSS.

<p><img src="images/fr-35-pdf.webp" width="270" alt="Passages dans le PDF"></p>

*Combien de prochains passages pour les satellites sélectionnés.*

- **Paramètres › Fiches PDF** : une fiche par satellite suivi, avec son prochain passage et les passages à venir.

## Astuces

- **Paramètres › Heure & élévation › Passages passés** garde les passages terminés dans la liste, marqués *passé*.
- L'icône 👁 vaut le coup d'œil au crépuscule : tu peux voir le satellite pendant que tu le contactes.
