🇬🇧 [English version](METEOR)

# Images METEOR (LRPT)

*À partir de la 20.82, en bêta.* SatMe décode les images que les satellites météo russes **METEOR-M2-3** et **METEOR-M2-4** envoient sur 137,9 MHz (parfois 137,1 MHz), directement depuis une **clé RTL-SDR** branchée sur le téléphone : une image en couleur de jour et une en infrarouge, une bande d'environ 2 800 km de large le long du passage.

<p>
<img src="images/fr-64-meteor-direct.webp" width="270" alt="Réception en cours">
<img src="images/fr-65-meteor-fin.webp" width="270" alt="Passage décodé">
<img src="images/fr-66-meteor-galerie.webp" width="270" alt="Images reçues">
</p>

*Réception en cours, avec son aperçu · le passage décodé · les images reçues.*

<p><img src="images/meteor-67-passage.webp" width="540" alt="Un passage entier de METEOR-M2-4, couleur et infrarouge"></p>

*Un passage entier de METEOR-M2-4 (5 mars 2026, Alaska et mer de Béring), décodé par SatMe : couleur à gauche, infrarouge à droite.*

> **Bêta.** Le décodage est vérifié sur l'enregistrement d'un vrai passage de METEOR-M2-4 (6 076 trames, 8 ratées, tout le passage en images ; deux minutes de signal décodées en 14 s sur un téléphone). Il n'a pas encore été essayé en direct. La page le dit aussi.

## Ce qu'il faut

- Une **clé RTL-SDR** (RTL2832U) sur le téléphone, par un adaptateur USB-OTG — voir [Extensions](Extensions-fr).
- Une **antenne 137 MHz** : QFH, turnstile, V-dipôle… Le signal fait 120 kHz de large et il est numérique : la sortie audio d'une radio ne suffit pas.
- Le satellite **METEOR-M2-3** ou **M2-4** dans ta liste (**Réglages › Satellites**). L'ancien METEOR-M2 (2014) et le M2-2 n'émettent plus : SatMe les écarte.

## En direct

1. Ouvre la page de METEOR-M2-3 ou M2-4 un peu avant l'AOS. Sous la boussole, à la place de la SSTV, la carte **Images METEOR (LRPT)** dit ce qui manque (la clé, l'antenne) ou propose **Recevoir les images**.
2. Appuie : la clé se règle sur la voie **LRPT 72 kbps** sur 137,900 MHz (137,100 MHz quand c'est celle de la liste) et suit le Doppler. Le son, l'enregistrement MP3 et le décodage SSTV restent coupés : il n'y a rien à entendre. Démarrer la clé depuis sa propre carte (▶) fait la même chose.
3. La carte affiche la recherche, puis **Accroché : N lignes, N trames** et l'image qui se construit ; ■ arrête. Un appui ouvre la page **Images METEOR** (aussi dans le menu **⋮**).
4. Quand la clé s'arrête, les images sont écrites : **couleur** (canaux 2-2-1 : terres vert-brun, mer bleu sombre, neige et nuages blancs) et **infrarouge** (de jour comme de nuit). Le nord est en haut : un passage qui monte vers le nord est retourné. **Enregistrer maintenant** les écrit en cours de passage.

Sur la page : si le décodeur est **accroché**, les lignes et trames reçues, la qualité des symboles en dB (au-dessus d'environ 6 dB les trames passent), le décalage de porteuse trouvé, les canaux vus. Si le téléphone prend du retard, les blocs perdus sont comptés et font une bande noire.

## Quel transpondeur

Les listes METEOR de SatNOGS sont longues : LRPT à 72 et 80 kbps sur 137,1, 137,9 et 137,9125 MHz, une entrée « IQ recording », HRPT sur 1,7 GHz, bandes L, S et X. SatMe décode le **LRPT 72 kbps** : sur la page d'un METEOR c'est le transpondeur choisi d'emblée, et la clé y va toujours, quel que soit celui qui est sélectionné. La variante **80 kbps**, que les satellites utilisent parfois, n'est pas encore décodée : ce jour-là SatMe ne s'accrochera pas, même sur un bon signal.

## Automatique

**Démarrer tout seul à chaque passage** : une minute avant chaque passage de METEOR-M2-3 ou M2-4, la clé démarre sur le satellite ; elle s'arrête 30 s après le LOS et les images sont écrites. La page affiche le prochain passage.

- Il faut la clé branchée et **SatMe ouvert**, comme pour toute réception SDR.
- Une réception lancée à la main n'est jamais interrompue.

## Décoder un enregistrement

**Choisir un fichier** : un fichier WAV du signal brut — I/Q sur deux voies, 32 bits flottants, 16 ou 8 bits, de 150 à 3 000 kéch/s. Il est lu là où il est, sans copie (un passage pèse environ 1 Go). La date du nom de fichier (`20260305_0021`, `2026-03-05`…) devient celle de l'image. Un enregistrement venu d'ailleurs ne reçoit ni ton locator ni ton indicatif.

## Les images

Elles sont dans la galerie de la page METEOR : partager, enregistrer, supprimer. Comme les images SSTV et NOAA, elles sont aussi copiées dans le dossier d'export choisi pour les enregistrements, s'il y en a un.

- Un balayage manquant dans un seul canal est rebouché à partir de ses voisins ; les trous plus longs restent noirs.
- En couleur, un endroit où l'un des deux canaux manque reste noir plutôt que de prendre une fausse couleur.
- **Côtes et frontières** (interrupteur sur la page METEOR, activé par défaut) : tracées d'après l'orbite du satellite, les côtes en jaune, les frontières en blanc, sur l'aperçu et sur les images enregistrées. Il faut des éléments orbitaux à jour : avec de vieux éléments, les traits glissent le long de la trace (des éléments vieux de sept mois les décalent d'environ 140 km). Pour un enregistrement, le nom du satellite dans le nom du fichier (`meteor-m2-4…`) retrouve ses éléments, et l'orbite dit alors aussi si le passage montait ou descendait.

## Sous le capot

Le LRPT, c'est de l'OQPSK à 72 000 symboles par seconde, avec un code convolutif, du Reed-Solomon et des paquets CCSDS ; les lignes de l'imageur arrivent en blocs 8 × 8 compressés à la manière d'un JPEG. SatMe décode tout sur le téléphone, avec son propre code : pas de serveur, pas de réseau.
