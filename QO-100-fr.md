🇬🇧 [English version](QO-100)

# QO-100

Es'hail-2 (QO-100) ne se lève ni ne se couche : la parabole reste fixe, il n'y a pas de Doppler, et tout le travail consiste à se poser au bon endroit dans les 500 kHz du transpondeur étroit. La page **QO-100 géostationnaire** de SatMe (menu ⋮) aide à pointer la parabole, décrire ses convertisseurs, se caler sur la balise et rester dans le plan de bande.

<p>
<img src="images/fr-32-qo100.webp" width="270" alt="Page QO-100">
</p>

*Fréquences du ciel, pas, balise et centre, et ce que voit le matériel.*

> Écrit et éprouvé pièce par pièce ; la chaîne entière (convertisseurs, couple croisé, pointage fixe, calage sur la balise) n'a pas encore été prouvée de bout en bout sur une vraie station.

## Premier réglage (une seule fois)

Sous **Réglage initial** :

1. **Pointage de la parabole** : azimut, élévation et **Skew (LNB)** calculés depuis ta position pour un satellite à 25,9° est. Une fois trouvé, ce pointage ne bouge plus jamais.
2. **Alignement par le Soleil** : le satellite est invisible, le Soleil donne la direction sans boussole — l'heure où l'ombre d'un piquet vertical part dans la bonne direction, et les jours où le Soleil passe devant le satellite (la réception s'effondre quelques minutes : ce n'est pas une panne).

## La chaîne de ta station

Chaque site a ses convertisseurs, et chaque oscillateur son erreur propre. Décris-les une fois par station sous **Chaîne de station** :

| Élément | Exemple |
|---|---|
| **Convertisseur de descente** (LNB) | 10 489 MHz arrive en 739 ou 489 MHz selon son oscillateur ; un LNB à 10 057,5 MHz ramène QO-100 en 432 MHz |
| **Convertisseur de montée** (transverter) | un 2400 piloté en 432 a un oscillateur de 1968 MHz |
| **Poste de la station** | le même réglage que dans Radio (CAT) |

En face de chaque choix, SatMe affiche la fréquence que le poste montrerait pour l'endroit où tu es. **Prise directe (aucun convertisseur)** le retire. Les convertisseurs apparaissent aussi, en lecture seule, dans **Paramètres › Convertisseurs**. Sur SatMe-PC, ils vivent dans une table par bande (clé SDR, réception et émission du poste), avec la calibration de la clé : voir [le cockpit QO-100 de SatMe-PC](SatMe-PC-QO-100-fr#convertisseurs-calibration-et-alignement).

### Mesurer un oscillateur
Écoute un même signal sur une référence (un WebSDR sur GPSDO) et sur ton poste, et recopie les deux fréquences : l'écart est l'oscillateur, il n'y a rien à calculer. Le résultat est rangé dans la chaîne. Chaque **Appareil de réception** (poste, clé) peut aussi porter son propre écart.

## En trafic

- **Descente (ciel)** et **Montée** donnent les fréquences du ciel ; les boutons avancent de ±10 kHz, ±1 kHz, ±100 Hz, ou sautent à la **Balise médiane** ou au **Centre**.
- La **Réglette du transpondeur** dessine le plan de bande des 500 kHz (balises CW, télégraphie, numérique, phonie, diffusion, urgence, modes mixtes, balise multimédia) : pose le doigt et glisse pour te déplacer. Chaque segment dit ce qui est permis, et l'émission est refusée sur les balises et hors du transpondeur.
- **Ce que voit le matériel** : le poste et la clé travaillent en fréquence intermédiaire ; **Appliquer au poste** et **Appliquer à la clé** la leur envoient.
- **Mémoires** : range les endroits que tu utilises (balises, CW, numérique, phonie…).
- **Balayer tout QO-100** sort du transpondeur pour écouter ailleurs ; en émission, la garde des bords ne s'applique plus.

## Calage sur la balise

L'oscillateur d'un downconverter dérive, surtout à froid. Avec la clé SDR, SatMe cherche la balise médiane et affiche son écart ; **Caler sur la balise** écrit l'écart dans le calage et toutes les fréquences se remettent d'aplomb d'un coup. Sans clé, accorde la balise, lis la fréquence réellement entendue et tape-la sous **Calage sur la balise**.

## Un LNB qui dérive

Un LNB sans référence extérieure bouge avec la température, parfois de quelques hertz par seconde, parfois par sauts de ±25 Hz en une seconde ; les tons de FT8 sont à 6,25 Hz les uns des autres. Le calage sur la balise suit maintenant une dérive réelle de plus près, et le décodeur FT8 cherche et ôte la dérive commune d'un créneau. SatMe-PC ajoute un **verrouillage sur la balise** qui ôte les sautillements de tout le transpondeur (voir [SatMe-PC › Un LNB qui dérive](SatMe-PC-QO-100-fr#un-lnb-qui-dérive)).

Cela atténue, sans régler : **la vraie réponse est un LNB tenu par une référence** — par exemple un LNB Twin dont la PLL prend le 25 MHz d'un GPSDO (voir [LNB et référence GPSDO](SatMe-PC-QO-100-fr#un-lnb-qui-dérive)). Le calage reste alors utile pour l'écart fixe.

## La DATV par un SatMe-Node

*En cours, après la 20.83.* Écran **QO-100** → **DATV bande large (MiniTiouner sur un SatMe-Node)** : le téléphone pilote le MiniTiouner d'un [SatMe-Node](Installer-SatMe-Node) posé près de la parabole (son adresse et son code, **Associer**) et montre l'image par son propre décodeur, avec l'accrochage, la MER et la constellation.

- **Stations sur la bande large** (décoché d'origine) : le spectre public de la station sol de QO-100 (BATC), reçu par Internet tant que l'écran est ouvert — rien n'y est envoyé ; les stations en l'air, nommées une fois reçues, à **recevoir d'un toucher**.
- Le téléphone reprend du node l'oscillateur calé, l'entrée et l'**alimentation LNB** en cours : changer de station ne coupe plus le LNB que le node alimente (de même depuis SatMe-PC, qui retrouve seul un node en réception).
- L'image en **plein écran**, en paysage, d'un toucher.

Le même node vu de SatMe-PC (santé, rôles des cartes, redémarrer ou éteindre le Pi) : [SatMe-PC › SatMe-Node](SatMe-PC-DATV-fr#satme-node--le-récepteur-à-côté-de-lantenne).

## Astuces

- Un oscillateur de montée non mesuré est signalé : vérifie ce que le poste affiche avant d'émettre.
- Le transpondeur large (DATV) figure pour information seulement.

Voir aussi : [Pilotage CAT](Pilotage-CAT) · [Extensions](Extensions-fr)
