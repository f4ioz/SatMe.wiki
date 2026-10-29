🇬🇧 [English version](Privacy)

# Confidentialité

SatMe n'a ni compte, ni publicité, ni pistage. Tout se calcule sur le téléphone ; ce qui en sort, et vers où, est listé ici.

## Ce qui reste sur le téléphone

- Ta position et ton locator, les satellites suivis, les réglages.
- Les enregistrements de passage (MP3), les images SSTV, les trames APRS (gardées 7 jours), le carnet de contacts.
- Les mots de passe et clés API (QRZ.com, LoTW, Wavelog / Cloudlog, hams.at) : gardés sur le téléphone et envoyés seulement au service concerné.

## Ce que SatMe envoie, et à qui

| Vers | Quand | Quoi |
|---|---|---|
| **Serveur GP SatMe** (gp.f4ioz.fr par défaut) ou les sources (AMSAT, CelesTrak, SatNOGS) | Rafraîchissement des éléments orbitaux | La requête, avec l'en-tête `User-Agent: SatMe/<version> (Android <n>)`. **Ni indicatif, ni identifiant.** |
| SatNOGS, page de statut AMSAT, hams.at | Transpondeurs, état des satellites, skeds | Requêtes simples qui nomment SatMe dans le User-Agent, sans identifiant |
| Serveurs de tuiles (OpenStreetMap, Topo, Sombre) | Affichage d'une carte | Les tuiles affichées |
| **AMSAT** | Seulement quand tu envoies un rapport « entendu / pas entendu » | Ton indicatif, ton locator et le satellite, comme le demande le formulaire |
| **Ton** Wavelog / Cloudlog | Seulement si tu l'as réglé | Tes contacts, et SatMe comme radio |
| **Tes** comptes QRZ.com, LoTW, hams.at | Seulement si tu les as réglés | Des recherches avec tes propres identifiants |
| Ton propre réseau | Seulement quand tu t'en sers | Le poste de commande sur PC et la démonstration en direct sont servis par le téléphone sur ton réseau local |

Sur les ondes, l'APRS émet ton indicatif et ta position (exacte, ou décalée de moins de 500 m avec **Position approximative**) : c'est le principe de l'APRS.

## Ce que voit le serveur GP SatMe

Comme tout serveur web, il voit l'**adresse** d'où vient une requête et son `User-Agent` (versions de SatMe et d'Android).

- Les adresses des clients sont gardées **7 jours** (par défaut), puis effacées. Le serveur en déduit le **pays** (base gratuite DB-IP).
- Pour compter les SatMe qui l'utilisent, il distingue les téléphones **dans la journée seulement**, par une empreinte salée d'un secret tiré chaque jour et effacé le lendemain : impossible de relier deux jours ou de retrouver une adresse. Seuls les totaux sont gardés (par jour, version de SatMe, version d'Android, pays).

Pour s'en passer complètement, vide son adresse dans **Paramètres › Sources orbitales** : SatMe interroge alors les sources directement. Voir [Serveur GP SatMe](Serveur-GP-SatMe).

## Autorisations

| Autorisation | Pourquoi |
|---|---|
| Position | Les passages au-dessus de ta position, ton locator |
| Micro | L'enregistrement d'un passage (MP3, décodage SSTV et APRS) |
| Notifications | Alertes de passage, enregistrement en cours, fêtes APRS |
| Appareils USB | Poste (CAT), rotor, poste KISS, clé SDR, demandé au branchement |
| Bluetooth | Son en Bluetooth mains libres et boussole externe |

La politique complète : [privacy-policy.html](https://github.com/f4ioz/SatMe/blob/main/docs/privacy-policy.html).
