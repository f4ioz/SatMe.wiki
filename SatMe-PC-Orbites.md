🇬🇧 [English version](SatMe-PC-Orbits)

# SatMe-PC — Orbites : la Terre en 3D

← [Guide SatMe-PC](SatMe-PC-fr) · *Octobre 2026*

L'onglet **Orbites** (espace **Ciel**, touche **1**) : la Terre en 3D avec tes satellites qui tournent sur leur orbite, la même chose à plat sur une carte, et un passage joué en accéléré. Le même globe est aussi dans l'onglet **Suivi** (bouton **Globe**) et dans le [journal des passages](SatMe-PC-Carnet-et-Journal#la-vue-globe).

**Tout est calculé dans le navigateur, sans Internet** : les positions (SGP4) avec les éléments orbitaux de la station, la Terre, le relief, les villes et les monuments livrés avec SatMe-PC.

<p align="center"><img src="images/pc-orbites-globe.webp" width="100%" alt="L'onglet Orbites, Globe 3D en Dessin animé : l'ISS choisie, son nom marqué d'une étoile et un anneau autour, son orbite épaisse ; SO-50, JO-97, FO-29, RS-44 et AO-91 autour ; la station F4IOZ JN18FS, les villes, les montagnes, la nuit sur l'Asie"></p>

## La page

- **À gauche** : la liste **Satellites**. **Favoris** (d'origine : tes satellites ★) ou **Tous (filtre)** (taper un nom : ISS, RS-44, AO-…). Cocher pour afficher ; un clic sur un nom le **choisit** (le globe le suit, la vue Passage montre ses passages). Chaque ligne donne la distance, ou l'élévation et l'azimut quand le satellite est levé. **Suivre le satellite choisi** en fait le satellite de l'onglet Suivi (Doppler, rotor).
- **En haut** : la vue (**Globe 3D**, **Carte 2D**, **Passage**), le rendu (six, voir plus bas), **Détails**, **Villes**, **Noms**, **Contacts**.
- **À droite** : le temps. **⏸** (pause), la vitesse (**×1 réel**, ×10, **×60** d'origine, ×300, ×1200), **Maintenant** (revenir à l'heure présente), l'heure montrée.
- **Sur le globe** : **glisser** pour le tourner, **molette** pour approcher ou reculer.

## Le globe 3D

Les satellites cochés tournent sur leur orbite, avec leur **empreinte** au sol (la zone d'où on les voit) et un trait vers la station quand ils sont levés. La station est marquée par ton indicatif et ton locator ; la nuit est dessinée.

**Le satellite choisi se distingue** : un anneau qui tourne autour, son nom marqué d'une **★**, une orbite épaisse, une empreinte plus visible. Les autres restent en retrait.

**Six rendus** : *Réaliste*, ***Dessin animé*** (d'origine), *Hologramme*, *Globe à points*, *Radar rétro*, *Carte ancienne*. Le choix est gardé dans ce navigateur.

<p align="center">
<img src="images/pc-orbites-realiste.webp" width="49%" alt="Le globe en rendu Réaliste : FO-29 levé, le trait vers la station, son empreinte sur l'Europe et l'Afrique, les villes">
<img src="images/pc-orbites-zoom.webp" width="49%" alt="Le dessin animé vu de près, Détails riches : les montagnes sur les Alpes, les Pyrénées et l'Atlas, les villes de France et d'Europe, l'ISS au-dessus de la Bretagne, les contacts IK0ZZZ et SV1AB avec leur indicatif"></p>

## Détails, villes, contacts

- **Détails** : *simples*, *normaux*, *riches*. Des **villes** sur le globe et la carte ; le **relief** de la Terre ombré et, sur le dessin animé, des **montagnes** posées sur les vrais sommets (relief ETOPO1 de la NOAA), des **monuments** (tour Eiffel, statue de la Liberté, pyramides, Big Ben, Taj Mahal, Fuji, les fusées de Kourou et de Baïkonour…), des **bateaux** qui naviguent, et en *riches* des baleines, des forêts et des manchots. **Approcher avec la molette** pour les voir.
- **Villes** : *toutes*, seulement les *capitales*, ou *aucune*. **Noms** : le *nom* de la ville, le *drapeau* de son pays (capitales), ou *nom et drapeau*.
- **Contacts** : les contacts du carnet qui ont un locator, en *points*, en *points et indicatifs*, ou en *carrés locators* ; *aucun* d'origine.

## La carte 2D

**Carte 2D** : les mêmes satellites à plat, leurs empreintes, la trace au sol passée et à venir, le jour et la nuit. Les mêmes rendus, détails et contacts.

<p align="center"><img src="images/pc-orbites-carte.webp" width="100%" alt="La Carte 2D : la Terre à plat en dessin animé, l'empreinte rouge de l'ISS sur l'océan Indien, les empreintes de SO-50 et de RS-44, la trace au sol en pointillés, la nuit sur l'Europe, l'Afrique et l'Asie"></p>

## Passage : un passage joué en accéléré

**Passage** : sous la liste, les **passages des 36 prochaines heures** du satellite choisi (jour et heure, durée, de quelle direction à quelle direction, élévation max). Un clic en choisit un.

- **▶ Jouer le passage** l'anime en accéléré (×10, **×20** d'origine, ×40, ×80) ; **⟲ Depuis l'AOS** le reprend au début.
- Au milieu, en grand : le compte à rebours de l'**AOS**, « AOS ! », la **culmination**, l'élévation, puis « LOS · 73 ! ».
- En bas : le **ciel** de la station avec la trace, le **profil d'élévation** (AOS, TCA, LOS), et l'**azimut**, l'**élévation**, la **distance**, l'**altitude**, le **Doppler** et l'heure.
- Trois **caméras** : *Poursuite* (derrière le satellite), *Depuis la station*, *Vue d'ensemble*. **Hauteur** (ou la molette) éloigne la caméra pour voir plus de Terre.

<p align="center"><img src="images/pc-orbites-passage.webp" width="100%" alt="La vue Passage : l'ISS à 13° pendant le passage de 03:07, caméra Poursuite, son empreinte sur l'Europe ; à gauche les prochains passages, en bas le ciel, le profil d'élévation, Pause ×20, Depuis l'AOS, l'azimut, l'élévation, la distance et l'altitude"></p>

## Le globe de l'onglet Suivi

Dans **Suivi**, un bouton **Globe** à côté de *Ciel* et *Carte* : le satellite suivi, son orbite et son empreinte, les favoris autour. La liste en haut à droite change le rendu. Glisser pour tourner, molette pour approcher.

<p align="center"><img src="images/pc-suivi-globe.webp" width="100%" alt="L'onglet Suivi, le satellite suivi ISS montré sur le Globe en rendu Réaliste, à côté des boutons Ciel et Carte ; dessous, ses prochains passages"></p>
