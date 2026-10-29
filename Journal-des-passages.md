🇬🇧 [English version](Pass-journal)

# Journal des passages

**⋮ › Journal des passages** : chaque passage suivi, gardé sur le téléphone — et ce qui s'y est passé. Le revoir avec son son, sur le ciel ou sur la carte, et le partager en image, en vidéo ou en GIF.

<p>
<img src="images/fr-40-journal-list.webp" width="270" alt="Les passages gardés">
<img src="images/fr-41-journal-sky.webp" width="270" alt="Un passage sur le ciel, une image SSTV qui arrive">
<img src="images/fr-42-journal-map.webp" width="270" alt="Le même passage sur la carte, RS0ISS entendu">
</p>

*Les passages gardés · le ciel pendant le rejeu, une image SSTV qui arrive · la carte avec l'empreinte et la fiche de RS0ISS (ISS, 3 octobre).*

À partir de la 20.79, la page est rangée par thème, derrière des icônes : **Passages**, **Bilan**, **Retrouver** (anciens passages, carnet en ligne, fichier de passage, notification). Une fiche aussi : le ciel ou la carte et le rejeu restent en haut, puis **Moments** (contacts, images, trames APRS, signets), **Rejeu** (lecture accélérée, ce qui s'affiche), **Bilan**, **Partager** (créer une image, une vidéo, un GIF ou un son, de tout le passage ou d'un moment ; suppression), et l'icône de sauvegarde en haut pour le fichier du passage.

## Ce qui est gardé

Un passage est gardé quand un satellite est suivi (sa page ouverte) au moins une minute au-dessus de l'horizon :

- la trajectoire réellement suivie, un point toutes les 5 s ;
- les fréquences du poste lues en CAT — un point de plus à chaque réaccord dans la bande passante (à partir de la 20.79) — et où les antennes pointaient vraiment ;
- le **S-mètre** de l'IC-9700, une lecture par seconde pendant le passage, jamais pendant l'émission (à partir de la 20.79) ;
- les enregistrements faits pendant le passage, le profil de station et le dernier test de la station.

