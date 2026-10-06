🇬🇧 [English version](Pass-journal)

# Journal des passages

**⋮ › Journal des passages** : chaque passage suivi, gardé sur le téléphone — et ce qui s'y est passé. Le revoir avec son son, sur le ciel ou sur la carte, et le partager en image, en vidéo ou en GIF.

<p>
<img src="images/fr-40-journal-list.webp" width="270" alt="Les passages gardés">
<img src="images/fr-41-journal-sky.webp" width="270" alt="Un passage sur le ciel, une image SSTV qui arrive">
<img src="images/fr-42-journal-map.webp" width="270" alt="Le même passage sur la carte, RS0ISS entendu">
</p>

*Les passages gardés · le ciel pendant le rejeu, une image SSTV qui arrive · la carte avec l'empreinte et la fiche de RS0ISS (ISS, 3 octobre).*

À partir de la 20.79, la page est rangée par thème, derrière des icônes : **Passages**, **Bilan**, **Retrouver** (anciens passages, fichier de passage, notification). Une fiche aussi : le ciel ou la carte et le rejeu restent en haut, puis **Moments** (contacts, images, trames APRS, signets), **Rejeu** (lecture accélérée, ce qui s'affiche), **Bilan**, **Partager** (exports, fichier du passage, suppression).

## Ce qui est gardé

Un passage est gardé quand un satellite est suivi (sa page ouverte) au moins une minute au-dessus de l'horizon :

- la trajectoire réellement suivie, un point toutes les 5 s ;
- les fréquences du poste lues en CAT, et où les antennes pointaient vraiment ;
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
- **Fiches** du contact du carnet et de la station APRS : indicatif, nom, ville et pays, locator et distance, mode et reports ou commentaire APRS. D'après le carnet, la position APRS, puis QRZ.com si ses identifiants sont réglés. RS0ISS a la sienne : le digipeater de l'ISS.
- Les **contacts du carnet** peuvent être avancés de quelques secondes (jusqu'à deux minutes) : saisis après la fin du contact, ils tombent alors là où on les entend.
- Images : **reçues en direct**, **re-décodées** ou toutes ; et une par une, ✓ ou ✕ (le petit signe dans leur coin).

### Aller directement à un moment (à partir de la 20.79)

Dans l'onglet **Moments** de la fiche, toucher un **indicatif** (contacts du carnet), une **image SSTV**, une **trame APRS** ou un **signet** lance le rejeu juste avant, avec le son, et ramène la vue en haut. **Commencer avant** règle de combien (0 à 60 s, 10 s par défaut) pour un contact ou une trame ; une image démarre 1 s avant le début de sa réception.

### Lecture accélérée (à partir de la 20.79)

Option sous le rejeu, ×5, ×10, ×20 ou ×50 : le rejeu file sans le son là où rien n'est consigné, et repasse en vitesse normale, avec le son, autour de chaque élément :

- un **contact du carnet** (phonie) : de « Commencer avant » à **Continuer après un contact** (0 à 120 s, 30 s par défaut) — la conversation continue après la saisie ;
- une **image SSTV** : de 1 s avant son début à sa fin ;
- une **trame APRS** : de « Commencer avant » à 3 s après ;
- un **signet** : comme un contact.

Deux éléments à moins de 5 s l'un de l'autre ne font qu'un tronçon.

**Ralentir aussi sur l'activité entendue** (activé par défaut) : SatMe écoute le son du passage et repère où il y a une voix, une porteuse ou une image SSTV, même sans rien de noté. La lecture accélérée y repasse en vitesse normale (de 1 s avant à 2 s après), et une fine barre grise sous le curseur montre ces moments, avec les contacts, images, trames et signets dans leur couleur. Ce n'est pas le volume qui compte, mais la part de la bande de la voix face aux aigus, où vit le souffle ; le seuil s'adapte à chaque enregistrement. L'annonce vocale du début n'est jamais comptée. Le calcul se fait une fois par enregistrement, puis il est gardé à côté (`.activite`). Un enregistrement entièrement occupé, sans aucun souffle, ne montre rien : il n'y a rien à quoi le comparer.

## Exporter ce qui est affiché

<p><img src="images/fr-43-journal-export.webp" width="270" alt="Export"></p>

La vue telle qu'affichée — ciel ou carte, avec son zoom — en :

- **Image** (l'instant du rejeu, ou la fin du passage) ;
- **Vidéo** : en temps réel avec le son de l'enregistrement, ou dix fois plus vite sans, ou **accélérée comme le rejeu** (à partir de la 20.79 : muette là où elle file, le son autour des contacts, images et trames) ; très légère (480 px), légère (720 px) ou HD (1080 px) ;
- **GIF** animé : le passage en une quinzaine de secondes, en boucle.

Options : **commencer par un titre** (satellite, date et heure UTC, indicatif et locator de la station de réception, logo SatMe) et **finir sur un récapitulatif** (les images SSTV en plein écran, puis les images, les stations contactées et entendues, votre locator). Puis **Partager** ou **Enregistrer**.

## Extrait d'un contact ou d'un signet (à partir de la 20.79)

Dans **Moments**, l'icône de partage d'un contact ou d'un signet en fait un extrait, de « Commencer avant » à « Continuer après » : le **son** seul (WAV, que tout le monde peut écouter) ou une courte **vidéo** avec le ciel, le titre et le son. Puis **Partager** ou **Enregistrer** — pour envoyer à un correspondant l'enregistrement de votre QSO. L'extrait est pris dans l'enregistrement, même pour un contact noté après la fin du passage suivi ; s'il ne le couvre pas, un message le dit.

## Bilan du journal (à partir de la 20.79)

Onglet **Bilan** de la page : le total (passages, QSO et indicatifs, images SSTV, stations APRS entendues, signets), puis une ligne par satellite. **Carte des stations** dessine sur OpenStreetMap chaque station contactée (à son locator) et chaque station APRS entendue (à sa position), et votre station en noir ; à partager ou enregistrer.

## Anciens passages

**Retrouver d'anciens passages** (onglet **Retrouver**) cherche les passages de ce que SatMe a déjà gardé : les contacts du carnet, les images SSTV, les trames APRS relayées par l'ISS (7 derniers jours), les enregistrements. Un passage avec un contact, une image ou un enregistrement est proposé ; son son vient avec lui quand un enregistrement le couvre. La trajectoire est celle prévue (éléments d'aujourd'hui, depuis le locator de l'époque), marquée *reconstitué*.

Les enregistrements d'avant la 20.76 ne gardaient pas la durée de leur annonce vocale : elle est estimée (la durée du fichier moins le temps entre son nom et sa dernière écriture), si bien que le son et les images re-décodées reviennent à l'heure de leur réception.

## Un passage en un fichier (à partir de la 20.79)

Onglet **Partager** d'une fiche, **Fabriquer le fichier du passage** : le passage, son enregistrement et ses images SSTV dans un seul fichier `.zip`, à **partager** ou **enregistrer** — pour le garder ailleurs ou le donner à une autre station SatMe. Les images écartées n'y vont pas ; les signets du passage y vont ; les contacts du carnet et les trames APRS restent dans leur carnet.

<p><img src="images/fr-47-journal-file.webp" width="270" alt="Ce passage en un fichier"></p>

Sur l'autre téléphone, **Ouvrir un fichier de passage** (onglet **Retrouver**) remet le son et les images à leur place et ouvre le passage ; s'il y est déjà, les deux se rejoignent. Rien n'est écrasé ; un fichier qui n'est pas un passage SatMe, ou trop gros (300 Mo), est refusé.

Voir aussi : [Images SSTV](Images-SSTV) · [Passages et suivi](Passages-et-suivi) · [Enregistrement audio](Enregistrement-audio)
