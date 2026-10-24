🇬🇧 [English version](SatMe-PC-Montage)

# SatMe-PC — le Montage : la chaîne de la station

← [Guide SatMe-PC](SatMe-PC-fr) · *Octobre 2026*

Le dessin de la station telle qu'elle est câblée — antennes, têtes, convertisseurs, postes, cartes SDR, PC — allumé en direct par ce que fait SatMe ; plusieurs plans de la même station ; ce que tient chaque fonction de SatMe ; les profils de réception.

**Où** : espace **Station** (touche **6**) › **Montage**.

L'onglet **Montage** dessine la station : l'antenne à gauche, l'ordinateur à droite, la réception en haut, l'émission en bas. Il s'allume avec ce que fait SatMe : en **cyan** ce qui reçoit, en **rouge** ce qui émet, le flux animé le long des câbles, les fréquences dessus (ciel, FI, montée). C'est un dessin : rien n'y démarre une émission, n'ouvre de port ni ne touche à l'alimentation du LNB.

<p align="center"><img src="images/pc-montage.png" width="100%" alt="Montage d'une station QO-100 (démonstration, émission simulée) : parabole, LNB, convertisseurs, ADALM-PLUTO, ampli 2,4 GHz, IC-9700, MiniTiouner, GPSDO et alimentation, câbles typés avec leurs fréquences ; à droite les fonctions de SatMe, qui tient quel appareil"></p>

