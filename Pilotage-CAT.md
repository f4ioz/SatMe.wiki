🇬🇧 [English version](Rig-control-CAT)

# Pilotage du poste (CAT)

SatMe pilote ton transceiver par l'USB : il envoie les fréquences de réception et d'émission corrigées du Doppler, le mode et la tonalité CTCSS, et règle le poste avant le lever du satellite. Tout se passe sur le téléphone, par un adaptateur USB-OTG.

<p>
<img src="images/fr-08-cat-rigs.webp" width="270" alt="Liste des postes">
<img src="images/fr-12-cat-card.webp" width="270" alt="Réglages CAT">
<img src="images/fr-02-pass.webp" width="270" alt="Page du passage">
</p>

*À gauche : le choix du poste. Au milieu : liaison et réglages pendant le passage. À droite : la page du passage, RX et TX corrigés du Doppler.*

## Postes pris en charge

| Choix dans **Paramètres › Radio (CAT) › Poste radio** | Ce que fait SatMe | État |
|---|---|---|
| **Icom IC-9700** | Mode satellite, MAIN/SUB, Doppler sur les deux VFO, mode et CTCSS | Essayé sur le vrai poste |
| **Icom IC-9100** | Comme l'IC-9700 : mode satellite, MAIN/SUB, Doppler, mode et CTCSS. Adresse CI-V 7C, 19 200 bauds | Éprouvé au banc ² |
| **Icom IC-910H** | Pareil, avec sa propre commande de mode satellite. Adresse CI-V 60, 19 200 bauds, par une interface CI-V (type CT-17) sur un adaptateur série USB | Éprouvé au banc ² |
| **Kenwood TS-2000 (mode SAT)** | Descente sur le VFO A, montée sur le VFO B, Doppler des deux côtés, mode de chaque côté et CTCSS | Essayé sur le vrai poste (FM, LSB/USB) — à partir de la 20.81 |
| **Kenwood TH-D72 (FM, full duplex)** | Un câble, deux bandes : l'une reçoit la descente, l'autre émet la montée | Essayé depuis un PC ; pas encore depuis le téléphone en OTG |
| **Yaesu FT-817 / Icom IC-705 (un poste par côté)** | Un poste reçoit, l'autre émet, chacun sur son câble | Paire de FT-817 essayée ; IC-705 ¹ |
| Même entrée, réception **Clé SDR** | Un FT-817 ou un IC-705 émet, une clé RTL-SDR reçoit | FT-817 essayé ; IC-705 ¹ |

¹ *Écrit et éprouvé avec un poste simulé, pas encore essayé sur un vrai IC-705.*
² *Écrit et éprouvé avec un poste simulé, pas encore essayé sur le vrai poste. Active le suivi (TRACK) du poste en mode satellite : comme l'IC-9700, le poste déplace lui-même la montée quand tu tournes le bouton.*

## Brancher

1. Branche le câble USB du poste sur un **adaptateur USB-OTG** (deux postes : un petit hub USB sur l'adaptateur).
2. Dans **Paramètres › Radio (CAT)**, choisis le **Poste radio**.
3. Active **Activer le pilotage CAT**. Android demande l'autorisation USB : accepte.
4. **Connecter**, puis **Tester liaison** : SatMe relit la fréquence du poste.
5. Ouvre un satellite : le poste suit le Doppler tout seul.

Le CAT se connecte aussi **tout seul** quand il le faut : au branchement du câble du poste, à l'armement de la SSTV automatique, et une minute avant chaque passage armé (de nouveau s'il est tombé). Seul un port dont le poste répond est gardé ; une tentative toutes les 45 s au plus. Le CAT ne fait que lire et régler les fréquences : rien n'émet.

### Toute la station sur un hub

<img src="images/station-wiring-fr.svg" width="760" alt="Câblage d'une station SatMe : le téléphone sur un hub USB alimenté, avec les postes, la carte son, la clé SDR, l'interface du rotor et la molette USB">

