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
| 📷 | photo QRV : une image avec le satellite, ton carré et ton indicatif |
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

Avec un rotor, la carte suit les antennes à la place — voir les réglages Rotor.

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
