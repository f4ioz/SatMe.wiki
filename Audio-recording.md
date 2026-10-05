🇫🇷 [Version française](Enregistrement-audio)

# Audio recording

SatMe records every pass to MP3, with the screen off, and decodes SSTV and APRS in that audio as it comes. This page explains how to get the radio's sound into the phone and what the recorder does.

## Start and stop

1. Tap the red **●** in the top bar (home screen or a satellite's page).
2. The recording runs as a foreground service: a notification stays while it records, and it keeps going with the screen off.
3. It stops by itself **5 seconds after LOS** of the selected satellite's pass in progress (or next pass), or when you tap the button again.

Without a satellite selected, the recording runs until you stop it.

## Audio source

Choose it in the **Recording** section of the settings, or straight on the [SSTV](SSTV) page.

| Source | Quality | Wiring |
|---|---|---|
| **Phone microphone** | 44.1 kHz / 128 kbps, but the room takes part | None: phone in front of the radio loudspeaker |
| **Bluetooth (HFP)** | Mono 16 kHz / 64 kbps: fine for voice, just enough for SSTV | A car kit or HFP module, radio headphone output into its microphone input |
| **USB sound card** | 44.1 kHz / 128 kbps, no room noise | USB audio interface with a line input on the USB-C adapter |

The IC-9700 carries its own sound card on its USB socket: choose **USB sound card** and the audio comes down the CAT cable.

### 1 · The built-in microphone
Nothing to wire: put the phone in front of the radio loudspeaker. It works, and it is the right way to start, but a door slamming during an SSTV picture shows up in it. Keep it for trials.

### 2 · Bluetooth hands-free
A car kit or an HFP module appears to the phone as a wireless microphone. Feed the radio headphone output into the module microphone input, through a 4.7 kΩ series resistor and a 1 µF capacitor if the module expects an electret. The module must be paired in **hands-free (HFP)** profile; an A2DP-only transmitter will not work. If the link fails, SatMe falls back to the microphone.

### 3 · A USB sound card
The clean answer. A USB audio interface with a line input (a Behringer UCA202, for instance) plugs into the phone's USB-C adapter and shows up as a 44.1 kHz microphone. Connect its line input to the radio headphone or auxiliary socket (RCA to 3.5 mm lead). Wire the signal to **both** L and R inputs: the recording is mono and Android averages the two channels.

### Level
Always start low and come up. The decoders do not care about volume as long as it does not clip. The level bar should live around two thirds, never against the stop.

### Raw audio
**Raw audio (unprocessed)** turns off the phone's automatic gain control and noise suppression: the rig has already done that job. Recommended for SSTV and APRS. Some phones do not support it.

## What a recording contains

- **Spoken header**: the phone's speech synthesis reads the satellite, the date and UTC time and the locator before the pass audio. Nothing of the AOS is lost: the microphone already records during the header.
- **QSO markers**: each contact logged during the recording drops a marker. A text file next to the MP3 lists each one with its position in the audio (mm:ss) and its UTC time.
- **Live decoding**: SSTV pictures and APRS frames are decoded from the audio as it is recorded ([SSTV](SSTV), [APRS](APRS)).

## Record every pass under CAT

**Settings › Recording / SSTV & NOAA › Record every pass under CAT** (off by default): while the rig is under CAT (IC-9700…), every pass of the satellite chosen is recorded by itself, from 5 s before AOS to 5 s after LOS, screen off included — with SSTV / NOAA decoding when on.

- The audio input is listened to for 2 s when arming: the level is shown; a missing sound card means not armed, a silent input a warning (squelch closed, the rig's USB level at 0).
- It follows the rig being connected and the satellite chosen; picking a satellite during its pass records the rest of it.
- Automatic SSTV, when armed, keeps the recorder. This recording does not pass for automatic SSTV: no warning on changing satellite, the transmitter left alone, its notification reads "every pass recorded (CAT)".
- Best with **Rig sound card** as the audio source.

## Room taken (from 20.79)

**Settings › Recording / SSTV & NOAA › Room taken on the phone**: what the recordings and the SSTV pictures (with their videos and sounds) take. Recordings older than 30 days that serve no pass of the [journal](Pass-journal) and no SSTV picture, and are not being written, are offered for deletion — their list is shown before confirming. The pictures and the journal stay as they are.

## Where the files go

- In the app's own folder, listed in the recording settings: play, share, delete, with their QSO markers.
- **Export folder**: pick a folder (e.g. Music/SatMe) and every finished recording is copied there (MP3 + markers), reachable by your other apps. SSTV pictures are copied there too.

## What about the SDR dongle?

With an RTL-SDR dongle there is nothing to wire: the sound is made inside the phone, at exactly the rate the decoders want, and Doppler is tracked automatically. See [Extensions](Extensions).

See also: [SSTV](SSTV) · [APRS](APRS) · [Logbook](Logbook)
