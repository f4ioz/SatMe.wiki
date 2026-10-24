🇫🇷 [Version française](SatMe-PC-QO-100-fr)

# SatMe-PC — the QO-100 cockpit

← [SatMe-PC guide](SatMe-PC) · *October 2026*

QO-100's narrow band transponder on one screen: the receiver, the decoder and the log entry side by side, the transponder's waterfall below. The wide band (DATV) has its own page: [DATV](SatMe-PC-DATV). See also [QO-100](QO-100) for the phone.

**Where**: workspace **QO-100** (key **2**).

<p align="center"><img src="images/pc-qo100-cockpit.webp" width="100%" alt="QO-100 cockpit, receiver stopped: the four steps, the receiver and its tuning, the decoder, the log entry, the band plan and its segments over the waterfall, the automatic beacon calibration"></p>

## In four steps

1. **▶ Démarrer la réception QO-100** (start QO-100 reception): one click starts the receiver (RTL-SDR dongle, ADALM-PLUTO, bladeRF, or a SatMe-Node's SDR — behind the LNB or a converter; the list beside it chooses which), puts it on QO-100 and sends its sound to the decoders and the log. **■ Arrêter** (stop) stops it. If DATV holds that receiver: **■ Arrêter la DATV, puis QO-100** (stop DATV, then QO-100).
2. **Click a signal** in the waterfall: SatMe tunes to it in its mode (SSB, CW, FT8, SSTV, PSK31, RTTY) and opens the right decoder below.
3. **Log the contact** on the right: the satellite QO-100, the frequencies and the mode are already there.
4. The **middle beacon** is the reference: if the offset is large, tick *Calage automatique* (automatic calibration; **Calage** sub-tab).

**Comment ça marche** (how it works; a box, **Compris ✕**, got it, puts it away; **? Aide**, help, opens it again) recalls these steps. **Schéma** (diagram) shows over the tab the chain in use, drawn by the [Montage](SatMe-PC-Montage).

## The receiver

- **Descente (ciel)** (downlink, sky), **Montée** (uplink), **Niveau** (level), **Mode** (SSB, CW, FT8, FT4, SSTV, PSK31, RTTY).
- Tuning: **−1 k**, **−100**, **+100**, **+1 k**, **Balise médiane** (middle beacon), **Centre**, *Aller à* (go to; sky MHz) then **Aller**; on the keyboard **← →** 100 Hz, **↑ ↓** 1 kHz; the USB knob.
- **Haut-parleur du PC** (the PC's speaker), **🔈 Écouter ici** (in this browser), **Volume**, **Silencieux** (squelch), **CAG** (AGC).
- **Resuming after a stop**: a banner « 📡 Tu recevais QO-100 quand SatMe s'est arrêté » (you were receiving QO-100 when SatMe stopped) offers **Reprendre QO-100** (resume QO-100) or **Non merci** (no thanks); *Réglages › Satellites › QO-100 au démarrage* (QO-100 at start-up) does it by itself. Reception only.

## The transponder waterfall

**Transpondeur à bande étroite** (narrow band transponder) card: **Affichage** (display: palette, contrast, brightness, memory flags), **Mémoires** (memories), **Mesures** (measurements; see [SDR](SatMe-PC-SDR#measurements)), **Largeur** (width; 500 to 20 kHz).

- **Signal classifier**: each signal named on the waterfall (SSB, CW, FT8, FT4, PSK31, RTTY, SSTV, carrier, beacons, wide digital, unknown), coloured by class with its confidence. It runs only while the page looks at it.
- **Band plan** (AMSAT-DL's) on the ruler, each segment's rule on hover. **Emergency frequency** (10 489.858 – 10 489.865): red outline and banner; SatMe never sends the uplink there to the rig by itself — only when tuned by hand.
- **⚠ LEILA**: when the ground station's siren is heard (the station listened to is transmitting louder than the beacons), a red warning for 10 s.
- **Bande large DATV — station sol, par Internet** (DATV wide band — ground station, over the internet; box under the waterfall, unticked by default): the wide band under the narrow transponder; a click on a signal there tunes the DATV receiver to it.

## The decoder

Under the receiver, **Décodeur**: **Auto** (that of the signal clicked), **Phonie** (voice), **CW**, **FT8 / FT4** (**▶ Décoder**, *Onglet FT8 complet ›*, full FT8 tab), **SSTV** (*Caler maintenant*, *Onglet SSTV ›*), **PSK31 / RTTY**, **Multiples**.

- **PSK31 / RTTY**: *Décoder*, the mode, the audio frequency (auto), for RTTY 45.45 / 50 / 75 Bd, 170 / 425 / 850 Hz, *inversé* (reverse), the squelch; **⧉** copy, **⤓** save, **✕** clear. Time-stamped lines, your callsign in pink, the others one click away for the log entry.
- **Multiple decoders** (**Multiples** button, off by default): up to **4 channels** taken from what the receiver sees, each with its decoder (FT8, FT4, CW, SSTV, voice, BPSK beacon, or plain listening; one SSTV, one voice and one beacon at most). Presets « FT8 + CW + phonie » and « FT8 + FT4 »; **right-click** (or Shift + click) on a waterfall signal: « Ajouter un décodeur ici » (add a decoder here). The sound stays the main tuning's, except the channel ticked 🔈; a click on a channel's frequency tunes the main receiver there.

<p align="center"><img src="images/pc-qo100-multiples.png" width="49%" alt="QO-100 cockpit: the Multiple decoders menu, up to four channels, the FT8 + CW + voice and FT8 + FT4 presets"></p>

## The sub-tabs

**Calage** · **Qualité** · **Balise** · **Mémoires** · **Poste & chaîne** · **Pointage**, on the right under the log entry (and the *Émission IC-9700* panel when the rig is one).

- **Calage** (calibration): **Caler sur la mesure** (calibrate on the measurement); **Calage automatique** (the middle beacon measured every 5 s, the LNB's drift followed by small steps, never on a weak measurement); **Verrouillage sur la balise** (beacon lock; off by default, see below); the *Écart mémorisé* (stored offset); *À la main* (by hand): type where the beacon really falls (sky MHz), **Appliquer** (apply) or **Remettre à zéro** (reset).
- **Qualité** (quality): beacon over noise, offset, the LNB's error and drift over the hour, noise floor; **Stations entendues** (stations heard; a click: tune to it).
- **Balise** (beacon): the middle beacon's telemetry (400 bit/s BPSK, 256-byte coded frames in the manner of AO-40, 512-byte uncoded blocks). **Décoder la balise** (decode the beacon) puts a *Multiple decoders* channel on it, **Retirer le canal** (remove the channel), **Essai** (test; a made-up signal), *octets bruts* (raw bytes). Frames are kept in `telemesure/`.
- **Mémoires**: the frequencies memorised here (« QO-100 » tag), *Nom* (name) then **Mémoriser ici** (memorise here), **Oublier** (forget).
- **Poste & chaîne** (rig & chain): **Appliquer au poste** (apply to the rig; the CAT rig follows the cockpit, the followed satellite's Doppler is paused and the log records on QO-100) and **Appliquer à la clé SDR** (apply to the SDR dongle); the **Transpondeur** and *Balayer tout QO-100* (scan all of QO-100; listening); the **Chaîne de station** (station chain; one or more, *Nouvelle chaîne…*, new chain, then **Ajouter**, add), the converters' **OL descente** and **OL montée** (downlink and uplink LO); *Mesurer un oscillateur* (measure an oscillator: a WebSDR reference and your rig on the same signal).
- **Pointage** (pointing): initial setup, dish pointing and the Sun.

<p align="center"><img src="images/pc-qo100-calage.webp" width="40%" alt="QO-100 cockpit, Calage sub-tab: automatic calibration and beacon lock ticked, « balise cherchée » while the receiver is not running, the stored offset"></p>

## A drifting LNB

An LNB without an external reference moves with temperature: a few hertz per second after power-up or in the sun, sometimes jumps of ±25 Hz within a second. FT8's tones are 6.25 Hz apart: such an LNB is enough to decode nothing. SatMe-PC does three things, all receive-only:

- **Calibration that follows**: when *Calage automatique* sees a real drift (over 1 Hz/s), the beacon is measured every second and the error taken from the straight line through the last 30 seconds. While FT8 or FT4 decode, steps fall only in the last second of the slot.
- **Verrouillage sur la balise** (*Calage* sub-tab, off by default): the middle beacon followed by a phase loop in the raw I/Q stream; its jumps are taken out of the whole transponder, smoothly; correction bounded to ±250 Hz, which lets go for 30 s if it gets too restless. Status: *balise cherchée* (searching for the beacon), or *tient · N Hz rms ôtés* (holding, N Hz rms removed).
- **FT8 tolerating drift**: a slot's shared drift (up to ±15 Hz/s) is found from the syncs, then taken out before a second reading.

This **mitigates** the problem without solving it: **the real answer is an LNB held by a reference** — for example a Twin LNB whose PLL takes an external 25 MHz, given by a Leo Bodnar GPSDO; one output to the MiniTiouner (which powers the LNB with 18 V), the other to the bladeRF through a DC-blocking injector. The [Montage](SatMe-PC-Montage) can draw this plan.

## Transmitting on QO-100

- **In SSB / CW with the IC-9700** and its converters: *Poste & chaîne* › **Appliquer au poste**, then the **Émission IC-9700** panel (held PTT, the page's microphone): see [The IC-9700 transmitting](SatMe-PC-Settings#the-ic-9700-transmitting).
- **In SSTV** (USB, digital or mixed segments) with a Pluto or a bladeRF: [SSTV › Transmitting a picture](SatMe-PC-SSTV#transmitting-a-picture).
- **In DATV** (wide band): [DATV: transmission](SatMe-PC-DATV#transmission).
