🇬🇧 [English version](SatMe-PC-SSDV)

# SatMe-PC — SSDV : les images envoyées en paquets

← [Guide SatMe-PC](SatMe-PC-fr) · *octobre 2026*

Le **SSDV**, c'est une image découpée en paquets de 256 octets (blocs JPEG, CRC-32 et Reed-Solomon) : chaque paquet reçu met ses blocs en place, ceux qui manquent restent gris, et une image renvoyée plus tard comble les trous. SatMe-PC le décode depuis plusieurs sortes de signaux, rassemble les paquets **passage après passage**, et montre les images dans *Télémesure › Images SSDV* et dans l'onglet SSTV. **Réception seulement** : rien n'est jamais émis.

## D'où viennent les paquets

La chaîne suit l'émetteur du satellite dans SatNOGS DB :

| Satellite | Signal | Où SatMe-PC le lit |
|---|---|---|
| **SO-127 (HADES-SA)** et les autres satellites « GENESIS » d'AMSAT-EA | FSK étroite à deux tons, reçue en **BLU (USB)** | *Télémesure › **SSDV en BLU*** (plus bas) |
| **IO-86 (LAPAN-A2)** | SSDV relayé par son répéteur FM en **AFSK 1200** (ssdv2sat) | le décodeur APRS de la carte son (poste en FM) : trames nues ou en AX.25, paquets entiers ou plus courts ; le passage marqué « AFSK 1200 » |
| les cubesats en **FSK / GMSK 1200–9600 bit/s** | paquets | *Télémesure › **Paquets*** (les I/Q du SDR, voir [Télémesure](SatMe-PC-Modes-numeriques#télémesure)) |
| **Geoscan-2/4/5, 239Alferov** | pas de SSDV mais des **morceaux de JPEG** dans leurs trames GFSK 9600 (mot de synchro 0x930B51DE, blanchiment PN9, CRC-16) | le même décodeur de paquets ; l'image s'affiche au fil des morceaux (gardés dans `telemesure/geoscan/`) |

Pas encore lu : ASRTU-1 (BPSK 9600, codage concaténé CCSDS). Chaque décodeur est **coupé d'origine**.

## Régler le poste : tous les émetteurs, ou « Autre fréquence… »

Dans **Suivi › Fréquences (Doppler)**, la liste des émetteurs montre maintenant **tous les émetteurs actifs** du satellite (SatNOGS DB), quel que soit leur mode (« SSDV », « GENESIS FSK »…), chacun **avec sa fréquence et le mode que prend le poste**. La FSK lente (moins de 1200 bit/s), le SSDV et la « GENESIS FSK » de SO-127 mettent l'IC-9700 en **USB-D** (USB en mode données : le son par l'arrière, le micro coupé) — plus en FM.

**Autre fréquence…**, en bas de la liste : une descente en MHz, une montée facultative (SatMe n'émet jamais de lui-même) et le mode du poste (USB, USB-D, LSB, LSB-D, FM, FM-D, CW) ; corrigée du Doppler comme les autres et **gardée pour ce satellite** ; **Oublier** la retire. La page servie au téléphone fait de même. Voir [Suivi](SatMe-PC-Passages-et-Agenda#suivi--les-passages-et-le-satellite-suivi).

## SSDV en BLU : SO-127 (GENESIS FSK)

SO-127 (HADES-SA, 436,875 MHz) émet en FSK à deux tons **directement sur la porteuse** : 800 bit/s avec 1600 Hz entre les deux tons (200 bit/s avec 1125 Hz certains mois). Un récepteur FM la perd ; en **USB**, ce sont deux tons dans le son.

**Où** : espace **Modes** › **Télémesure** › **SSDV en BLU**.

1. **Le poste** : suivre le satellite, puis choisir son émetteur « SSDV », « GENESIS FSK » ou « FSK 800 » dans *Fréquences (Doppler)* : SatMe met l'IC-9700 en **USB-D** sur la descente, Doppler corrigé.
2. **Le son** : *carte son* (celle de l'onglet Son — le codec USB de l'IC-9700) ou *récepteur SDR* (le SDR en USB).
3. **Débit** : selon l'émetteur, ou 800 / 200 bit/s à la main.
4. Cocher le décodeur. Les deux tons sont cherchés dans toute la bande audio (le reste du Doppler suivi), puis les trames GENESIS (synchro 0xBF35, CRC-16, désembrouilleur) **et** une recherche SSDV directement dans les bits : un paquet sort même si l'emballage était mal lu.

- **Capturer les bits** : les bits démodulés de chaque passage gardés (`telemesure/genesis/`), pour les relire ou les étudier plus tard.
- **Relire** : un enregistrement de l'onglet Son, une capture, ou **Fichier…** — un WAV du son en USB de n'importe quel logiciel (PCM 8 à 32 bits ou flottant, mono ou stéréo). Ses paquets rejoignent les images, le passage au nom du fichier.
- **Essai** : une mire fabriquée en paquets SSDV, avec du bruit et une dérive, dans un décodeur à part ; rien n'est gardé.

**Vérifié sur des signaux fabriqués seulement** (bruit, dérive, les deux débits). Pour le vérifier sur un vrai passage : enregistrer le son USB du passage (*Son › Enregistrer*, le poste en USB-D sur l'émetteur « SSDV » de SO-127) avec **Capturer les bits** coché, puis **Relire** l'enregistrement.

## Les images : Télémesure › Images SSDV

Le sous-onglet **Images SSDV** reconstitue les images trouvées dans les paquets de tous les décodeurs, au fil des paquets ; l'image se met à jour en direct pendant le passage.

- **Sur plusieurs passages** : les satellites renvoient souvent une image, ou sa suite, une orbite ou un jour plus tard. Un paquet de même indicatif et même numéro d'image qu'une image reçue dans les 3 derniers jours, de même taille et qualité, **la complète**. Les doublons (les deux lectures des bits, un rejeu, un import) ne sont gardés qu'une fois ; le CRC de chaque paquet est vérifié.
- Chaque image affiche **N/M paquets, X %** (M estimé, « ≈ », tant que le dernier paquet n'est pas arrivé), **en cours** ou **complète**, une **bande** de ses paquets colorés selon le passage qui les a apportés (foncé : manquant) et la liste des passages (heure, paquets, source).
- **Gardé sur le disque** (`telemesure/ssdv/paquets/`) : une image en cours survit à un redémarrage. Une image complète est écrite en JPEG et rejoint la galerie.
- **⤓ PNG / ⤓ JPEG** exportent une image telle qu'elle est (blocs manquants en gris) ; **Abandonner** oublie une image en cours et ses paquets.
- **Importer des paquets…** : les paquets d'un passage manqué depuis un fichier — paquets SSDV bruts, fichier KISS, ou journal de trames de SatMe. Ils rejoignent les images en passage à part.
- En démonstration (`--demo`), deux images fictives assemblées sur deux passages : l'une complète, l'autre à quelques paquets près.

<p align="center"><img src="images/pc-telemesure-paquets.png" width="100%" alt="Télémesure, sous-onglet Paquets après un essai : trames AX.25 à 9600 bit/s (G3RUH) marquées essai, et l'image SSDV reconstituée paquet par paquet"></p>

## Dans l'onglet SSTV

**SSTV › Images** montre aussi les **images SSDV des trois derniers jours**, en cours ou complètes, avec leurs paquets reçus et manquants et les passages qui les ont apportées : les images des satellites au même endroit. Voir [SSTV](SatMe-PC-SSTV-fr#les-images).

## Avec l'auto-pilote : les campagnes SSDV

Une campagne *Agenda › SSTV · auto-pilote* peut recevoir du SSDV : **Décodeur SSDV en BLU (SO-127)** dans sa chaîne de réception (coché de lui-même pour un satellite qui émet ainsi) allume le décodeur pour ses passages, depuis le son de la campagne, puis remet tout comme avant. La fréquence propre de la campagne peut être en **USB ou USB-D**. Le compte rendu du passage dit **combien de paquets sont arrivés**. Réception seulement : la montée du satellite n'est jamais utilisée. Voir [Campagnes SSTV : l'auto-pilote](SatMe-PC-Passages-et-Agenda#campagnes-sstv--lauto-pilote).

## Sur votre site

Avec la [Publication web](SatMe-PC-Publication-web) prête, le **🌐** sous chaque image l'envoie à votre site (type `ssdv-image`, *Sur clic* d'origine, ou *Automatique*) : satellite, numéro NORAD, premier et dernier paquet, paquets reçus / attendus et manquants, passages qui en ont apporté (et l'auto-pilote). Une image déjà envoyée **repart d'elle-même** quand d'autres paquets arrivent, sous la même clé : le site la remplace. Vers un dossier aussi.