**La barre du haut** : **Plan** (le plan montré) avec **＋ Nouveau**, **Dupliquer**, **Renommer**, **Supprimer**, et *Afficher le plan de ce qui tourne* ; puis **Complet** | **Simplifié**, la liste **Fonction** (*Toute la station*, ou la chaîne d'une fonction), les profils (puces, et **Profils**), **Montage tout fait…**, **Proposer d'après SatMe**, **✎ Modifier** (touche **E** ; sur cet onglet, **E** ne fait que ça et ne lance pas l'enregistrement du son), **↶** / **↷**, **Disposition auto**. En bas du dessin : **−**, le zoom, **+**, **Ajuster**, **⤓ Exporter** (*Dessin SVG*, *Image PNG*, *Imprimer…*), et la **Légende** (repliable).

<p align="center"><img src="images/pc-montage-plans.webp" width="100%" alt="Montage, le plan « IC-9700 ISS SSTV » : Yagi 2 m et 70 cm, IC-9700, rotor GS-232, SatMe-PC relié en USB ; la barre des plans (Nouveau, Dupliquer, Renommer, Supprimer, Afficher le plan de ce qui tourne), Complet ou Simplifié, le profil IC9700 LEO ; à droite les fonctions de SatMe, les sources et sorties du son"></p>

### Plusieurs plans

Le sélecteur **Plan** garde plusieurs dessins de la même station (« SatMe-Node déporté », « IC-9700 satellites », « DATV par le node »…) : **＋ Nouveau**, **Dupliquer** (avec les photos), **Renommer**, **Supprimer** ; chacun a ses photos et son Annuler / Rétablir. L'ancien montage devient le premier plan, sans rien perdre (`montage.json` le garde en tête, une version précédente de SatMe-PC le relit comme avant).

*Afficher le plan de ce qui tourne* (coché par défaut) : le plan montré est celui qui dessine le mieux ce qui reçoit ou émet (la DATV par le node → le plan du node ; la SSTV par le codec de l'IC-9700 → un plan avec l'IC-9700). Un meilleur plan ne prend la place qu'après une dizaine de secondes, et le plan reste une demi-minute après la fin de l'activité : pas de va-et-vient. Un plan choisi à la main reste affiché jusqu'à la fin de l'activité ou jusqu'à ce que la case soit recochée. Si aucun plan ne dessine ce qui tourne, la **chaîne détectée** est montrée (par exemple Yagi 70 cm → IC-9700 → USB (son) → SatMe-PC → SSTV), avec **Garder comme plan**.

- **＋ Nouveau** (un plan vide, son nom demandé), **Dupliquer** (avec ses photos), **Renommer**, **Supprimer** (le plan et ses photos, après confirmation ; le dernier plan reste). 20 plans au plus. Choisir un plan dans la liste le garde affiché (« Plan montré : … »). Pendant **✎ Modifier**, on ne change pas de plan ; pendant que la chaîne détectée est montrée, on la garde d'abord comme plan.
- Le **rapport de l'événement** de la [planche SSTV](SatMe-PC-Planche#le-rapport-de-lévénement) et le **pack ARISS** prennent le matériel d'un plan.

### Ce que montre le dessin

- **Composer** : un *montage tout fait*, **Proposer d'après SatMe**, ou **✎ Modifier**. Un clic sur un appareil ouvre sa fiche : son modèle, son état, ses ports et ce qui y est relié, sa photo. *Complet* ou *Simplifié* (ce qui reçoit ou émet maintenant). Zoom (**+** **−** **0**, Ctrl + molette), déplacement à la souris, mini-carte ; **Exporter** en SVG, en PNG ou en page à imprimer ; une légende des câbles et des états, repliable.
- **Les décodeurs par le son du poste** : SSTV, APRS, FT8, CW ou phonie nourris par la carte son du poste (le codec USB de l'IC-9700, ou son son réseau) allument le poste, son antenne et le PC, même sans CAT ; la fréquence est celle du CAT, sinon celle de l'émetteur du satellite suivi (ISS SSTV 437,550 MHz), et elle choisit l'antenne de la bande. Une autre carte son allume la carte son.
- **Ce qui vit** : le CAT et le rotor, les récepteurs SDR et DATV, l'IC-9700 par le réseau (son câble réseau allumé, le retard, le lien perdu), la molette USB, les écouteurs, la météo spatiale, les canaux QO-100, l'enregistrement et le générateur, l'ADS-B et l'AIS qui tiennent une clé. Les fonctions hors satellites décochées disparaissent du dessin.
- **L'IC-9700 par le réseau** dans les vues des fonctions : le son réseau du poste est son propre son (plus de conseil de prendre le codec USB, proposé seulement quand une autre carte tourne) ; le lien poste → PC dessiné comme il passe, en pointillé bleu avec son retard et « CAT + son » ; sans câble réseau dessiné, il est montré *détecté*, plus pâle, avec **Ajouter ce câble**. « Aucune antenne » propose **Ajouter une antenne 2 m / 70 cm** (une Yagi bibande sur les prises libres du poste) ; la bande de la fréquence du poste choisit la prise d'antenne, et une prise déjà prise (le 70 cm vers le convertisseur QO-100) est dite. SatMe-PC reste dans le dessin simplifié, à sa place, jamais par-dessus une pièce.
- **Ce qui manque** : chaque fonction vérifiée de l'antenne à l'écran ; un **danger** est dit fort — par exemple l'alimentation du LNB qui atteindrait une carte SDR à travers un répartiteur (un bloqueur de continu est alors proposé).

### Dessiner et modifier

**Montage tout fait…** : *QO-100 avec Pluto*, *QO-100 avec IC-9700 + convertisseurs*, *DATV MiniTiouner + bladeRF en émission*, *Satellites FM : IC-9700 + Yagi*, *Station QO-100 complète (GPSDO, convertisseurs)*, *SatMe-Node déporté* (remplace le plan montré, après confirmation).

**✎ Modifier** ouvre la **palette** du catalogue, par groupe : antennes (paraboles, Yagi, X-quad, colinéaire, antenne intérieure, antenne GPS), têtes et convertisseurs (LNB PLL, LNB Twin dont l'Octagon à référence 25 MHz externe, convertisseurs DX Patrol MK3 / MK4 montants et descendants avec leur entrée 10 MHz), amplificateurs (DX Patrol 2,4 GHz 20 / 15 W), filtres, bias-T, injecteur DC + référence, bloqueur de continu, répartiteur, références (GPSDO DX Patrol 10 MHz, GPSDO Leo Bodnar programmable), alimentation 13,8 V, séquenceur, postes, cartes SDR, MiniTiouner, SatMe-Node, carte son, molette USB, rotor, PC, téléphone.

- **Glisser** une pièce sur le dessin ; **tirer un câble** d'un port à l'autre (son type vient des ports : coaxial, réseau, USB, Wi-Fi, audio, CAT, rotor, IQ, référence, alimentation, GPS, Internet) ; la fiche du câble (type, étiquette, supprimer). Chaque pièce a ses options (sortie FI, référence, fréquences).
- Placement libre ou **Disposition auto** (plusieurs dispositions essayées, celle qui croise le moins gardée) ; **Annuler / Rétablir** (Ctrl+Z / Ctrl+Y), gardés par SatMe-PC ; tout se fait aussi au clavier.
- **Proposer d'après SatMe** : une chaîne tirée de l'état de SatMe (poste, rotor, cartes SDR, récepteur et émetteur DATV, convertisseurs, oscillateurs de la chaîne QO-100) et des listes du système (USB, cartes son) lues sans rien ouvrir ; chaque pièce *détectée* ou *supposée*, reprise pièce par pièce : **Ajouter les pièces cochées**, ou **Tout remplacer** — la confirmation prévient que les pièces et câbles du montage actuel sont effacés, et avec eux les photos ajoutées à ces pièces.
- Les **boîtes** des services : Wavelog, QRZ.com, PSK Reporter, salon de la bande large, clients rigctld, lien satellite, téléphone appairé, SatMe-Node, « Écouter ici », avec leur état.
- **La fiche d'un appareil**, en modification : son nom, ses options, *Remplacer par*, *Relier…* un port libre, **📷 Ajouter une photo** (JPEG, PNG, WebP ou GIF, 8 Mo au plus), **Retirer la photo**, **Retirer du montage**. Un clic sur un câble : son **Type**, son **Étiquette** (« 5 m de LMR-400 »), **Appliquer**, **Retirer le câble**. Au clavier : flèches (Maj : grands pas), Suppr, Échap (abandonne un câble en cours).
- **Photos** : la photo d'un appareil est **détourée** (**Détourer la photo** ; fond retiré, **Tolérance** de 4 à 120, **Refaire le détourage**, l'original gardé à côté) ; *Photo à la place du dessin* l'affiche dans le schéma, la lueur RX / TX suivant sa forme — et dans le dessin de la chaîne du [rapport d'un événement SSTV](SatMe-PC-Planche#la-chaîne-de-réception-dessinée).

<p align="center"><img src="images/pc-montage-edition.png" width="100%" alt="Montage en modification : la palette du catalogue à gauche (paraboles, Yagi, antenne GPS, rotor, LNB, convertisseurs DX Patrol), le dessin au centre, la liste des appareils et des câbles à droite"></p>

### Les fonctions et les profils

- **Les fonctions** de SatMe (récepteur SDR, DATV, SSTV, FT8, CW, APRS, phonie → texte, METEOR, sondes, émissions) à droite de l'ordinateur, avec le matériel du son : **qui tient quel appareil** (« ADALM-PLUTO → DATV réception »), qui reçoit, qui émet, qui fait ou prend du son. Un **conflit** (une fonction qui voudrait un appareil ou une entrée son déjà pris) s'affiche en rouge avec sa raison et le geste qui le libère.
- **Fonction** : la chaîne d'une seule fonction, de l'antenne à son écran, chaque maillon en marche, prêt, manquant ou occupé, et ce qu'il manque. Les boutons ne font que de la réception (démarrer ou arrêter un récepteur, choisir une source son).
- **Profils** (bouton **Profils**) : un nom (« SSTV par IC-9700 ») puis **Garder l'état actuel** : les réglages de réception du moment gardés sous ce nom — récepteur SDR (carte, mode, fréquence, suivi, son), entrée son des décodeurs, SSTV, FT8 / FT4, CW, APRS, phonie → texte, récepteur DATV ; jamais rien de l'émission ni l'alimentation du LNB. **Aperçu** liste ce qui changera ; **Appliquer** le fait dans un ordre sûr (arrêts, réglages, récepteurs, carte son, décodeurs). **Refusé pendant une émission.** La réception DATV ne se démarre pas d'ici : l'étape est rappelée.
- **Schéma** (bouton des onglets QO-100 et DATV) : le dessin simplifié de la chaîne en œuvre par-dessus l'onglet.
