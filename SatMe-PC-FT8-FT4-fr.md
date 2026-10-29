🇬🇧 [English version](SatMe-PC-FT8-FT4)

# SatMe-PC — FT8 / FT4 : réception et émission

← [Guide SatMe-PC](SatMe-PC-fr) · *Octobre 2026*

**Où** : espace **Modes** (touche **4**) › **FT8/FT4**. Tout tient sur une page, sans défilement (1920×1080, 1500×900, 1366×768) : à gauche la cascade (sa hauteur suit la fenêtre), sous elle les lignes décodées et « Qui appeler maintenant » ; à droite la carte **Émission FT8/FT4** et le radar. Sur un téléphone, les cartes s'empilent. Les autres modes numériques (APRS, télémesure, phonie…) : [Modes numériques](SatMe-PC-Modes-numeriques).

## Recevoir

Un onglet pensé pour voir la bande, pas seulement la lire. En haut : **Écouter** / **Arrêter**, **FT8** ou **FT4**, *Filtrer*, *CQ seulement*, **💬 Messages**, **👁 Stations guettées**. Le son : celui du poste par la carte son (onglet Son) ou la clé SDR. Les reports s'affichent comme envoyés : « R-12 » avec son R, « -07 » sur deux chiffres ; le texte libre est décodé.

- **L'anneau du créneau** : les 15 s en cercle, le compte à rebours, en cyan si le créneau est pair, en orange s'il est impair ; à côté, **l'horloge** lue d'après le DT des stations.
- **La cascade qui parle** : 46 s, les limites des créneaux et leur heure. **Chaque indicatif décodé est écrit avec son drapeau, à sa fréquence, dans son créneau.** Une **place libre** pour émettre est trouvée toute seule (le coin le plus calme entre 500 et 2 500 Hz, loin des stations décodées ; sur QO-100, seulement dans les segments numériques).
- **Le radar** : chaque station est un point à son azimut et à sa distance depuis ton QTH, qui pâlit avec le temps et pulse quand elle vient d'être entendue. Vert pour un CQ, ★ pour un pays nouveau pour ton carnet, rose si elle t'appelle.
- **Qui appeler maintenant** : les stations des 5 dernières minutes, classées par ce qu'elles apporteraient (nouveau pays, nouveau locator, distance, force, CQ, rareté) ; un clic prépare le contact dans le carnet.
- Des **marques** pareilles partout (liste, messages, cascade) : m'appelle, guettée, nouveau pays, nouveau locator, déjà contactée. **Stations guettées** : les indicatifs à surveiller. Un **bandeau** quand la réception va mal (pas de son, silence numérique, rien de décodé depuis 40 créneaux).
- **💬 Messages**, comme une messagerie : les conversations entre deux stations (drapeaux, dernier message, ✓ quand le QSO est bouclé), chacune en bulles, ou tout au fil de l'eau. Chaque message dit ce qu'il est : 📣 appel, 📍 locator, 📶 report, ✅ report reçu, 🤝 RR73 / 73.

