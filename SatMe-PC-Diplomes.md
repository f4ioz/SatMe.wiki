🇬🇧 [English version](SatMe-PC-Awards)

# SatMe-PC — Diplômes : ceux qu'on peut obtenir

← [Guide SatMe-PC](SatMe-PC-fr) · *Octobre 2026*

**Où** : espace **Ciel** (touche **1**) › **Agenda** › sous-onglet **Diplômes**.

Les diplômes que la station peut demander, et où elle en est pour chacun. **Rien n'est jamais envoyé** : SatMe prépare, tu remplis toi-même le formulaire de l'émetteur.

## D'où ils viennent

- **Les diplômes permanents**, comptés dans le [carnet](SatMe-PC-Carnet-et-Journal#le-carnet) : AMSAT Satellite Communicators Club, Oscar Achievement / Sexagesimal / Century, W4AMI, SA AMSAT, VUCC/r ; ARRL VUCC Satellite, DXCC Satellite, WAS Satellite. Règlements lus sur amsat.org et arrl.org, liens sur chaque carte.
- **Le diplôme ARISS SSTV** de chaque session : lu sur sa page (ariss.pzk.org.pl/sstv, toutes les 12 h au plus), ou déduit de l'agenda ARISS et de tes [campagnes SSTV](SatMe-PC-Passages-et-Agenda#campagnes-sstv--lauto-pilote).
- **Les certificats annoncés** dans les flux AMSAT News Service, AMSAT-UK et AMSAT-F : une phrase qui promet un diplôme à qui reçoit une image.

Tout est gardé sur le PC (`diplomes-cache.json`, `diplomes.json`) : la liste reste hors ligne. AMSAT-F et le REF n'ont pas de diplôme satellite permanent (vérifié le 27/10/2026). En [démonstration](SatMe-PC-Demo-fr) : des diplômes fictifs seulement, rien n'est lu en ligne.

## Ajouter depuis une affiche…

**Ajouter depuis une affiche…** : l'image d'une affiche (lue par **tesseract** sur ce PC, en couleurs inversées et agrandie : les lettres blanches sur un bandeau coloré se lisent mieux), ou le texte d'une annonce collé. SatMe en tire :

- l'émetteur et son indicatif, l'événement (« ARISS SSTV Series 34 ») ;
- ses dates (en anglais, français, espagnol, portugais) ;
- la **date limite** (« Request deadline: October 30, 2026 », ou « 48 heures après la fin ») ;
- le lien du formulaire (un bit.ly écrit sur l'affiche ; celui d'un QR code n'est pas lu).

Tout se vérifie dans le formulaire avant **Ajouter le diplôme**.

## Comparé à ce que la station a

- **Un diplôme d'événement** : les images de la galerie SSTV reçues pendant la période (le bon satellite, deux heures de marge, les versions corrigées et fusionnées écartées), les mieux notées d'abord. La période d'une session ARISS s'étend à l'agenda ARISS ou à la campagne qui la chevauche (deux jours au plus).
- **Un diplôme du carnet** : locators, entités DXCC, États (Alaska et Hawaï par le préfixe, sinon la ville notée « Dallas, TX »), stations ou contacts par satellite — **contactés, pas confirmés** : l'émetteur vérifie les QSL / LoTW.

## L'état de chacun

« Obtenable — à demander avant le 30/10 », « En cours : 37/100 locators », « À venir », « Événement en cours », « Demandé le… », « Reçu le… », « Expiré », « Aucune image reçue pendant l'événement ».

- **Marquer demandé**, **Marquer reçu**, **Joindre le diplôme reçu…** (son image, gardée dans `diplomes/`), **Masquer** ; **Retirer** pour ceux ajoutés à la main.
- Avec la [Publication web](SatMe-PC-Publication-web) prête : **Envoyer le diplôme reçu** envoie son image (ou son PDF) à votre site, seulement sur ce clic ; et, la case **Diplômes** cochée sous *En direct*, les diplômes suivis et votre progression partent vers votre site dès qu'ils changent (jamais les contacts comptés, les noms d'images, les notes ni vos coordonnées).

## Prévenir

Comme pour les [activités à venir](SatMe-PC-Passages-et-Agenda#activités-à-venir--les-sources-en-ligne) : une bulle, « Dernières alertes », un compteur sur le sous-onglet. Quand un diplôme devient obtenable, quand sa date limite est dans *N* jours (3 d'origine), quand un nouveau diplôme d'événement est annoncé en ligne ; chacun une fois, chacun se coupe.

## Préparer la demande

**Préparer la demande** : tout ce que le formulaire demande, à copier champ par champ ou d'un coup :

- indicatif et locator (Réglages), nom et courriel (carte **Pour les demandes** : jamais devinés, « à remplir » sinon), la région du monde ;
- les images choisies (les meilleures cochées), avec leur date, heure UTC, fréquence, mode et passage ;
- pour un diplôme du carnet, la liste des locators ou des entités.

Puis **Ouvrir le formulaire ↗**, **Télécharger le pack** (les originaux et leur QSL, comme le [pack ARISS](SatMe-PC-SSTV-fr#options-sstv) des options SSTV) et **Marquer demandé**.

Le remplissage automatique des formulaires d'autres sites viendra plus tard, et seulement avec ton accord explicite.
