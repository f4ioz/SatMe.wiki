🇬🇧 [English version](Installation)

# Installer SatMe

SatMe est une application Android gratuite pour les radioamateurs qui trafiquent par satellite. Tout se passe sur le téléphone : pas de compte, pas de publicité, pas d'inscription.

<p><img src="images/icon.png" width="96" alt="Icône de SatMe"></p>

## Ce qu'il faut

| | |
|---|---|
| Android | 8.0 ou plus récent |
| Écran | n'importe quel téléphone ; l'affichage est en portrait |
| Réseau | pour télécharger les éléments orbitaux ; les passages se calculent ensuite hors ligne |
| Matériel facultatif | adaptateur USB-C OTG pour les câbles CAT, cartes son USB, clés RTL-SDR, postes KISS |

## Installer depuis Google Play

1. Ouvre Google Play sur le téléphone et cherche **SatMe** (paquet `fr.f4ioz.satcombo`).
2. Touche **Installer**.
3. Ouvre l'appli : au premier lancement, elle télécharge les éléments orbitaux et affiche les passages au-dessus de ta position.

Les mises à jour arrivent par Google Play, comme pour toute appli. SatMe n'est pas distribué en APK sur GitHub : le dépôt ne contient que le code source.

## Autorisations

SatMe demande chaque autorisation au moment où une fonction en a besoin, pas au démarrage.

| Autorisation | À quoi elle sert |
|---|---|
| Localisation | ton QTH : passages, Doppler, locator. Tu peux saisir un locator à la place. |
| Micro | enregistrement des passages (MP3), décodage SSTV et APRS en direct |
| Notifications | alertes de passage, notification d'enregistrement, fêtes APRS |
| Périphériques USB | câbles CAT, carte son USB, clé SDR, poste KISS, rotor — demandée au branchement |
| Bluetooth (à la demande) | source audio Bluetooth mains libres, boussole Bluetooth |

## Ton indicatif

L'indicatif se saisit une fois dans les réglages (Station / QTH). Il sert au carnet, à l'export ADIF et aux trames APRS que tu choisis d'émettre. SatMe ne l'envoie jamais nulle part de lui-même : les requêtes réseau ne portent que le User-Agent `SatMe/<version> (Android <n>)`. Voir [Confidentialité](Confidentialite).

## Étape suivante

→ [Premiers pas](Premiers-pas)