**Le décodeur**, mesuré sur un corpus de créneaux entiers (stations faibles jusqu'à −22 dB, chevauchements, pentes Doppler, FT4) : la **dérive Doppler** connue du satellite retirée avant le décodage ; chaque candidat lu dans son propre canal étroit (début au 1/32 de symbole, fréquence au 1/16 de ton) ; les signaux décodés **soustraits** et le reste fouillé à nouveau ; la dérive résiduelle cherchée, et celle d'un LNB qui bouge (jusqu'à ±15 Hz/s, voir [Un LNB qui dérive](SatMe-PC-QO-100-fr#un-lnb-qui-dérive)) ; les **indicatifs hachés** retrouvés (`<INDICATIF>` quand il est connu) ; pendant un QSO, le **décodage par attente** des réponses possibles du correspondant (marqué *ap*). SatMe-PC creuse plus quand le satellite est bas ou qu'il reste du temps dans le créneau. L'écoute FT8 (en marche ou non) et le mode FT8 / FT4 sont gardés d'un redémarrage à l'autre.

**PSK Reporter** (Réglages, coupé d'origine) : les stations FT8 / FT4 entendues envoyées toutes les 5 minutes avec leur locator, la fréquence et le satellite — seulement quand la fréquence est sûre (poste en CAT).

## Sur votre site

Avec la [Publication web](SatMe-PC-Publication-web) prête (un module facultatif, décoché d'origine) :

- La carte **Passages FT8/FT4 sur le site** liste les passages du journal où des messages ont été reçus ; **🌐** envoie un passage avec ses créneaux, les stations entendues et leurs locators (type `ft8-passage`, *Sur clic* d'origine ; en *Automatique*, de lui-même à la fin de chaque passage).
- La ligne **FT8/FT4** du direct (*En direct*, décochée d'origine) envoie chaque créneau FT8 (15 s) ou FT4 (7,5 s) une fois décodé : le satellite du passage en cours (ou la bande), chaque message avec sa fréquence audio, son report, son texte, l'indicatif et le locator qu'il donne, CQ ou pour vous (60 au plus), et une petite bande de la cascade pour dessiner le spectrogramme (type `direct-ft8`).

Seulement des messages entendus sur l'air.

## Émettre

La carte **Émission FT8/FT4** de l'onglet, à droite au-dessus du radar, envoie FT8 et FT4 par l'**IC-9700** que SatMe tient déjà (Réglages › Émission) : son PTT par le CAT, le son vers la carte son USB du poste ou par le réseau. Codage fait dans SatMe d'après la description du protocole publiée dans QEX (juillet–août 2020, domaine public) — message de 77 bits, CRC-14, code LDPC (174, 91), GFSK à 8 tons (FT8, BT = 2) ou 4 tons (FT4, BT = 1) avec rampes — et vérifié en repassant chaque message par le décodeur de SatMe.

- **Six messages** comme dans WSJT-X : Tx1 (appel avec locator), Tx2 (report), Tx3 (R + report), Tx4 (RR73, ou RRR), Tx5 (73), Tx6 (CQ). Faits depuis ton indicatif et ton locator et la station choisie, modifiables (un texte qui ne se code pas est signalé) ; un clic sur **Tx** choisit le prochain envoyé. Indicatifs composés (`EA8/F4IOZ`, `PJ4/K1ABC`) et indicatifs hachés `<…>` pris en charge, texte libre de 13 caractères.
- **Commencer** : **double-clic sur une ligne décodée** (ou le bouton ↩) pour répondre à cette station, dans le créneau opposé au sien ; ou **📣 Appeler CQ**, en créneau pair ou impair ; **Activer l'émission** reprend l'envoi du message choisi. La **séquence automatique** (cochée d'origine) avance ensuite seule : report → R + report → RR73 → 73. Une station qui t'appelle alors que rien n'est commencé est montrée, jamais répondue d'elle-même.
- **Fréquence d'émission** : marquée en rouge sur la cascade ; **Maj + clic** dans la cascade la déplace, **▼ place libre** la met sur la place libre trouvée. Au début d'un QSO, SatMe la décale vers une place libre si une station décodée l'occupe — **jamais sur la fréquence de la station appelée** ; « Garder la fréquence d'émission » l'empêche de bouger.
- **Fin du QSO** : RR73 ou 73 envoyé (ou 73 reçu après ton RR73), l'émission s'arrête et la carte **QSO terminé** propose le contact, prérempli (indicatif, locator, reports envoyé et reçu, mode FT8 ou FT4, satellite et mode de propagation SAT pour l'ADIF, ou terrestre) : **✓ Noter le QSO** l'écrit au carnet, rien n'est noté sans ce geste.
- **Sur un satellite** (transpondeur linéaire, RS-44 par exemple) : la montée suit le Doppler et le décalage d'émission du satellite (« Aligner… ») comme en phonie ; sur un transpondeur inversé, la montée est en LSB et le signal revient sur la descente à la même fréquence audio au-dessus du cadran (USB). La carte dit où il monte et où il revient ; SatMe refuse si le signal sortait de la bande passante montante, si l'émetteur choisi n'a pas de montée (balise) ou n'est pas un transpondeur linéaire. Sur QO-100, les règles de l'IC-9700 restent (pas sur une balise, LEILA coupe).
- **Mode données (USB-D)** (sous le repli **Réglages** de la carte, avec le niveau audio ; cochée d'origine) : tant que l'émission est armée (écoute en marche), SatMe met l'IC-9700 en **USB-D / LSB-D** (FM-D sur une bande en FM) : le poste prend alors son son d'émission de *DATA MOD* (MENU › SET › Connectors › MOD Input : **USB**, ou **LAN** par le réseau), comme WSJT-X. En **mode satellite**, les **deux bandes** passent en données (montée et descente, réception comprise, comme WSJT-X) ; hors mode satellite, le VFO en service. Seul le drapeau « données » change, jamais USB ou LSB ; la boucle Doppler le garde quand elle réécrit les modes (nouveau transpondeur, mode remis). **Rien n'est commuté pendant le PTT** : l'émission attend que le poste soit en USB-D, et la remise attend la fin du message. **À l'arrêt** (émission désactivée, QSO fini, écoute arrêtée, page fermée, poste déconnecté), chaque bande retrouve son drapeau d'avant — un USB-D réglé à la main reste USB-D. La carte montre le mode lu au poste (« poste : USB-D ✓ »). Commandes CI-V : sélection de la bande (`07 D0`/`07 D1`), puis `1A 06 01 01` (données, filtre 1) ou `1A 06 00 00` ; `26` n'est pas utilisée, l'IC-9700 la refuse en mode satellite. Par USB comme par le réseau.
- **Case décochée, ou autre poste** (IC-9100, IC-910H, TS-2000, FT-817, IC-705 : mode données non commuté par SatMe, et SatMe ne fait émettre que l'IC-9700) : la boucle satellite tient le mode ; régler le poste pour que la BLU prenne le son USB (IC-9700 : *DATA OFF MOD* = USB, ou MIC,USB), comme pour le micro de la page.

## La règle : pas de QSO robotisé ni sans opérateur

C'est une condition attachée aux noms FT8 et FT4. Dans SatMe-PC : un QSO ne commence que par ton geste (double-clic, « Appeler CQ ») ; un **chien de garde de présence** (3 min d'origine, 1 à 10) arrête l'émission sans geste de ta part pendant ce temps — CQ compris, le décompte est affiché ; la page fermée ou injoignable plus de 15 s l'arrête aussi. **■ Arrêter l'émission** est toujours là : sur la carte, dans un bandeau visible depuis tous les onglets tant que l'émission est armée, dans le voyant TX de l'en-tête, et **Échap**.

## Avant d'émettre

SatMe vérifie : l'écoute FT8/FT4 en marche (l'émission suit le décodage), l'**horloge du PC** lue d'après les stations (refus au-delà de **±0,5 s en FT4**, ±1 s en FT8), le poste connecté et autorisé (règles de Réglages › Émission : minuterie, plafond de puissance, émission par le réseau). Le PTT est pris 0,2 s avant le son, rendu une fois le son parti ; le départ peut glisser jusqu'à 2 s (FT8) ou 1,3 s (FT4) dans le créneau pour attendre le décodage du créneau précédent. PSK Reporter ne change pas.

## En démonstration

`satme --demo` : rien n'est jamais émis — l'émission est simulée (le son fabriqué puis jeté) et des stations fictives (indicatifs en Q) appellent CQ et répondent, pour essayer la page sans radio.

## Premier essai sur l'air, pas à pas

On reste devant l'écran tout le long :

1. **L'horloge** : le PC synchronisé (NTP : `timedatectl` doit dire *System clock synchronized: yes*) ; dans l'onglet, l'horloge lue d'après les stations reste sous ±0,5 s.
2. **Le poste** : l'IC-9700 connecté en CAT (USB ou réseau) ; *Réglages › Émission* : la carte son du poste, une **puissance au plus** basse (10 % par exemple), la minuterie. Sur le poste : *MENU › SET › Connectors › MOD Input › DATA MOD* = **USB** (ou **LAN** par le réseau), VOX coupé.
3. **Écouter d'abord** : onglet **FT8/FT4**, l'écoute en marche sur la fréquence voulue (terrestre, ou QO-100 bande étroite dans le segment numérique), des stations décodées.
4. **La carte Émission FT8/FT4**, repli **Réglages** : *Mode données (USB-D)* coché, le niveau audio (à baisser si l'ALC du poste bouge) ; la carte doit dire « poste : USB-D ✓ » une fois l'émission armée.
5. **Un premier message** : **▼ place libre**, puis **📣 Appeler CQ** ; regarder l'ALC et la puissance du poste, et sur QO-100 son signal sur la descente, plus faible que la balise. **■ Arrêter l'émission** (ou **Échap**).
6. **Un QSO** : double-clic sur un CQ décodé ; la séquence avance seule, tu restes là (le chien de garde arrête tout sans geste de ta part) ; **✓ Noter le QSO** à la fin. Ensuite seulement : un satellite linéaire (RS-44 en haut de passage), après l'avoir aligné (**Aligner…**).

*Réglages de l'émission* : [L'IC-9700 en émission](SatMe-PC-Reglages#lic-9700-en-émission) (minuterie, puissance au plus, carte son, émission par le réseau) · l'alignement d'un transpondeur : [Aligner…](SatMe-PC-Reglages#convertisseurs-transverters-et-calibration).

<p align="center">
<img src="images/pc-ft8.webp" width="49%" alt="FT8 sur QO-100 : l'anneau du créneau, la cascade avec les indicatifs à leur fréquence, le radar des stations, qui appeler maintenant">
<img src="images/pc-ft8-messages.webp" width="49%" alt="FT8, les messages : les conversations entre deux stations, et le fil au fil de l'eau en bulles">
</p>