- Prends un hub **alimenté**, de préférence avec une entrée USB-C PD : il alimente la clé et les interfaces, et il peut recharger le téléphone pendant le passage. Une clé RTL-SDR tire à elle seule environ 300 mA.
- L'**IC-9700** n'a besoin que d'un câble USB, qui porte à la fois le CI-V et le son. Le **TS-2000** en demande deux : une interface CAT, et une carte son USB sur sa sortie BF.
- Mets la **clé RTL-SDR** sur une rallonge USB courte, loin du hub et du téléphone : elle capte moins de bruit à 137 MHz.
- Le hub occupe le port du téléphone : le **pupitre PC** passe donc par le Wi-Fi.
- SatMe garde **RTS et DTR bas** sur le port série d'un poste. Un autre logiciel sur un PC peut les lever en ouvrant le port, et sur certaines interfaces cela met le poste en émission.

## Icom IC-9700

- **Adresse CI-V (hex)** : `A2` par défaut.
- **Débit USB** : le *CI-V USB Baud Rate* du poste (19200 à 115200).
- **Chercher le bon port** : l'IC-9700 présente deux ports USB ; SatMe essaie celui choisi puis son voisin, et retient celui qui répond.
- SatMe pose le mode satellite, les modes des deux jambes et la tonalité CTCSS quand il arme un transpondeur.

## FT-817 ou IC-705 de chaque côté

<p>
<img src="images/fr-09-cat-sides.webp" width="270" alt="Réception et émission">
<img src="images/fr-10-cat-pair-card.webp" width="270" alt="Réglages de la paire">
</p>

*On choisit ce qui reçoit et ce qui émet ; la carte en dessous donne la liaison de chaque poste.*

Sous **Yaesu FT-817 / Icom IC-705 (un poste par côté)** :

- **Réception (descente)** : FT-817, IC-705 ou **Clé SDR**.
- **Émission (montée)** : FT-817 ou IC-705.

Cela couvre deux FT-817, deux IC-705, les deux mélanges, ou un poste en émission pendant que la clé reçoit.

| Poste | Liaison | Débit |
|---|---|---|
| FT-817 | 8N2 | menu n°14 (4800 / 9600 / 38400), le même sur les deux postes |
| IC-705 | CI-V 8N1, adresse `A4` | son *CI-V USB Baud Rate* ; sur « Auto », n'importe lequel convient |

Sur l'IC-705 : **Set › Connectors › CI-V › CI-V USB Port** = « Link to [REMOTE] » ou « Unlink », adresse **A4**, vitesse USB **Auto**.

**Préparer les postes** fait tout dans l'ordre : liste les adaptateurs, demande les autorisations, reconnaît quel poste reçoit et lequel émet, puis connecte.

- Une paire mixte se reconnaît au protocole : le câble qui répond en CI-V est l'IC-705.
- Deux postes de même marque se reconnaissent à leur bande : celui réglé près de la descente reçoit.
- L'attribution est mémorisée par le numéro de série du câble quand il en a un.

