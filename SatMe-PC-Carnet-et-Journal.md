🇬🇧 [English version](SatMe-PC-Logbook-and-Journal)

# SatMe-PC — carnet, journal des passages, téléphone

← [Guide SatMe-PC](SatMe-PC-fr) · *Octobre 2026*

L'espace **Carnet** (touche **5**) : le carnet de trafic avec la station en direct, le journal des passages rejoués avec leur son (vidéo, GIF, rapport), et les passages venus du téléphone. La planche SSTV a sa page : [Planche SSTV](SatMe-PC-Planche).

## Le carnet

**Où** : Carnet › **Carnet** (touche **N** : le curseur sur l'indicatif).

<p align="center">
<img src="images/pc-carnet.webp" width="49%" alt="Onglet Carnet : un nouveau contact, et à côté la station en direct — FO-29, ses fréquences, le polar plot, le rotor">
<img src="images/pc-carnet-contacts.webp" width="49%" alt="Onglet Carnet, les contacts : en cocher plusieurs pour les supprimer, l'état d'envoi de chacun">
</p>

### Noter un contact

Carte **Nouveau contact** :

1. **INDICATIF** : prédit d'après le carnet et QRZ (**Tab** passe d'une prédiction à l'autre). La fiche de la station s'affiche à côté.
2. **Carré**, **RS ↑** et **↓** (59 / 59 d'origine), **Note**.
3. **Enregistrer (Entrée)**. Le contact est daté de l'enregistrement, avec l'azimut et l'élévation du satellite, votre carré, le mode et les fréquences.

- **Sur quel satellite** : la ligne **Noté sur** le dit et pourquoi. Le contact est noté sur le **Satellite** choisi dans la liste (pour ce contact), sinon sur celui du poste (le satellite suivi, Doppler par CAT), sur QO-100 quand *Appliquer au poste* est coché dans le cockpit QO-100 ou que le contact est saisi dans le cockpit ; **auto** revient à la règle. Un récepteur SDR qui écoute QO-100 en fond ne change pas le carnet.
- **Après le passage** : cocher *Après le passage : un passage déjà fini, à son heure*, choisir le satellite, le mode, le passage et l'heure.
- **● Enregistrer le son** et *couper à la fin du passage*, comme dans Suivi.
- **Indicatifs composés** (`EA3/M5JFS`, `DL1ABC/P`, `F/ON4ABC/P`) : le pays est celui du préfixe d'opération, avec son **drapeau**. Quand QRZ n'a pas la forme composée, la fiche est celle de l'opérateur, identité seulement. Le carré pris d'une fiche est celui de l'indicatif tel qu'il est tapé.
- **Décodeur CW** (carte sous la saisie, coupé tant qu'on ne coche pas *Décodeur CW*) : la note trouvée seule (ou 500 à 900 Hz), la vitesse et le Doppler suivis ; un indicatif décodé se met dans la saisie d'un clic.
- **Phonie → texte** (carte sous la saisie) : voir [Phonie → texte](SatMe-PC-Modes-numeriques#phonie--texte).

### La station, les contacts, les records

Trois vues à droite : **Station en direct**, **Contacts**, **🏆 Records**.

- **Station en direct** : le satellite suivi, azimut et élévation, distance, AOS / LOS, le profil d'élévation et le ciel, l'émetteur et ses fréquences, le poste (RX, TX, mode, Doppler), où l'on est dans un transpondeur linéaire, le rotor, l'enregistrement, la clé SDR. Quand on tape un indicatif : sa **fiche** (photo QRZ, nom, lieu, distance, carte, QSL) et **tous vos contacts passés** avec leurs notes.
- **Contacts** : *Filtrer* (indicatif, carré, satellite…), **⤓ ADIF**, **⤓ Lot pour le téléphone**, et sur chaque ligne :
  - l'état d'envoi au carnet en ligne : ✓ déposé, « ⏱ 25 s » (part à la fin du décompte) et **⏸** (le mettre en pause), **▶** (reprendre ; ou refusé, avec la raison), **⬆** (déposer à la main) ;
  - **⌖** : son passage sur le ciel et le chemin du rotor tel qu'il est allé, tirés du journal (cyan : le satellite, jaune : le moment du contact) ;
  - **✎** : **Modifier le contact** — indicatif, carré, **Satellite** (la liste, QO-100, un nom libre, « terrestre »), **Date** et heure **UTC** (**maintenant**), mode, reports, nom, QTH, note, **QRZ** ; **Enregistrer**, **Annuler**, **Supprimer**. Azimut, élévation, fréquences et ordre du carnet suivent ; un doublon (même indicatif, même satellite, 10 min) est signalé. Un contact déjà déposé en ligne n'y est pas corrigé : à faire aussi là-bas ;
  - **🗑** : supprimer (ceux déjà déposés en ligne y restent).
  - Cocher plusieurs lignes : ADIF, lot, ou **Supprimer** d'un coup.
- **🏆 Records** : le contact le plus lointain de tous, de chaque satellite, mode et pays ; les continents (WAC) ; les distances franchies.

### Exporter, déposer, importer

- **Exporter en ADIF** (`carnet.adi`) ; **Déposer au carnet en ligne** (les contacts pas encore déposés).
- **Le carnet en ligne** (Wavelog / Cloudlog) se règle dans *Réglages › Services en ligne* : l'adresse, la clé d'API, **Lire les profils** (le profil de station de l'endroit d'où l'on trafique, choisi ou **créé**), et *Envoyer chaque nouveau contact au carnet en ligne* après un délai au choix (30 s à 30 min), le temps de le corriger ou de le retenir (⏸).
- **Importer** (repli sous le carnet) : **Depuis le carnet en ligne (Wavelog)…** (cocher les profils, *Importer les contacts satellite*) ou **un fichier ADIF** (export Wavelog, LoTW…) ; *ces contacts sont déjà dans le carnet en ligne* évite de les y redéposer. Les contacts satellite absents du carnet y entrent avec la position du satellite à leur heure ; leurs passages sont reconstitués dans le Journal.

## SatMe sur le téléphone

**Où** : Carnet › Importer › **Depuis le téléphone (Wi-Fi)…**

<p align="center"><img src="images/satme-qr-fr.svg" width="100%" alt="Du téléphone au PC en trois gestes : le PC affiche un QR code, le téléphone le scanne, les passages cochés arrivent avec leurs contacts, images SSTV et sons"></p>

- **Par QR code** : le PC en affiche un (choisir son **adresse** s'il en a plusieurs) ; sur le téléphone, *Réglages → Partage et écoute → Partage → Scanner le QR code du PC*. Le téléphone ouvre son poste de commande et le PC s'y connecte tout seul (même Wi-Fi). Sous Linux, ouvrir le port de la page + 1 (`8091` d'origine) : `sudo ufw allow from 192.168.1.0/24 to any port 8091 proto tcp`.
- **Ou à la main** : l'adresse (`http://…/c/…/`) et le code affichés par le téléphone, **Connecter**.
- Les passages du téléphone sont listés ; ceux cochés (**tout**) arrivent avec leurs **images SSTV**, leurs **enregistrements** (en WAV, l'annonce parlée retirée) et leurs **contacts** (*contacts déjà au carnet en ligne* coché d'origine) : **Importer la sélection**.
- Un **fichier de passage (.zip)** fait sur le téléphone (« Fichier du passage » de son journal) se donne aussi sous *SatMe sur le téléphone*.
- Les réglages du téléphone (sa sauvegarde `.json`) : *Réglages › Téléphone*.

## Journal des passages

**Où** : Carnet › **Journal** (une page à part, `http://localhost:8090/journal`). Chaque passage suivi par SatMe-PC y est gardé : sa trace, son son, ses contacts, ses images SSTV, ses trames APRS, son S-mètre.

<p align="center"><img src="images/pc-journal-carte.webp" width="100%" alt="Journal : RS-44 rejoué sur la carte, la trace prévue en pointillés, l'empreinte, F5RRO à sa place sur la trace et à son carré"></p>

**La liste** (à gauche, la plus récente d'abord ; **Tous les satellites** ou un seul) : chaque passage avec sa date, sa durée, son élévation max, et ce qu'il contient — **♪** un enregistrement, *N QSO*, *N SSTV*, *N APRS*, *S-mètre*, *reconstitué*. Un clic l'ouvre. (La liste se lit à l'ouverture de la page : la recharger pour voir un passage tout juste fini.)

**Le rejeu** :

- **Ciel** | **Carte** : le passage sur le ciel (prévu en pointillés, fait en cyan, les images SSTV en orange), ou sur la carte (trace prévue en pointillés, partie suivie en plein, empreinte, chaque contact sur la trace à son moment et à son carré ; glisser, molette, double-clic : tout le passage). La carte charge les tuiles OpenStreetMap (gardées 30 jours).
- **Le moment** (à droite) : l'heure, Az / El, la fréquence RX, le **S-mètre** lu par le CAT (IC-9700, IC-9100, IC-910H, TS-2000), l'image SSTV qui arrive, la fiche de la station contactée.
- **▶ Lecture** / **⏸ Pause**, **−10 s**, **+10 s**, **Vitesse** ×1 / ×2 / ×4, *Lecture accélérée* (rapide et muette là où rien n'est consigné ni entendu). Sans enregistrement, le rejeu va dix fois plus vite.
- **La frise** sous le rejeu : clic = aller à ce moment, **glisser** = choisir un morceau, molette = zoomer, double-clic = tout le passage ; **Espace** lecture / pause, **← →** ±5 s (**Maj** : ±30 s).
- **Rapport du passage** (lien dans l'en-tête du passage) : voir plus bas.
- **Supprimer** (en rose, dans l'en-tête du passage) : après confirmation (« Supprimer du journal le passage ISS · … ? Ses enregistrements, ses images SSTV et ses contacts du carnet restent. »), **seule l'entrée du journal** est retirée ; les enregistrements, les images SSTV et les contacts du carnet restent où ils sont.

Quatre onglets à droite :

- **Moments** : chaque contact, trame APRS, image SSTV, à son heure (un clic y va) ; **Choisir ce morceau** prend le moment entier ; puis les **Enregistrements** (⤓) et le **Journal Doppler / CAT (CSV)** du passage.
- **Rejeu** : la lecture accélérée et sa vitesse (×5 à ×50), commencer N s avant un contact, continuer N s après, ralentir sur l'activité entendue ; **Afficher** : l'image SSTV qui arrive, la fiche de la station, le S-mètre, la fréquence RX, mon indicatif et mon locator sur la carte. **Ce que tu changes ici est gardé dans ce navigateur** ; le reste suit les réglages du journal de la station (qui, eux, ne changent pas) : une option jamais touchée prend la valeur de la station, même si celle-ci change ensuite.
- **Fabriquer** (voir plus bas).
- **Ajouter** : **un contact, à son heure** (indicatif prédit et QRZ, carré, mode — *auto (selon le passage)* —, RS, commentaire, l'heure du rejeu en pause ; **Ajouter** ou Entrée : il va au carnet ; s'il est refusé, la vraie raison est dite — « Pas ajouté (il faut un indicatif). », « (satellite absent du catalogue actuel…) », « (le carnet n'a pas pris ce contact) ») ; **un son** (WAV ou MP3, son début ; 400 Mo au plus) ; **des images** (PNG ou JPEG, reçues à…, leur mode).

**+ Passage** (en haut) : un passage fait de rien — le **Satellite**, le **Passage** (ceux des 7 derniers jours, ou *autres heures…* : début et fin à la main), **Créer le passage** ; puis son enregistrement, ses images et ses contacts dans *Ajouter*. Un passage se supprime du journal par **Supprimer** dans son en-tête (voir plus haut).

### Fabriquer : son, image, vidéo, GIF, fichier de passage

<p align="center">
<img src="images/pc-journal.webp" width="49%" alt="Journal des passages : un passage de l'ISS rejoué sur la carte">
<img src="images/pc-journal-cadre.webp" width="49%" alt="Une vidéo 3:4 : le cadre du fichier sur la carte, la légende dessous">
</p>

1. **Le morceau choisi** (glissé sur la frise, ou *Choisir ce morceau* ; avec un **titre** : « QSO EA4XYZ ») ou **Le passage entier**.
2. **Taille de la vidéo** (480, 720 ou 1080 px), **Vue** *Ciel* ou *Carte*, **Format** *écran (16:9)* ou *téléphone (3:4)*. **Le cadre du fichier est dessiné sur le rejeu** : ce qui est dans le cadre est ce que montre le fichier, la légende en bas.
3. Options : *Ouvrir sur un titre*, *Finir sur un bilan (passage entier)*, *Avec le son de l'enregistrement*, *Accélérée comme le rejeu*, *Fichier du passage avec ses contacts* (cochée ou non d'après le réglage du journal de la station ; **décochée, le fichier du passage part sans les contacts**).
4. **Son (WAV)**, **Image de ce moment**, **Vidéo**, **GIF animé** ou **Fichier du passage (.zip)** ; puis **⤓ Télécharger** (fichiers `SatMe_<SAT>_<date>Z_<titre>.mp4`… dans `exports/` ; l'**Image de ce moment** porte l'heure du moment montré et, sans titre, finit en `…_moment.png`). La vidéo demande **ffmpeg**.

**L'image SSTV de la vidéo, à la souris** : quand *l'image SSTV qui arrive* est cochée, un cadre orange pointillé (« Image SSTV de la vidéo ») apparaît au survol du rejeu : le **glisser** pour la déplacer, tirer son **coin** (ou la **molette**) pour sa taille (4:3, de 15 à 90 % de la largeur). Elle est gardée par la station et reprise telle quelle par l'image, le GIF et la vidéo, en 16:9 comme en 3:4. **Auto** la remet à sa place d'origine : en haut, dans le coin opposé au satellite.

<p align="center"><img src="images/pc-journal-sstv.webp" width="100%" alt="Journal : un passage de l'ISS du 24 octobre 2026 rejoué sur le ciel, l'image SSTV qui arrive en haut à droite du rejeu et dans le moment, le S-mètre S8, les trois images SSTV dans Moments, la frise avec les images en orange"></p>

### Images SSTV et éléments du rapport

Dans **Fabriquer**, sous les boutons : ce qui est choisi pour le passage. C'est **gardé avec le passage** et repris par l'image, le GIF, la vidéo et le rejeu.

**Images SSTV du passage** :

- **Version par défaut du passage** : **Brute (reçue)** d'origine (les vidéos faites avant ne changent pas), **Auto (meilleure note)**, **Corrigée** ou **Fusion**.
- Puis **image par image** : « comme le passage · … » (la version que cela donne, avec sa note), ou une version présente de cette image, chacune avec sa note. Une version choisie qui a disparu montre Auto, et le dit : « absente : Auto montrée ».
- **Créer la fusion** : quand la diapo a plusieurs copies et pas encore de fusion (faite en arrière-plan, « Fusion en cours… »).
- **Marquer corrigée/fusion** (décochée d'origine, comme sur la planche) : écrit « corrigée » ou « fusion » sur l'image traitée ; sans, une image propre.

<p align="center"><img src="images/pc-journal-sstv-versions.webp" width="100%" alt="Journal, onglet Fabriquer : Images SSTV du passage, la version par défaut Auto (meilleure note), puis chaque image du passage avec « comme le passage · Auto » et la version montrée (Fusion, note 98 ; Corrigée, note 98 ; Corrigée, note 95)"></p>

**Éléments du rapport** : les pièces du rapport de l'événement SSTV du passage (celui de la [planche](SatMe-PC-Planche), trouvé de même ; son nom est écrit : « Événement : … ») :

- **Montage de réception** : le plan qui dessine le mieux la réception du passage, ou celui choisi dans **Plan du montage** ;
- **Grille des diapos** : celles de ce passage encadrées ;
- **Ciel du passage** : les images sur la trace ;
- **Profil d'élévation** : les créneaux des diapos ;
- **Bilan SSTV** : diapos de ce passage, meilleure note, diapos de la série, images de ce passage ;
- **Planche de l'événement** ;
- **Logo SatMe**.

Chacun se coche **incrusté** et/ou **carte** :

- **incrusté** : posé sur le rejeu et placé **à la souris**, comme l'image SSTV de la vidéo : le **glisser**, son **coin** ou la **molette** pour sa taille, **Auto** pour le remettre à sa place d'origine. L'image, le GIF et la vidéo le reprennent à cette place.
- **carte** : une image à part dans la vidéo et le GIF — le montage juste après le titre d'ouverture (4 s dans la vidéo), les autres à la fin (4 s chacun).

Tous sont **décochés d'origine**. Sans événement SSTV pour le passage, la grille des diapos, le bilan et la planche ne sont pas proposés ; le ciel et le profil viennent alors de la trace du passage. Un élément sans rien à montrer le dit (« rien à montrer pour ce passage »).

<p align="center"><img src="images/pc-journal-sstv-elements.webp" width="100%" alt="Journal, onglet Fabriquer : Éléments du rapport de l'événement ARISS SSTV Series 34, chacun avec ses cases incrusté et carte, le Plan du montage ; sur le rejeu, le montage, le profil d'élévation, le bilan SSTV, le ciel du passage et le logo incrustés"></p>

<p align="center"><img src="images/pc-journal-sstv-incrustations.webp" width="100%" alt="Une image faite par le journal : l'image SSTV corrigée en haut à gauche (marquée « corrigée »), le montage de réception, le profil d'élévation avec les créneaux des diapos, le bilan SSTV (4/4 diapos de ce passage, meilleure note 96, 10/12 diapos de la série, 4 images), le ciel du passage et le logo SatMe"></p>

Le **Rapport du passage** montre aussi ses images SSTV dans la version choisie.

**Sur le téléphone** (*Journal des passages › Partager*) : la version par défaut du passage, **Marquer corrigée/fusion** et les mêmes éléments, incrusté et/ou carte — chacun à sa place d'origine, et le montage en chaîne simple. Le choix image par image et la place à la souris se font sur la page du journal servie au PC ; ils restent avec le passage.

### Rapport de passage

**Rapport du passage** (en-tête du passage ouvert ; un nouvel onglet) : le compte rendu d'observation du passage, en une page.

- **Passage** (AOS, TCA, LOS et azimuts, élévation max, transpondeur), **Station** (l'opérateur, le matériel tel que dessiné dans le [Montage](SatMe-PC-Montage-fr), l'indice Kp du moment), **Qualité du passage** (note *Excellent*, *Bon*, *Moyen*, *Faible* ; temps avec signal, S/B max, décodages).
- **Chronologie** : la cascade suivie du Doppler (tirée de l'enregistrement I/Q SigMF du passage, ou du *Journal détaillé* — *Réglages › Poste et rotor › Journal Doppler / CAT*), le niveau, l'élévation et les événements.
- **Décodé pendant le passage** (SSTV, APRS, FT8 / FT4, CW, télémesure, phonie), **Contacts**, **Enregistrements et fichiers**.
- **HTML** (un seul fichier, images dedans), **ZIP** (avec les sons, images, journaux Doppler, cascade), **Partager** (le fichier HTML, rien n'est envoyé en ligne), **Imprimer**.
