🇬🇧 [English version](Grid-squares-and-skeds)

# Locators, POTA et skeds

Où tu es en Maidenhead, quels locators sont à côté, quels parcs sont autour, et quand tu peux retrouver une autre station sur un satellite.

<p>
<img src="images/fr-29-locator.webp" width="270" alt="Page du locator"> <img src="images/fr-30-locator-map.webp" width="270" alt="Carte des locators">
</p>

*La page du locator · sa carte*

## La page du locator

Touche ton locator sous le titre de l'appli (ex. **JN18FT**).

- Ton locator en grand, tes coordonnées, et le découpage en **locators à 2, 4 et 6 caractères**.
- **Locators voisins — les 8, du plus proche** : direction, locator et distance jusqu'à sa limite. Marques : ★ jamais travaillé en satellite · ✓ déjà fait · ✓✓ confirmé (d'après ton carnet, le carnet en ligne ou LoTW).
- Une carte interactive : touche un point pour lire son locator ; pince et glisse pour te déplacer. Les locators déjà travaillés y sont peints.

Fonds de carte : dessin hors ligne (sans réseau), OpenStreetMap, Topo, Sombre, Satellite.

**Astuce** — chasse aux lignes de locators en portable : les distances disent à quelle distance est le locator suivant et, en mode GPS, elles te suivent en roulant.

## POTA — Parks on the Air

**Paramètres › POTA — Parks on the Air**

1. Touche ton continent pour télécharger le catalogue des parcs depuis pota.app.
2. Active **Afficher les parcs POTA proches du QTH** : les parcs proches s'affichent avec leur distance.
3. **Contours des parcs, d'avance** : récupère les limites autour de toi tant que tu as du réseau — sur place, il manque souvent.

Près d'un parc, SatMe le propose (*Je suis dans …*) ; il ne peut pas savoir si tu as franchi la limite : confirme seulement si tu y es.

## Skeds annoncés sur hams.at

Les rendez-vous et activations annoncés sur hams.at apparaissent sur les passages et les pages des satellites.

| Réglage (Paramètres › Skeds (hams.at)) | Effet |
|---|---|
| **Seulement les skeds réalisables** | garde ceux où le satellite est aussi visible depuis ton QTH |
| **Token API hams.at (optionnel)** | avec lui, hams.at calcule *tes* fenêtres visibles, l'élévation max et le MATCH % (token sur hams.at › réglages › API) |

## Sked mutuel

**⋮ › Sked mutuel** — pour un contact convenu avec une autre station.

1. Choisis un satellite.
2. Saisis le locator de l'autre station (4 ou 6 caractères, ex. `FN20`) et son élévation minimale.
3. **Calculer (48 h)** : SatMe liste les fenêtres où le satellite est visible des **deux** stations.
4. Fais défiler la fenêtre sur le double cadran polaire, puis **Partager le sked** pour envoyer une image à l'autre opérateur.

## Astuces

- Les locators annoncés avec le tien (photo QRV, carnet, ADIF) apparaissent en orange sur la carte.
- La photo QRV (📷 sur la page d'un passage) met ton locator et le satellite sur une image à partager avant une activation.
