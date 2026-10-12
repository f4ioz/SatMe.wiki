🇬🇧 [English version](Orbital-elements)

# Éléments orbitaux

Les passages, le Doppler et la visée ne valent que ce que valent les éléments orbitaux. Cette page explique d'où SatMe les tire, comment il choisit les bons et comment les garder frais.

<p>
<img src="images/fr-06-sources.webp" width="270" alt="Sources orbitales"> <img src="images/fr-07-sources-server.webp" width="270" alt="Serveur GP SatMe et cache">
</p>

*Paramètres › Sources orbitales · serveur GP SatMe, sources et cache*

## Les sources

**Paramètres › Sources orbitales** liste les sources que tu peux activer. Plusieurs peuvent l'être en même temps.

| Source | Ce qu'elle contient |
|---|---|
| **AMSAT GP (bulletin officiel)** | environ 90 satellites amateurs, choisis par AMSAT, avec leurs noms courts (AO-07, RS-44…). Activée par défaut. |
| Groupes **Celestrak** | Amateur, Stations (ISS), Visual, Météo, CubeSat |
| **SatNOGS DB** | environ 1 700 satellites suivis par SatNOGS |
| **Satellites d'images (SSTV, SSDV)** (à partir de la 20.83) | les satellites qui envoient des images, la plupart absents du bulletin AMSAT : LAPAN-A2, ASRTU-1, HADES-SA, Geoscan-2/4/5, 239Alferov, UmKA-1, UTMN2, SONATE-2… demandés un par un par leur numéro, au serveur GP SatMe ou à SatNOGS DB, sous leur nom usuel |

Avec AMSAT activé, SatMe lit aussi le bulletin TLE d'AMSAT en plus du bulletin JSON : il est parfois plus frais (l'ISS du jour quand le JSON avait plusieurs jours).

## Les éléments les plus frais pour maintenant

Quand plusieurs sources publient le même satellite, SatMe garde **les éléments les plus récents qui ne sont pas dans le futur**. Certaines sources publient des prévisions à l'avance (pour l'ISS, des segments toutes les six heures sur deux semaines) ; elles sont écartées tant que leur heure n'est pas venue, sinon l'ISS serait décalée de plusieurs minutes aujourd'hui.

Le satellite garde son **nom court AMSAT** quelle que soit la source (CelesTrak dit « OSCAR 7 », SatNOGS « ISS (ZARYA) ») : la liste reste lisible et le statut AMSAT correspond.

## Serveur GP SatMe

Par défaut, SatMe interroge d'abord le [serveur GP SatMe](Serveur-GP-SatMe) (`https://gp.f4ioz.fr`) : un seul serveur récupère AMSAT, CelesTrak et SatNOGS au plus toutes les deux heures pour tous les téléphones, au lieu que chacun les interroge.

| Réglage | Effet |
|---|---|
| **Adresse du serveur** | le serveur à interroger ; **Par défaut** remet celui de F4IOZ ; vide = interroger les sources directement |
| **Tester** | liste les groupes que le serveur détient |
| **Uniquement ce serveur** | ne jamais interroger AMSAT, CelesTrak ou SatNOGS directement ; si le serveur ne répond pas, les éléments déjà en mémoire restent |

Sans *Uniquement ce serveur*, SatMe revient aux sources elles-mêmes quand le serveur ne répond pas.

## Cache et rafraîchissement

| Réglage | Effet |
|---|---|
| **Cache des éléments orbitaux** (Toujours télécharger / 6 h / 12 h / 24 h / 48 h) | au démarrage, les éléments plus récents que cette durée sont réutilisés : lancement instantané, même hors ligne |
| Bouton **Rafraîchir** (accueil) | télécharge toujours des éléments frais |
| Rafraîchissement en arrière-plan | une fois par jour, par le même chemin (serveur d'abord) |
| Badge **⚠ N j** (page du passage) | les éléments de ce satellite ont N jours ; touche-le pour aller chercher les plus frais pour ce satellite seulement |

## Statut des satellites

**Source du statut** choisit le badge affiché sur les satellites :

- **SatNOGS seul** : l'état opérationnel (émetteurs actifs ou éteints) ;
- **AMSAT seul** : l'activité réelle signalée par les opérateurs sur amsat.org — le badge et le filtre **Actifs aujourd'hui** s'en servent ;
- **Les deux**.

Le statut AMSAT est rapproché par numéro NORAD : il fonctionne quelle que soit la source. Depuis la page du passage, tu peux aussi envoyer ton propre rapport à AMSAT (entendu / pas entendu).

## Astuces

- En portable sans réseau : mets le cache à 48 h et rafraîchis avant de partir.
- L'ISS te semble décalée ? Regarde le badge ⚠ sur sa page et touche-le.
