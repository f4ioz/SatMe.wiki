🇬🇧 [English version](SSTV)

# Images SSTV

SatMe décode les images SSTV directement dans le son du passage : dès qu'un enregistrement tourne, le décodeur guette l'en-tête et construit l'image ligne par ligne. Il sait aussi enregistrer et décoder seul chaque passage de l'ISS.

<p>
<img src="images/fr-16-sstv.webp" width="270" alt="Réception en direct">
<img src="images/fr-17-sstv-auto.webp" width="270" alt="SSTV automatique">
<img src="images/fr-18-sstv-gallery.webp" width="270" alt="Images reçues">
</p>

*Réception en direct · SSTV automatique · images reçues.*

## Modes

Robot 36/72, Martin M1/M2, Scottie S1/S2/DX et PD 50/90/120/160/180/240/290 — l'ISS utilise le PD 120 et le PD 180.

## Réception en direct

1. Ouvre **SSTV** depuis le menu ⋮.
2. Choisis la **Source du son** : **Micro du téléphone**, **Bluetooth** ou **Carte son du poste** (voir [Enregistrement audio](Enregistrement-audio)).
3. Touche **Écouter et décoder**. Cela lance un enregistrement avec le décodage SSTV — comme le ● de la page d'un satellite.
4. L'image apparaît ligne par ligne et est enregistrée en PNG, nommée d'après le satellite, l'heure UTC et le mode. Une image coupée par la fin du passage est gardée, marquée « partielle ».

Options :

- **Auto (VIS)** : le mode est lu dans l'en-tête. Un mode imposé à la main n'attend plus d'en-tête ; **Caler maintenant** accroche la trame sur la prochaine impulsion de synchro.
- **Décodage continu** : démarre une image sur ses tops de synchronisation, même sans en-tête.

## SSTV automatique

Une case, et SatMe s'occupe d'un événement SSTV à ta place — sur l'ISS, ou sur l'un de tes satellites favoris (RS40, un cubesat qui envoie des images…).

1. Choisis d'abord la **Source du son** (elle est fixée au moment où tu coches ; décoche et recoche pour la changer).
2. **Satellite (parmi les favoris)** : l'ISS vient en tête ; ajoute un satellite à tes favoris pour le voir ici.
3. **Transpondeur** : ceux marqués SSTV viennent en tête, avec 🖼. Si aucun n'est marqué SSTV (souvent le cas pour un événement ponctuel), choisis celui de la descente annoncée.
4. Sous **S'arrêter après le passage de**, choisis le dernier passage à enregistrer (heure et élévation maximale).
5. Coche **SSTV automatique**.

Ensuite SatMe :

- choisit ce satellite et ce transpondeur, en gardant celui que tu utilisais ;
- active l'enregistrement et le décodage SSTV ;
- démarre l'enregistrement **10 s avant le lever** et l'arrête **5 s après le coucher**, passage après passage, jusqu'au passage choisi ;
- garde une notification entre les passages (« Prochain passage … · n à enregistrer ») — c'est elle qui permet d'enregistrer écran éteint ;
- rend au satellite son transpondeur d'avant quand tu décoches, ou après le dernier passage.

Pas besoin de toucher **Écouter et décoder**. Choisir un autre satellite pendant l'automatisme affiche un avertissement : le garder, ou l'arrêter. Si le CAT pilote le poste, le poste suit alors le satellite ouvert, plus celui armé pour la SSTV.

Arrêter pendant un passage automatique ne termine que ce passage ; les suivants restent prévus.

## Redécoder un enregistrement

**Choisir un enregistrement** repasse un MP3 dans le décodeur — même un enregistrement fait avant l'arrivée du SSTV. **Importer un fichier…** y ajoute un WAV ou un MP3 d'ailleurs, par exemple l'enregistrement de la carte SD du poste (IC-9700…) lue avec un lecteur de carte USB ; ses images portent l'étiquette IMPORT.

## Images reçues

Toutes les images, les plus récentes d'abord, filtrables par satellite. Chacune se partage, s'enregistre dans la galerie ou se supprime. Si un dossier d'export est réglé pour les enregistrements, les PNG y sont copiés aussi.

## Avec la clé SDR

Une clé RTL-SDR sur le téléphone reçoit l'ISS directement, suit le Doppler et décode le SSTV en direct — sans poste. Voir [Extensions](Extensions-fr).

## Astuces

- Un son propre et non traité décode le mieux : carte son USB ou prise casque, **Audio brut** activé.
- Ni saturé ni trop faible : vise les deux tiers de la barre de niveau.
- Garde une fréquence stable : le SSTV est sensible à la dérive. Avec le CAT, le Doppler est suivi pour toi.
- Une mire SSTV, avec évanouissements simulés, est dans les réglages pour éprouver la chaîne de bout en bout.

Voir aussi : [Enregistrement audio](Enregistrement-audio) · [Passages et suivi](Passages-et-suivi) · [Pilotage CAT](Pilotage-CAT)