Retrouvés à leur heure et dessinés sur le passage : les **contacts** du carnet, les **images SSTV**, les **trames APRS** (celles relayées par l'ISS en jaune). Gardé sur le téléphone seulement, les 500 passages les plus récents.

### Gardé tout seul (à partir de la 20.79)

Un passage est aussi gardé quand l'enregistreur tourne sans que la page du satellite soit ouverte, écran éteint compris. La liste et la fiche disent qui l'a lancé :

- **SSTV automatique** : l'enregistreur armé pour l'ISS ; le transpondeur est celui que la SSTV automatique a réglé ;
- **chaque passage en CAT** : l'option d'[Enregistrement audio](Enregistrement-audio#enregistrer-chaque-passage-en-cat) ; le transpondeur est celui choisi à l'armement ;
- **enregistrement en fond** : un enregistrement lancé à la main, puis la page quittée.

Ouvrir ou quitter la page en plein passage n'en fait qu'une fiche. À la fin, une notification discrète (sans son) le dit : heure, élévation max, son, images SSTV, contacts, APRS. La toucher ouvre ce passage dans le journal. Elle se coupe dans l'onglet **Retrouver** du journal (« Me prévenir quand un passage est gardé tout seul »).

<p><img src="images/fr-46-journal-auto.webp" width="270" alt="Un passage gardé tout seul"></p>

### Signets (à partir de la 20.79)

Pendant un passage, le **drapeau ⚑** violet — sur la ligne du passage, à côté de l'agenda, et en haut de la [saisie d'un contact](Carnet-de-trafic) — marque le moment : un indicatif entendu mais pas noté, un signal étrange. Rien n'est écrit au carnet ; un mot confirme l'heure. Le signet est un point violet sur le ciel et la carte, listé dans **Moments** (on y saute, on le retire d'un ✕), la lecture accélérée ralentit autour comme pour un contact, et il voyage dans le fichier du passage.

Après le passage, le **crayon** d'un signet permet d'y écrire ce qui a été entendu (« EA4… appelait CQ ») : la note s'affiche à côté du ⚑ sur le ciel et la carte. Si c'était un contact, **Au carnet** l'y inscrit, avec son indicatif et son locator, à l'heure du signet (azimut et élévation recalculés), et le signet s'efface.

## Ciel ou carte

- **Ciel** : le passage suivi (trait plein) face à la prévision (pointillés), cadré sur la trajectoire — un passage bas est agrandi. Pincer pour zoomer, glisser pour se déplacer, double toucher pour revenir ; **Tout le ciel**.
- **Carte** (OpenStreetMap) : la trace au sol et l'**empreinte** du satellite (d'où il est au-dessus de l'horizon), les stations à leur locator ou leur position APRS en gris, reliées au satellite à ce moment-là ; votre station.

Sur les deux, un contact ou une trame APRS est un point avec son indicatif ; une **image SSTV** est le tronçon de trajectoire de sa réception, en orange.

## Rejeu

**Rejouer avec le son** quand l'enregistrement est encore sur le téléphone (sinon dix fois plus vite). Le curseur parcourt le passage ; position, fréquences et antennes suivent.

- Une **image SSTV** apparaît dès sa première ligne et se dessine comme à la réception, puis reste 3, 5 ou 10 s une fois complète. Sa taille se règle au curseur.
- **Fiches** du contact du carnet et de la station APRS : indicatif, nom, ville et pays, locator et distance, mode et reports ou commentaire APRS. Le nom et la ville viennent de n'importe quel contact avec cette station (un contact importé de Wavelog les a), puis de la mémoire des correspondants ; D'après le carnet, la position APRS, puis QRZ.com si ses identifiants sont réglés. RS0ISS a la sienne : le digipeater de l'ISS.
- Les **contacts du carnet** peuvent être avancés de quelques secondes (jusqu'à deux minutes) : saisis après la fin du contact, ils tombent alors là où on les entend.
- Images : **reçues en direct**, **re-décodées** ou toutes ; et une par une, ✓ ou ✕ (le petit signe dans leur coin).

### Fréquence RX, S-mètre, mon locator (à partir de la 20.79)

Pendant le rejeu, un **bandeau en bas du ciel ou de la carte** montre la **fréquence RX** — au repos, là où le poste était dans la bande passante, comme dans le carnet — et le **S-mètre** comme sur l'IC-9700 (S1 à 9 en blanc, +20 à +60 en rouge, la crête en jaune). Sans fréquence lue en CAT (passage reconstitué, importé, ou suivi sans CAT), la fréquence RX est celle de chaque contact du carnet, à partir de son heure. Le S-mètre n'existe que pour les passages suivis avec l'IC-9700 en CAT.

<p>
<img src="images/fr-53-journal-smeter-sky.webp" width="270" alt="RS-44 rejoué : le S-mètre et la fréquence RX sous le ciel">
<img src="images/fr-54-journal-smeter-map.webp" width="270" alt="RS-44 rejoué sur la carte">
</p>

*RS-44, 6 octobre : S5 à 21 h 35, RX 435,6375 MHz au repos.*

Sur la carte, votre station est un point noir, et (option) **« F4IOZ · JN18FT »** est écrit à sa gauche. Une station sur une ligne ou un coin de locators (**« JN06,JN16 »**, comme Wavelog le donne) a son point au milieu de ses locators. Les trois se règlent dans l'onglet **Rejeu**, **Afficher aussi** : S-mètre, fréquence RX, mon locator sur la carte — pour le rejeu comme pour la vidéo, où le S-mètre apparaît aux moments de réception.

### Un contact depuis le journal (à partir de la 20.79)

**+ Contact ici**, à côté de l'heure du rejeu (ou **Au carnet** depuis un signet) : un contact pour le carnet à cet instant, déjà rempli de ce que le passage savait — satellite, mode, fréquences ↓ et ↑ au repos (lues en CAT, Doppler de cette seconde retiré, sinon celles du transpondeur), azimut et élévation, locator du passage. Les indicatifs déjà contactés sont proposés à la frappe ; **Rechercher** remplit nom, QTH et locator d'après le carnet puis QRZ.com. Reste le locator, les reports, le nom, le QTH, une note.

### Aller directement à un moment (à partir de la 20.79)

<p>
<img src="images/fr-52-journal-iss-moments.webp" width="270" alt="Le passage de l'ISS : une image Robot 36 qui arrive, les quatre images dans Moments">
<img src="images/fr-51-journal-iss-map.webp" width="270" alt="Le même passage de l'ISS sur la carte">
</p>

*ISS, 4 octobre : quatre images Robot 36 ; en toucher une rejoue le passage là où elle commençait à arriver.*

Dans l'onglet **Moments** de la fiche, toucher un **indicatif** (contacts du carnet), une **image SSTV**, une **trame APRS** ou un **signet** lance le rejeu juste avant, avec le son, et ramène la vue en haut. **Commencer avant** règle de combien (0 à 60 s, 10 s par défaut) pour un contact ou une trame ; une image démarre 1 s avant le début de sa réception.

### Lecture accélérée (à partir de la 20.79)

Option sous le rejeu, ×5, ×10, ×20 ou ×50 : le rejeu file sans le son là où rien n'est consigné, et repasse en vitesse normale, avec le son, autour de chaque élément :

- un **contact du carnet** (phonie) : de « Commencer avant » à **Continuer après un contact** (0 à 120 s, 30 s par défaut) — la conversation continue après la saisie ;
- une **image SSTV** : de 1 s avant son début à sa fin ;
- une **trame APRS** : de « Commencer avant » à 3 s après ;
- un **signet** : comme un contact.

Deux éléments à moins de 5 s l'un de l'autre ne font qu'un tronçon.

**Ralentir aussi sur l'activité entendue** (activé par défaut) : SatMe écoute le son du passage et repère où il y a une voix, une porteuse ou une image SSTV, même sans rien de noté. La lecture accélérée y repasse en vitesse normale (de 1 s avant à 2 s après), et une fine barre grise sous le curseur montre ces moments, avec les contacts, images, trames et signets dans leur couleur. Ce n'est pas le volume qui compte, mais la part de la bande de la voix face aux aigus, où vit le souffle ; le seuil s'adapte à chaque enregistrement. L'annonce vocale du début n'est jamais comptée. Le calcul se fait une fois par enregistrement, puis il est gardé à côté (`.activite`). Un enregistrement entièrement occupé, sans aucun souffle, ne montre rien : il n'y a rien à quoi le comparer.

## Partager

<p><img src="images/fr-55-journal-export-iss.webp" width="360" alt="Une image faite par SatMe : l'ISS au-dessus de l'Europe, l'image SSTV qui arrive"></p>

Onglet **Partager** de la fiche, un seul parcours (à partir de la 20.79) :

1. **De quoi ?** **Tout le passage**, ou **Un moment** (un QSO entier…) : placer le rejeu au début et toucher **⇤ Début**, puis à la fin et toucher **Fin ⇥** ; une station du passage en un toucher pour le titre, modifiable. L'icône de partage d'un contact, d'une trame APRS ou d'un signet (onglet **Moments**) règle ce moment toute seule.
2. **Sous quelle forme ?** **Image** (l'instant du rejeu), **Vidéo** (en temps réel avec le son, dix fois plus vite sans, ou **accélérée comme le rejeu** ; très légère 480 px, légère 720 px ou HD 1080 px), **GIF** animé (une quinzaine de secondes, en boucle) ou **Son** (WAV, que tout le monde peut écouter). Seules les options de cette forme s'affichent : **commencer par un titre** (satellite, heures UTC, la station de réception, logo SatMe — et pour un moment, son titre en grand : « QSO EA4XYZ », « APRS RS0ISS »), **finir sur un récapitulatif** (tout le passage).
3. **Créer**, puis **Partager** ou **Enregistrer sur le téléphone**.

La vue exportée est celle affichée — ciel ou carte, avec son zoom.

**Images SSTV et éléments du rapport** (dans *Partager*, gardés avec le passage) : la **Version par défaut du passage** des images SSTV — **Brute (reçue)** d'origine, **Auto (meilleure note)**, **Corrigée**, **Fusion** — et **Marquer corrigée/fusion** (décochée d'origine) ; puis les **Éléments du rapport** de l'événement SSTV du passage : **Montage de réception** (ici la chaîne simple), **Grille des diapos**, **Ciel du passage**, **Profil d'élévation**, **Bilan SSTV**, **Planche de l'événement**, **Logo SatMe**, chacun **incrusté** (à sa place d'origine) et/ou en **carte** (une image à part dans la vidéo et le GIF : le montage après le titre, les autres à la fin) ; tous décochés d'origine. Le choix image par image et la place à la souris se font sur la page du journal servie au PC (plus bas) ; voir le détail dans [SatMe-PC › Images SSTV et éléments du rapport](SatMe-PC-Carnet-et-Journal#images-sstv-et-éléments-du-rapport).

## Bilan du journal (à partir de la 20.79)

Onglet **Bilan** de la page : le total (passages, QSO et indicatifs, images SSTV, stations APRS entendues, signets), puis une ligne par satellite. **Carte des stations** dessine sur OpenStreetMap chaque station contactée (à son locator) et chaque station APRS entendue (à sa position), et votre station en noir ; à partager ou enregistrer.

## Anciens passages

**Retrouver d'anciens passages** (onglet **Retrouver**) cherche les passages de ce que SatMe a déjà gardé : les contacts du carnet, les images SSTV, les trames APRS relayées par l'ISS (7 derniers jours), les enregistrements. Un passage avec un contact, une image ou un enregistrement est proposé ; son son vient avec lui quand un enregistrement le couvre. La trajectoire est celle prévue (éléments d'aujourd'hui, depuis le locator de l'époque), marquée *reconstitué*.

### Depuis le carnet en ligne (à partir de la 20.79)

Onglet **Retrouver**, **Depuis le carnet en ligne (Wavelog / Cloudlog)** : la liste de vos **lieux de station** (chacun son locator), à cocher ; leurs contacts satellite sont lus (en lecture seule — une clé de lecture suffit), puis gardés par **période**, **satellite** et **locator de la station** ; **Chercher les passages** les reconstitue, à cocher aussi. Les contacts absents du téléphone entrent dans son carnet avec tout (mode, fréquences, reports, locators, azimut recalculé), **marqués déjà en ligne : ils ne repartent jamais**.

Les enregistrements d'avant la 20.76 ne gardaient pas la durée de leur annonce vocale : elle est estimée (la durée du fichier moins le temps entre son nom et sa dernière écriture), si bien que le son et les images re-décodées reviennent à l'heure de leur réception.

## Plusieurs fichiers son (à partir de la 20.79)

Un passage peut avoir plusieurs enregistrements (arrêté puis relancé…). Onglet **Bilan** : **Fichiers son du passage**, dans l'ordre ; ✕ en retire un, **Ajouter un fichier son** propose ceux à moins de 3 h du passage. Le rejeu passe de l'un à l'autre tout seul (sans son entre deux) ; les extraits, la vidéo et l'activité entendue les prennent tous.

## Un passage en un fichier (à partir de la 20.79)

L'icône de **sauvegarde** en haut de la fiche, à côté du nom du satellite : le passage, son enregistrement, ses images SSTV et ses signets dans un seul fichier `.zip`, à **Partager** ou **Enregistrer sur le téléphone** — pour le garder ailleurs ou le donner à une autre station SatMe. Les images écartées n'y vont pas ; les trames APRS restent dans leur carnet. **Avec ses contacts** (case dans la même fenêtre, décochée par défaut) : les contacts du passage partent aussi, sans leur courriel ; l'autre téléphone les montre avec le passage, jamais dans son propre carnet.

<p><img src="images/fr-47-journal-file.webp" width="270" alt="Ce passage en un fichier"></p>

Sur l'autre téléphone, **Ouvrir un fichier de passage** (onglet **Retrouver**) remet le son et les images à leur place et ouvre le passage ; s'il y est déjà, les deux se rejoignent. Rien n'est écrasé ; un fichier qui n'est pas un passage SatMe, ou trop gros (300 Mo), est refusé.

## Le journal sur le PC (à partir de la 20.80)

Les mêmes passages, rejoués sur un grand écran. Activez le **poste de commande** (**Réglages › Partage et écoute › Partage**) : sa page montre un lien **Journal des passages** en haut, ou ouvrez son adresse suivie de `journal`, avec le même code à six chiffres. Le téléphone peut être branché au PC par son câble USB (**partage de connexion USB**) : ni Wi-Fi ni internet nécessaires.

<p><img src="images/fr-61-journal-pc.webp" width="800" alt="Le journal des passages dans le navigateur du PC : le passage de l'ISS sur la carte, une image SSTV qui arrive, la frise"></p>

- **Les passages** à gauche (d'un satellite, ou tous), avec ce que chacun contient : son, contacts, images SSTV, APRS, signets, S-mètre.
- **Ciel** ou **Carte** : le ciel avec la trajectoire suivie jusqu'au moment et la prévue en pointillés ; ou une carte OpenStreetMap (glisser, molette pour zoomer) avec la trace au sol, l'empreinte du satellite, votre station (« F4IOZ · JN18FT ») et les stations contactées ou entendues, reliées au satellite à leur moment. Les fonds de carte sont chargés par le téléphone et gardés sur lui : le PC ne va rien chercher dehors.
- **Le moment**, à côté : heure, azimut et élévation, fréquence RX, **S-mètre** de l'IC-9700, l'image SSTV qui se dessine en arrivant, la station tout juste contactée ou entendue avec sa fiche (nom, ville, locator — du carnet, de l'APRS ou de QRZ.com).
- **La frise** : contacts, images, trames et signets, l'activité entendue, le S-mètre en courbe. **Cliquez** pour y aller, **glissez** pour choisir un morceau (un QSO entier), la **molette** zoome, un **double-clic** montre tout le passage. **Espace** lance et arrête, les **flèches** avancent ou reculent de 5 s (Maj : 30 s) ; la vitesse passe à ×2 ou ×4.
- Onglet **Moments** : un clic rejoue juste avant ; **Choisir ce morceau** le sélectionne, avec un titre (« QSO EA4XYZ »).
- Onglet **Rejeu** : **lecture accélérée** (×5 à ×50, rapide et muette là où rien n'est consigné ni entendu, vitesse normale avec le son autour de chaque élément), commencer avant un contact, continuer après, ralentir sur l'activité entendue ; ce qui s'affiche (image SSTV, fiche de la station, S-mètre, fréquence RX, votre indicatif et locator sur la carte). Gardés sur le PC ; les réglages du téléphone ne changent pas.
- Onglet **Fabriquer**, du morceau choisi ou du passage entier (taille de la vidéo, titre d'ouverture, bilan de fin, avec le son, accélérée comme le rejeu) : un **son** (WAV), une **image du moment**, une **vidéo** avec son son, un **GIF** animé (ciel ou carte), ou le **fichier du passage** (.zip). Le téléphone les fabrique, comme depuis son onglet Partager ; ils arrivent sur le PC avec un bouton **Télécharger**. Les enregistrements eux-mêmes se téléchargent aussi.
- Dans **Fabriquer**, les **images SSTV** (version du passage, puis image par image, **Créer la fusion**) et les **éléments du rapport**, incrustés et placés à la souris ou en carte — comme dans [SatMe-PC](SatMe-PC-Carnet-et-Journal#images-sstv-et-éléments-du-rapport).

Rien du journal, du carnet ni de la galerie n'est supprimé depuis le PC ; seuls changent les choix d'images SSTV et d'éléments du passage (gardés avec lui) et une fusion créée à côté des images reçues.

Voir aussi : [Images SSTV](Images-SSTV) · [Passages et suivi](Passages-et-suivi) · [Enregistrement audio](Enregistrement-audio)
