🇬🇧 [English version](Extensions)

# Extensions : clé SDR, FT8/FT4, radiosondes

Au-delà des passages de satellites, SatMe embarque quelques récepteurs à lui. Ils s'ouvrent tous depuis le menu ⋮, sans rien à débloquer.

## Clé RTL-SDR

SatMe pilote directement une clé RTL-SDR branchée sur le port USB-C du téléphone, sans autre application : il corrige le Doppler en réception, sort le son au haut-parleur (ou au casque) et décode le SSTV.

Avec une antenne 137 MHz, elle décode aussi les **images météo de METEOR-M2-3 / M2-4** (à partir de la 20.82, en bêta) : voir [Images METEOR](Images-METEOR).

**Matériel** : une clé RTL2832U avec tuner R820T ou R820T2 (la plupart des clés RTL-SDR et DVB-T), un adaptateur OTG USB-C et une antenne correcte — une clé sans antenne n'entend rien.

1. Ouvre **Clé SDR** depuis le menu ⋮ (elle apparaît aussi sur la page d'un satellite dès qu'une clé est branchée).
2. Branche la clé et accepte l'autorisation USB.
3. Touche **Démarrer la réception** : SatMe se règle sur la fréquence de repos du satellite choisi (145,800 MHz, la SSTV de l'ISS, si aucun n'est choisi) et suit le Doppler une fois par seconde.

| Réglage | Ce qu'il fait |
|---|---|
| **Spectre et cascade** | Pose le doigt sur la cascade pour t'accorder ; glisse pour suivre |
| **Mode de réception** | FM étroite, BLU sup., BLU inf., AM |
| **Largeur de bande** · **Silencieux** | Auto ou à la main |
| **Suivi Doppler automatique** | Actif par défaut tant que le satellite est levé |
| **Gain du tuner** · **AGC numérique** | Le gain automatique convient le plus souvent ; sur un signal fort, un gain manuel vers 30 dB sonne plus propre |
| **Correction du quartz (ppm)** | Quelques dizaines de ppm sont normales sur une clé bon marché, soit plusieurs kilohertz en UHF |
| **Enregistrer un MP3** · **Décoder le SSTV** | Dans le même dossier que les enregistrements de passage ; les images vont sur la page [SSTV](Images-SSTV) |

La clé peut aussi être le **côté réception d'une station** dont le FT-817 ou l'IC-705 émet : voir [Pilotage CAT](Pilotage-CAT). Sur [QO-100](QO-100-fr), elle montre tout le transpondeur et se cale sur la balise.

## Décodage FT8 / FT4

**Décodage FT8 / FT4** (menu ⋮) écoute par l'entrée audio du téléphone — micro, ou son du poste — et liste les messages décodés à chaque tranche.

1. Règle la fréquence et le son du poste.
2. Touche **Écouter**. Les tranches sont calées sur l'heure UTC : ton horloge doit être juste à la seconde près.
3. Le premier résultat arrive à la fin de la tranche en cours. **Appels seuls** garde les CQ ; **Effacer** vide la liste.

Le code correcteur est actif, les signaux faibles passent aussi — et un message qui ne satisfait ni la parité ni le contrôle n'est jamais affiché : SatMe rate plutôt que d'inventer.

## Radiosondes (bêta)

Deux fois par jour, chaque station météo lâche un ballon qui monte à trente kilomètres puis redescend sous parachute. La sonde émet sa position sur la bande des 400 MHz : de quoi la suivre, et aller la ramasser.

- **Modèles** : Vaisala RS41, Meteomodem M10 et M20.
- **Bande** : 400,150 à 405,900 MHz, par pas de 10 kHz ; SatMe ne va jamais au-dessus (les balises de détresse commencent là).
- **Source du son** : la clé SDR (le mieux), une carte son USB sur la sortie discriminateur ou casque du récepteur, ou le micro devant le haut-parleur (en dépannage).
- **Stations les plus proches** et leurs heures de lâcher, **Accord automatique** (cherche le centre du signal à ±25 kHz), position, altitude, vitesses, satellites GPS.
- **Le vol** : points reçus, **Éclatement**, descente, **Impact estimé** et sa distance — extrapolation simple du dernier vecteur, sans modèle de vent : à vérifier en approchant.
- Les **journaux** de chaque vol sont gardés.

Éprouvé sur des signaux synthétiques, pas encore sur un vrai vol de ballon. Un signal de test radiosonde est dans les réglages.

## Astuces

- Un seul port USB-C : un hub OTG permet à la clé de le partager avec le câble CAT d'un poste.
- Avec la clé, rien à câbler pour le son : il est fabriqué dans le téléphone.

Voir aussi : [SSTV](Images-SSTV) · [Enregistrement audio](Enregistrement-audio) · [QO-100](QO-100-fr)
