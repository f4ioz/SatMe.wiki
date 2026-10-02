🇬🇧 [English version](SatMe-GP-server)

# Serveur GP SatMe

Un relais d'éléments orbitaux (GP / OMM JSON). Au lieu que chaque téléphone interroge AMSAT, CelesTrak et SatNOGS, le serveur récupère chaque groupe au plus une fois toutes les deux heures, vérifie les fichiers, et sert tous les téléphones depuis sa copie. Les sites d'origine sont ménagés, et une panne chez eux ne laisse plus les téléphones sans éléments.

Par défaut, SatMe passe par le serveur de F4IOZ, **https://gp.f4ioz.fr**.

<p>
<img src="images/fr-06-sources.webp" width="270" alt="Carte Serveur GP SatMe">
<img src="images/fr-07-sources-server.webp" width="270" alt="Uniquement ce serveur">
</p>

*Paramètres › Sources orbitales : adresse du serveur, Tester, et « Uniquement ce serveur ».*

## Réglages dans SatMe

**Paramètres › Sources orbitales › Serveur GP SatMe** :

| Réglage | Effet |
|---|---|
| **Adresse du serveur** | `https://gp.f4ioz.fr` par défaut. Vide : SatMe interroge les sources directement. |
| **Tester** | Liste les groupes du serveur et le nombre de satellites de chacun. |
| **Uniquement ce serveur** | Ne jamais interroger AMSAT, CelesTrak ou SatNOGS directement. Si le serveur ne répond pas, les éléments déjà en mémoire restent. |

Sans « Uniquement ce serveur », chaque source activée est demandée d'abord au serveur, puis à sa propre adresse s'il ne répond pas. Un satellite rafraîchi seul est demandé par son numéro NORAD de la même façon.

## Ce qu'il relaie

| Groupe | Contenu |
|---|---|
| `amsat` | Le bulletin AMSAT (JSON), avec les noms AMSAT comme AO-07 |
| `amsat_tle` | Le bulletin TLE d'AMSAT, parfois plus frais que le JSON |
| `amateur`, `stations`, `visual`, `weather`, `cubesat` | Groupes CelesTrak |
| `satnogs` | Tous les satellites suivis par SatNOGS DB (environ 1 700) |
| `supgp_iss` | Éléments supplémentaires de CelesTrak pour l'ISS, calculés d'après les éphémérides de l'opérateur |

Interrogé par numéro, le serveur répond avec les **éléments du moment** : les plus récents parmi ceux qui ne sont pas datés dans le futur. Le SupGP de CelesTrak donne l'ISS en segments de six heures qui vont jusqu'à deux semaines ; c'est le segment du moment qui est servi, pas la dernière prévision. SatMe applique la même règle de son côté. Voir [Éléments orbitaux](Elements-orbitaux).

## Héberger le tien

Le serveur est un logiciel libre : **[github.com/f4ioz/SatMe-serveur](https://github.com/f4ioz/SatMe-serveur)**. Python 3, sur Debian 12, Ubuntu ou Raspberry Pi OS, ou dans un conteneur Proxmox créé par un script interactif lancé sur l'hôte. Il a une page d'administration (sources, garde-fou contre les robots, connexions par pays).

Mets ensuite son adresse dans **Paramètres › Sources orbitales › Serveur GP SatMe › Adresse du serveur**, et touche **Tester**.

## Astuces

- Si CelesTrak refuse l'adresse de ta maison (403), le serveur GP évite le problème : les téléphones n'interrogent plus CelesTrak eux-mêmes.
- Ce que le serveur voit et garde est décrit dans [Confidentialité](Confidentialite).
