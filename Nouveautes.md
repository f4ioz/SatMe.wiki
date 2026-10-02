🇬🇧 [English version](Release-notes)

# Nouveautés, version par version

Les versions publiées sur Google Play, de la plus récente à la plus ancienne. Le [README](https://github.com/f4ioz/SatMe/blob/main/README.fr.md) donne la liste complète des fonctions.

## 20.75

- **SSTV automatique sur n'importe quel satellite favori**, plus seulement l'ISS : choisis le satellite parmi tes favoris, puis son transpondeur (ceux marqués SSTV en tête ; un événement SSTV ponctuel passe souvent par un transpondeur non marqué). Le satellite reprend ensuite son transpondeur d'avant, et l'avertissement suit le satellite armé. Voir [Images SSTV](Images-SSTV).
- **PDF de la sélection** : une fenêtre demande combien de prochains passages de chaque satellite sélectionné mettre dans le PDF — seulement les cochés, ou les 1 à 20 prochains, cherchés jusqu'à deux semaines. Voir [Passages et suivi](Passages-et-suivi).
- Barre de sélection sur deux lignes (le bouton PDF était écrasé en français) ; jours dans la langue de l'appli ; quelques libellés traduits.

## 20.74

- **APRS (bêta)**, une page complète avec un bandeau d'état et six onglets : carte OpenStreetMap, messages et APRS Thursday, émission, paquets, trophées, réglages. Réception pendant l'enregistrement, par un poste KISS (Kenwood TH-D72, passé en KISS et réglé par SatMe) ou un Yaesu FT3D ; émission par l'IC-9700 ou le poste KISS ; sur l'ISS (145,825 MHz) ou en terrestre (144,800 MHz). Voir [APRS](Guide-APRS).
- **SSTV de l'ISS automatique** : chaque passage enregistré et décodé tout seul, de 10 s avant le lever à 5 s après le coucher, écran éteint compris.
- **Postes** : Kenwood TH-D72 en full duplex avec son pupitre ; un Yaesu FT-817 ou un Icom IC-705 de chaque côté, ou avec une clé SDR ; le transpondeur APRS de l'ISS (AFSK) met le poste en FM ; réglages CAT rangés. Voir [Pilotage CAT](Pilotage-CAT).
- **ISS à l'heure** : d'une source à l'autre, les éléments du moment les plus frais l'emportent (jamais une prévision pour plus tard), et le bulletin TLE d'AMSAT est lu avec son JSON. Voir [Éléments orbitaux](Elements-orbitaux).
- **Noms courts et statuts AMSAT** quelle que soit la source (correspondance par numéro NORAD).
- SSTV depuis un WAV ou un MP3 (carte SD du poste) ; liste des satellites fluide avec SatNOGS.

## 20.73

- SatMe comme radio dans Wavelog / Cloudlog ; envoi automatique des contacts.
- Pupitre du PC : corriger, mettre en pause ou supprimer un contact ; nouveaux carrés et doublons pendant la frappe ; profils Wavelog ; prochains passages.
- Poste réglé avant l'AOS par défaut ; paire FT-817 + IC-705 ; identifiants QRZ.com gardés au redémarrage.
- Serveur GP SatMe et source SatNOGS DB.

## 20.72

- Le retour ramène à la page d'où l'on vient ; réglages sans doublons ; accessibilité ; cartes de passage compactes.
- SSTV « Écouter et décoder » ; satellites muets masqués ; agenda du téléphone ; annonce vocale en tête des enregistrements.
