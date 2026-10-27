🇬🇧 [English version](SatMe-PC-Orbits)

# SatMe-PC — Orbites : la Terre en 3D

← [Guide SatMe-PC](SatMe-PC-fr) · *Octobre 2026*

L'onglet **Orbites** (espace **Ciel**, touche **1**) : la Terre en 3D avec tes satellites qui tournent sur leur orbite, la même chose à plat sur une carte, un passage suivi en direct, et un **tableau** en plein écran pour la station ou un stand. Le même globe est aussi dans l'onglet **Suivi** (bouton **Globe**) et dans le [journal des passages](SatMe-PC-Carnet-et-Journal#la-vue-globe).

**Tout est calculé dans le navigateur, sans Internet** : les positions (SGP4) avec les éléments orbitaux de la station, la Terre, le relief, les villes et les monuments livrés avec SatMe-PC. Seules les photos des fiches viennent d'Internet, une fois (voir [Les fiches des satellites](#les-fiches-des-satellites)).

<p align="center"><img src="images/pc-orbites-globe.webp" width="100%" alt="L'onglet Orbites, Globe 3D en Dessin animé : l'ISS choisie, son nom marqué d'une étoile et un anneau autour, son orbite épaisse ; SO-50, JO-97, FO-29, RS-44 et AO-91 autour ; la station F4IOZ JN18FS, les villes, les montagnes, la nuit sur l'Asie"></p>

## La page

- **À gauche** : la liste **Satellites**. **Favoris** (d'origine : tes satellites ★) ou **Tous (filtre)** (taper un nom : ISS, RS-44, AO-…). Cocher pour afficher ; un clic sur un nom le **choisit** (le globe le suit, la vue Passage montre ses passages). Chaque ligne donne la distance, ou l'élévation et l'azimut quand le satellite est levé. **Suivre le satellite choisi** en fait le satellite de l'onglet Suivi (Doppler, rotor).
- **Sous la liste** : la **fiche** du satellite choisi (voir plus bas).
- **En haut** : la vue (**Globe 3D**, **Carte 2D**, **Passage**), **⛶ Tableau**, **📺 ISS en direct**, le rendu (six, voir plus bas), **Détails**, **Villes**, **Noms**, **Contacts**, **Monuments**, **Taille**, **Types ▾**, le curseur **Traces**.
- **À droite** : le temps. **⏸** (pause), la vitesse (**×1 réel** à ×1200), **Maintenant** (revenir à l'heure présente), l'heure montrée.
- **Toujours à l'heure présente** : en ouvrant l'onglet (ou le tableau), on est à **×1 réel** — jamais en pause, jamais sur un passage rejoué. Quitter la vue *Passage* pendant un rejeu ramène aussi à l'heure présente.
- **Sur le globe** : **glisser** pour le tourner, **molette** pour approcher ou reculer.

## Le globe 3D

Les satellites cochés tournent sur leur orbite, avec leur **empreinte** au sol (la zone d'où on les voit) et un trait vers la station quand ils sont levés. La station est marquée par ton indicatif et ton locator ; la nuit est dessinée.

**Le satellite choisi se distingue** : un anneau qui tourne autour, son nom marqué d'une **★**, une orbite épaisse, une empreinte plus visible. Les autres restent en retrait.

**Six rendus** : *Réaliste*, ***Dessin animé*** (d'origine), *Hologramme*, *Globe à points*, *Radar rétro*, *Carte ancienne*. Le choix est gardé dans ce navigateur.

<p align="center">
<img src="images/pc-orbites-realiste.webp" width="49%" alt="Le globe en rendu Réaliste : FO-29 levé, le trait vers la station, son empreinte sur l'Europe et l'Afrique, les villes">
<img src="images/pc-orbites-zoom.webp" width="49%" alt="Le dessin animé vu de près, Détails riches : les montagnes sur les Alpes, les Pyrénées et l'Atlas, les villes de France et d'Europe, l'ISS au-dessus de la Bretagne, les contacts IK0ZZZ et SV1AB avec leur indicatif"></p>

## Les fiches des satellites

Sous la liste, **Fiche · ISS** (le satellite choisi ; se replie sur son titre) : une **vraie photo** et de quoi raconter — pays, opérateur, lancement, mission, orbite, une anecdote —, ses fréquences radioamateur et le début de son article Wikipédia. Pour une vingtaine de satellites connus : ISS, station chinoise, SO-50, AO-91, AO-27, RS-44, AO-7, FO-29, QO-100, IO-117, NOAA 15/18/19, Meteor-M, Hubble, AO-73, PO-101, JO-97.

<p align="center"><img src="images/pc-orbites-fiche.webp" width="100%" alt="L'onglet Orbites à l'heure présente (×1 réel) : sous la liste, la fiche de l'ISS avec sa photo (NASA, domaine public, Wikimedia Commons), Station spatiale internationale, pays, opérateur, lancement ; la case Photo cochée ; en haut Monuments principaux, Taille normale, Types ▾ ; le globe en Dessin animé avec les monuments"></p>

- **La photo** vient de **Wikimedia Commons**, et seulement sous **licence libre** (domaine public, CC0, CC BY, CC BY-SA). Son **auteur** et sa **licence** sont écrits dessous.
- Elle est demandée **une fois** par SatMe-PC, puis **gardée** dans le dossier des données (`fiches-sat`).
- **Sans Internet**, ou sans photo libre : la fiche garde ses faits, avec un **dessin** de SatMe.
- Décocher **Photo** (en haut de la fiche) : plus rien n'est demandé.

La même fiche est un panneau du [tableau](#-tableau--le-plein-écran).

## Détails, villes, contacts, monuments

- **Détails** : *simples*, *normaux*, *riches*. Des **villes** sur le globe et la carte ; le **relief** de la Terre ombré et, sur le dessin animé, des **montagnes** posées sur les vrais sommets (relief ETOPO1 de la NOAA), des **bateaux** qui naviguent, et en *riches* des baleines, des forêts et des manchots. **Approcher avec la molette** pour les voir.
- **Villes** : *toutes*, seulement les *capitales*, ou *aucune*. **Noms** : le *nom* de la ville, le *drapeau* de son pays (capitales), ou *nom et drapeau*.
- **Contacts** : les contacts du carnet qui ont un locator, en *points*, en *points et indicatifs*, ou en *carrés locators* ; *aucun* d'origine.
- **Monuments** (près de 250, dessinés selon leur famille) : *aucun*, les *principaux* (une soixantaine, d'origine) ou *tous* (un à quelques-uns par pays). La tour Eiffel, la statue de la Liberté, les pyramides… ont leur propre dessin ; leur nom apparaît en approchant.
  - **Types ▾** : les familles à montrer — tours et phares, ponts, châteaux et palais, temples et églises, sites antiques, statues, merveilles naturelles, architecture moderne, bases spatiales et observatoires.
  - **Taille** : *petite*, *normale*, *grande*, *très grande* (lisibles de loin). Sur le globe comme sur la carte, gardée dans ce navigateur.
- **Traces** (un curseur) : les traces des satellites de **discrètes** (à gauche : un trait fin) à **très marquées** (à droite : plus épaisses, plus opaques, détourées — en sombre sur le dessin animé, le réaliste et la carte ancienne, en clair sur les rendus sombres). Pour les orbites du globe, la trace au sol vue du satellite, les traces de la carte 2D (devant toujours vive, derrière plus pâle), la trace du passage dans le ciel, le globe et la carte du [Sked](SatMe-PC-Passages-et-Agenda#sked--une-fenêtre-commune-sur-la-carte-ou-le-globe) (aussi dans ses **Réglages du globe**). Plus marquées qu'avant d'origine ; gardé dans ce navigateur, partagé avec le globe du Journal.

## La carte 2D

**Carte 2D** : les mêmes satellites à plat, leurs empreintes, la trace au sol passée et à venir, le jour et la nuit avec la **ligne grise** (aube et crépuscule), les monuments. Les mêmes rendus, détails et contacts.

<p align="center"><img src="images/pc-orbites-carte.webp" width="100%" alt="La Carte 2D : la Terre à plat en dessin animé, l'empreinte rouge de l'ISS sur l'océan Indien, les empreintes de SO-50 et de RS-44, la trace au sol en pointillés, la nuit sur l'Europe, l'Afrique et l'Asie"></p>

## Passage : en direct, ou rejoué en accéléré

**Passage** : sous la liste, les **passages des 36 prochaines heures** du satellite choisi (jour et heure, durée, de quelle direction à quelle direction, élévation max).

- **● En direct** (d'origine) : le passage **en cours** se suit en temps réel ; sinon, le **prochain**, avec son compte à rebours (« AOS dans 2 h 15 »). À la fin, le suivant arrive tout seul.
- **▶ Rejouer en accéléré** (ou un clic sur un autre passage de la liste) : le passage animé vite (×10, **×20** d'origine, ×40, ×80) ; **⟲ Depuis l'AOS** le reprend au début. **● En direct** ou **Maintenant** ramène à l'heure présente.
- Au milieu, en grand : le compte à rebours de l'**AOS**, « AOS ! », la **culmination**, l'élévation, puis « LOS · 73 ! ».
- En bas : le **ciel** de la station avec la trace, le **profil d'élévation** (AOS, TCA, LOS), et l'**azimut**, l'**élévation**, la **distance**, l'**altitude**, le **Doppler** et l'heure.
- Quatre **caméras** : *Poursuite* (derrière le satellite), *Depuis la station*, *Vue d'ensemble*, *Vue du satellite*. **Hauteur** (ou la molette) éloigne la caméra pour voir plus de Terre.

### Vue du satellite

La caméra *Vue du satellite* montre **la Terre vue d'en haut, à la verticale du satellite** :

- son **empreinte** (l'horizon radio : la zone qui peut l'entendre), ta station — et l'autre station d'un sked, les contacts du carnet s'ils sont affichés —, la limite **jour / nuit**, sa **trace au sol** (devant vive, derrière pâle, vers le haut de l'écran), les villes et monuments choisis ;
- à côté : l'**altitude**, le **rayon de l'empreinte**, **jour ou nuit** sous lui, et « ta station : dans l'empreinte » ou à combien de km du bord (avec son élévation) ;
- la caméra se recule juste assez pour montrer toute l'empreinte ; la **Hauteur** ou la molette la rapprochent, jusqu'au satellite lui-même. **Glisser** pour regarder ailleurs : elle revient seule après quelques secondes, ou au double-clic.

La même caméra est dans les **Réglages du globe** du [Sked](SatMe-PC-Passages-et-Agenda#sked--une-fenêtre-commune-sur-la-carte-ou-le-globe) et dans le globe du [Journal](SatMe-PC-Carnet-et-Journal#la-vue-globe). En *Vitrine*, le globe y passe 30 s toutes les 90 s.

## 📺 ISS en direct

**📺 ISS en direct** (barre du haut) : une fenêtre avec la **vidéo en direct de la Station spatiale internationale** (flux public de la NASA, via YouTube, son coupé ; **Internet nécessaire** — sans lui, un message clair, et le reste de l'onglet marche comme avant). Dessous, ce que SatMe calcule : au-dessus de quelle mer ou vers quel pays, latitude, longitude, altitude, vitesse, **jour ou nuit sous l'ISS** (nuit : image noire, c'est normal). Un écran bleu ou gris, ou une image figée, c'est la perte de signal côté NASA (entre deux satellites relais), pas SatMe.

- **🌍 Voir sur le globe** choisit l'ISS et passe en *Passage* › **Vue du satellite** : la vraie Terre et celle du globe côte à côte.
- La fenêtre se **déplace** (sa barre), s'**agrandit** (le coin), se **réduit** (▁ : la vidéo s'arrête) ; elle reste où on l'a laissée. Sur un téléphone, elle se cale en bas.
- **La source** : d'origine **automatique** — SatMe-PC cherche le direct du jour sur la chaîne de la NASA (au plus une fois par heure), sinon le direct de la chaîne, puis le dernier identifiant connu ; **↻ Autre source NASA** passe à la suivante. **⚙** : une autre source (lien YouTube *watch* / *live* / *youtu.be* / *embed*, le direct d'une chaîne, une vidéo .mp4) et **Rétablir la source NASA**.
- En [tableau](#-tableau--le-plein-écran) : **Informations ▾ › Vidéo de l'ISS en tuile dans un coin** (par thème, pratique en *Vitrine*).

<p align="center"><img src="images/pc-orbites-passage.webp" width="100%" alt="La vue Passage : l'ISS à 13° pendant le passage de 03:07, caméra Poursuite, son empreinte sur l'Europe ; à gauche les prochains passages, en bas le ciel, le profil d'élévation, Pause ×20, Depuis l'AOS, l'azimut, l'élévation, la distance et l'altitude"></p>

## ⛶ Tableau : le plein écran

**⛶ Tableau** (en haut) : le globe, ou la carte 2D, **en plein écran**, comme les horloges de station des radioamateurs. Le logo et le nom « SatMe » sont en haut à gauche (en bas à gauche en *Classique radioamateur*). **Échap** ou **✕ Quitter** pour sortir ; la barre s'efface quand la souris ne bouge plus.

**Thème** (en haut du tableau), chacun avec son globe ou sa carte :

- ***Dessin animé*** (d'origine) : le globe qui tourne doucement tout seul (12 s après le dernier geste), des panneaux ronds et colorés.
- ***Classique radioamateur*** : la carte à plat avec la ligne grise, le Soleil et la Lune ; une bande de panneaux serrés au-dessus, le bandeau sur sa propre ligne en dessous.
- ***Nuit (sobre)*** : sombre, en grands chiffres rouge doux, pour une pièce dans le noir.
- ***Rétro*** : la carte ancienne et des cartouches de parchemin.
- ***Pédagogique*** : pour débuter, les enfants ou une démonstration au club. Des **bulles** montrent *le satellite et son orbite*, *la zone qui peut l'entendre*, *la ligne jour/nuit*, *ta station* — **une à la fois** : chacune reste quelques secondes, s'efface, et la suivante vient. Une fiche change toutes les 15 s (AOS et LOS, l'inclinaison, l'altitude et la vitesse, l'effet Doppler…) ; un « **Le savais-tu ?** » toutes les 12 s.
- ***Vitrine (stand, forum)*** : voir plus bas.

**Informations ▾** choisit, par thème, les panneaux : l'**heure** UTC et locale ; la **station** avec les prochains **lever** et **coucher** du Soleil ; le **Soleil et la Lune** (hauteur, **phase** de la Lune) ; les **prochains passages** ; le **satellite choisi** (élévation, azimut, distance, altitude, Doppler) ; la **photo et la fiche** des satellites (jamais coupées : un coin trop plein est un peu réduit, la photo montrée entière, jamais recadrée, l'anecdote sous la photo ; la fiche ne s'efface qu'en dernier recours) ; la **vidéo de l'ISS** en tuile dans un coin ; la **météo spatiale** (Kp, flux, rayons X, vent solaire, aurore) ; le **bandeau** qui défile. On y règle aussi les monuments et leur taille, les photos, et en *Pédagogique* chaque explication. Le tableau s'ouvre à l'heure présente, ×1.

**Déplacer le globe** (tous les thèmes) : **Informations ▾ › Le globe › Le déplacer**, puis glisser le globe sur l'écran (sans cocher : **Maj + glisser**, ou **deux doigts**) ; la molette (ou l'écart des doigts) change sa taille ; double-clic ou **Remettre le globe à sa place**. Gardé par thème ; l'onglet Orbites ne change pas.

### Vitrine : le tableau d'un stand

Pour un **forum des associations**, une journée portes ouvertes, un stand de club : une affiche animée, rien à toucher. Le globe tourne seul, **à côté de l'encart** (au-dessus en écran vertical), où de **grandes cartes** se suivent toutes les 12 s :

- le **prochain passage au-dessus du stand** — « RS-44 passe au-dessus de nous à 15:29 (dans 12 min) » (une carte sur deux, quand un passage vient dans les 3 h) ; « venez écouter ! » seulement si **Réception sur le stand** est coché ;
- un **satellite à découvrir**, avec sa photo et une anecdote ;
- « **le radioamateur, c'est quoi ?** » en quatre phrases ;
- **venez nous voir** : le club, son indicatif, un message, et son **lien en QR code** ;
- un « Le savais-tu ? », la Terre en direct.

L'heure et le club en haut, le bandeau en bas. Le texte rapetisse pour tenir dans l'encart, jamais coupé. Toutes les 90 s, le globe passe 30 s en [vue du satellite](#vue-du-satellite). La barre et le curseur disparaissent après quelques secondes.

<p align="center"><img src="images/pc-orbites-vitrine.webp" width="100%" alt="Le tableau en thème Vitrine : en haut « Radio-club de l'Essonne · F6KXX » (un exemple) et l'heure ; une grande carte « Bientôt ici — RS-44 passe au-dessus de nous dans 17 min 53, jusqu'à 58° au-dessus de l'horizon · venez écouter ! » (avec « Réception sur le stand » coché ; capture d'une version précédente, où le globe était derrière l'encart) ; le globe en dessin animé derrière, le bandeau des prochains passages en bas"></p>

**La régler** :

1. **⛶ Tableau**, puis **Thème** › **Vitrine (stand, forum)**.
2. **Informations ▾** › **Vitrine : le club** : **Nom du club**, **Indicatif** (vide : celui de la station), **Lien** (site ou page : il devient le QR code), **Message**.
3. **Informations ▾** › **Vitrine : l'encart** : sa **Taille** (petite, moyenne, grande), son **Côté** (à gauche, à droite), et **Réception sur le stand** si un récepteur fait entendre les passages (les cartes invitent alors à venir écouter).
4. C'est tout : c'est gardé dans ce navigateur.

## Le globe de l'onglet Suivi

Dans **Suivi**, un bouton **Globe** à côté de *Ciel* et *Carte* : le satellite suivi, son orbite et son empreinte, les favoris autour. La liste en haut à droite change le rendu. Glisser pour tourner, molette pour approcher.

<p align="center"><img src="images/pc-suivi-globe.webp" width="100%" alt="L'onglet Suivi, le satellite suivi ISS montré sur le Globe en rendu Réaliste, à côté des boutons Ciel et Carte ; dessous, ses prochains passages"></p>