Avec la **Clé SDR** en réception, la cascade choisit le point d'écoute et le poste d'émission le suit (à l'envers sur un transpondeur inverseur). Voir [Extensions](Extensions-fr).

## Kenwood TS-2000

*À partir de la 20.81.* Essayé avec un RigExpert Tiny (CAT sur son premier port) et une carte son USB pour l'audio.

- Sur le poste : **mode SAT** activé (touche SAT), la descente côté principal, la montée côté secondaire. SatMe le signale si le poste n'est pas en mode SAT.
- **Vitesse CAT** (menu 56) : SatMe essaie 57600, puis 9600, 38400, 19200, 4800 et 115200, et garde celle qui répond.
- SatMe règle le VFO A (descente) et le VFO B (montée), les relit, règle le mode de chaque côté (FM, LSB/USB, CW) et le CTCSS de la montée, et rend chaque fois la main à la descente. Le bouton RX est relu sur les transpondeurs linéaires. Le S-mètre va au [journal des passages](Journal-des-passages).
- **SatMe n'émet jamais par le CAT**, et garde RTS et DTR bas : sur une interface comme le RigExpert, ils peuvent passer le poste en émission. Sur un RigExpert, seul le premier port (CAT) est ouvert ; le second (PTT/CW) n'est jamais écrit.
- Garde une **antenne ou une charge** sur le poste pendant les réglages : une interface mal câblée peut le passer en émission.

## Kenwood TH-D72

<p>
<img src="images/fr-11-cat-thd72.webp" width="270" alt="Pupitre du TH-D72">
</p>

*La bande d'émission, puis les deux bandes une fois connecté.*

- Un seul câble USB, les deux bandes : l'une reçoit, l'autre émet, Doppler compris.
- Sur le poste : les deux bandes affichées, le **full duplex** activé (menu), FM.
- Les fréquences suivent le pas de la bande : le TH-D72 refuse tout ce qui n'est pas sur sa grille de 5 kHz, le Doppler avance donc par pas de 5 kHz — suffisant pour les satellites FM.
- **Bande d'émission (montée)** : « émission A, réception B » ou l'inverse.
- Une fois connecté, le pupitre montre chaque bande : un pas de plus ou de moins, une fréquence tapée, la puissance (5 W, 0,5 W, 50 mW).
- Le même câble sert aussi au KISS APRS ([Guide APRS](Guide-APRS)), mais pas les deux à la fois.

## Pendant le passage

| Réglage | Effet |
|---|---|
| **Envoyer même sous l'horizon** | Le poste est réglé avant l'AOS : il est prêt dès le lever du satellite. Désactivé, le CAT attend que le satellite soit levé. |
| **Doppler en réception** | Passé le délai depuis ton dernier tour de molette, le téléphone accorde aussi la réception pour tenir la fréquence choisie. |
| **Reprise de la molette** | Silence exigé après ton dernier geste avant que SatMe reprenne le VFO de réception. |
| **Émission recalée immédiatement** | La montée suit la molette de réception sans attendre. |
| **Molette TX = décalage** | Duplex à deux postes : tourner le VFO d'émission revient à appuyer sur les boutons de décalage. |
| **Tonalité CTCSS (FM)** · **Auto depuis le nom du transpondeur** | Détecte « CTCSS 67.0 » dans le nom du transpondeur et applique la tonalité ; ou une tonalité choisie à la main. |

Modes : les transpondeurs FM et les modes numériques entendus en FM (APRS en AFSK, packet, SSTV…) mettent le poste en FM ; un transpondeur linéaire passe en USB à la descente et en LSB à la montée s'il est inverseur, ou en CW.

Sur la page du passage, **Offset RX** et **Shift TX** affinent chaque jambe ; le bouton de pause du Doppler (« DOPPLER EN PAUSE ») gèle toute écriture vers le poste, le suivi continue.

## Banc d'essai

<p>
<img src="images/fr-13-cat-bench.webp" width="270" alt="Banc d'essai">
</p>

*La séquence de début de passage rejouée contre un poste simulé.*

Replié en bas des réglages CAT :

- **Poste simulé** : le poste choisi, en mémoire. Tout l'enchaînement tourne, rien n'est émis.
- **Journal des trames** : les 200 dernières trames, traduites en clair.
- **Lancer le banc** : rejoue la séquence de début de passage. Un poste simulé refuse ce que le vrai refuse : une séquence saine ne produit aucun refus.

## Astuces

- Rien ne se passe ? Vérifie que l'OTG est activé, que l'autorisation USB a été donnée, et utilise **Tester liaison**.
- Fréquences inversées sur une station à deux postes ? Relance **Préparer les postes**, chaque poste sur sa bande.
- Si le journal des trames montre des refus, envoie-les à F4IOZ : ils disent exactement ce qui n'a pas marché.

Voir aussi : [Passages et suivi](Passages-et-suivi) · [QO-100](QO-100-fr) · [Guide APRS](Guide-APRS)
