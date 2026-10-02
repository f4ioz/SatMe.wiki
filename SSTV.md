🇫🇷 [Version française](Images-SSTV)

# SSTV

SatMe decodes SSTV pictures straight from the pass audio: as soon as a recording runs, the decoder watches for the header and builds the picture line by line. It can also record and decode every ISS pass on its own.

<p>
<img src="images/en-16-sstv.webp" width="270" alt="Live reception">
<img src="images/en-17-sstv-auto.webp" width="270" alt="Automatic SSTV">
<img src="images/en-18-sstv-gallery.webp" width="270" alt="Received pictures">
</p>

*Live reception · automatic SSTV · received pictures.*

## Modes

Robot 36/72, Martin M1/M2, Scottie S1/S2/DX and PD 50/90/120/160/180/240/290 — the ISS uses PD 120 and PD 180.

## Live reception

1. Open **SSTV** from the ⋮ menu.
2. Choose the **Audio source**: **Phone microphone**, **Bluetooth** or **Rig sound card** (see [Audio recording](Audio-recording)).
3. Tap **Listen and decode**. It starts a recording with SSTV decoding — the same as ● on a satellite's page.
4. The picture appears line by line and is saved as a PNG named after the satellite, UTC time and mode. A picture cut short by the end of the pass is kept, marked "partial".

Options:

- **Auto (VIS)**: the mode is read from the header. Picking a mode by hand means no header is expected any more; **Lock now** locks the frame onto the next sync pulse.
- **Continuous decoding**: starts a picture on its sync pulses, even without a header.

## Automatic SSTV

One switch, and SatMe takes care of an SSTV event for you — on the ISS, or on any of your favourite satellites (RS40, a cubesat sending pictures…).

1. Choose the **Audio source** first (it is fixed when you tick; untick and tick again to change it).
2. **Satellite (among favourites)**: the ISS comes first; add a satellite to your favourites to see it here.
3. **Transmitter**: those marked SSTV come first, with 🖼. When none is marked SSTV (often the case for an occasional event), pick the one of the announced downlink.
4. Under **Stop after the pass of**, pick the last pass to record (time and maximum elevation).
5. Tick **Automatic SSTV**.

Then SatMe:

- selects that satellite and transmitter, keeping the one you were using;
- turns recording and SSTV decoding on;
- starts recording **10 s before AOS** and stops **5 s after LOS**, pass after pass, until the chosen pass;
- keeps a notification between passes ("Next pass … · n to record") — that is what lets it record with the screen off;
- gives the satellite its previous transmitter back when you untick, or after the last pass.

There is no need to tap **Listen and decode**. Picking another satellite while it is armed brings up a warning: keep it on, or stop it. If CAT drives the rig, the rig then follows the satellite you picked, not the one armed for SSTV.

Tapping stop during an automatic pass ends that pass only; the next ones stay planned.

## Re-decode a recording

**Pick a recording** runs an MP3 back through the decoder — even one made before SSTV support existed. **Import a file…** adds a WAV or MP3 from elsewhere, for instance the recording on the rig's SD card (IC-9700…) read with a USB card reader; its pictures are labelled IMPORT.

## Received pictures

All pictures, newest first, filtered by satellite. Each one can be shared, saved to the gallery or deleted. When an export folder is set for recordings, the PNGs are copied there too.

## With the SDR dongle

An RTL-SDR dongle on the phone receives the ISS directly, tracks the Doppler and decodes SSTV live — no radio needed. See [Extensions](Extensions).

## Tips

- Clean, unprocessed audio decodes best: USB sound card or headphone jack, **Raw audio** on.
- Neither clipping nor too low: aim for two thirds on the level bar.
- Keep the frequency steady: SSTV is sensitive to drift. With CAT, Doppler is followed for you.
- An SSTV test card, with simulated fading, is in the settings to check the chain end to end.

See also: [Audio recording](Audio-recording) · [Passes and tracking](Passes-and-tracking) · [Rig control (CAT)](Rig-control-CAT)
