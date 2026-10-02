🇬🇧 [English version](FAQ)

# FAQ et dépannage

Les questions qui reviennent le plus, et ce qu'il faut vérifier d'abord.

## Passages et éléments

**L'ISS est décalée de quelques minutes.**
Ses éléments sont trop vieux : l'ISS freine dans l'atmosphère et fait des remontées d'orbite, des éléments d'une semaine la décalent de plusieurs minutes. Touche **Rafraîchir** (⟳) sur l'écran principal. Depuis la 20.74, SatMe garde les **éléments du moment les plus récents** de toutes les sources (jamais une prévision datée dans le futur), et lit aussi le bulletin TLE d'AMSAT, souvent plus frais que son JSON. Le badge de la page d'un satellite signale des éléments anciens (⚠ avec l'âge). Voir [Éléments orbitaux](Elements-orbitaux).

**Le statut AMSAT disparaît avec CelesTrak ou SatNOGS.**
Corrigé dans la 20.74 : le statut est retrouvé par le numéro NORAD grâce aux noms AMSAT, quel que soit le nom donné par la source (« OSCAR 7 », « ISS (ZARYA) »). La table des noms est téléchargée une fois par semaine. Les satellites prennent aussi le nom court AMSAT. Vérifie que **Paramètres › Sources orbitales › Source du statut** n'est pas sur *SatNOGS seul*.

**CelesTrak répond 403 / rien ne vient de CelesTrak.**
CelesTrak bloque les adresses trop insistantes. Garde le [serveur GP SatMe](Serveur-GP-SatMe) (par défaut) : les téléphones n'interrogent plus CelesTrak eux-mêmes.

## USB, poste et son

**SatMe ne voit aucun appareil USB.**
Il faut un adaptateur **OTG** (USB-C vers USB-A) et l'autorisation qu'Android demande au branchement. Avec deux postes, passe par un hub. Voir [Pilotage CAT](Pilotage-CAT).

**On n'entend rien de l'IC-9700.**
Choisis la source **Carte son USB** dans **Paramètres › Enregistrement** : l'IC-9700 envoie son son par le câble USB. La source micro n'entend que la pièce. Voir [Enregistrement audio](Enregistrement-audio).

**Le poste passe en USB sur un satellite FM.**
Corrigé dans la 20.74 pour les modes numériques entendus en FM (APRS en AFSK, packet, SSTV…). Sinon, vérifie le transpondeur choisi avec ⚙ sur la page du passage.

## APRS

**Le TH-D72 reçoit des trames mais rien n'arrive sur le téléphone.**
Le poste doit être en **KISS** : sinon il décode pour lui seul et n'envoie rien par USB. **Connecter** sur la page APRS fait tout (réglage, TNC, KISS). N'appuie pas sur la touche **TNC** du poste pendant la connexion : elle arrête le KISS. Si le bandeau indique *pas en KISS*, touche **Repasser en KISS**. Voir [Guide APRS](Guide-APRS).

**Mes trames n'apparaissent pas dans Messages.**
L'onglet Messages montre les conversations avec les stations (messages reçus et envoyés). Toutes les trames entendues sont dans **Paquets**.

**Le bouton d'émission reste gris.**
Il faut un indicatif (**Paramètres › Station / QTH**) et, avec un poste KISS, une fréquence connue ou confirmée. Le FT3D ne peut pas émettre depuis SatMe.

## SSTV de l'ISS automatique

**Est-ce que ça marche écran éteint ?**
Oui. Une fois la case cochée (appli ouverte), l'enregistreur reste actif avec une notification entre les passages et lance seul chaque enregistrement, 10 s avant le lever, jusqu'à 5 s après le coucher. Si Android ferme complètement l'appli entre deux passages, les enregistrements prévus sont perdus : garde la notification. Voir [Images SSTV](Images-SSTV).

**Faut-il aussi appuyer sur « Écouter et décoder » ?**
Non : la case lance l'enregistrement et le décodage SSTV à chaque passage. Choisis la source audio avant de cocher.

## Toujours bloqué ?

Active le **Journal des trames** dans **Paramètres › Radio (CAT) › Banc d'essai** pour un problème de poste, et décris ce que tu vois à F4IOZ dans les [issues](https://github.com/f4ioz/SatMe/issues) du projet.
