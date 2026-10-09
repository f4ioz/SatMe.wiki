🇫🇷 [Version française](Images-METEOR)

# METEOR pictures (LRPT)

*From 20.82, in beta.* SatMe decodes the pictures the Russian weather satellites **METEOR-M2-3** and **METEOR-M2-4** send on 137.9 MHz (sometimes 137.1 MHz), straight from an **RTL-SDR dongle** plugged into the phone: a colour picture by day and an infrared one, a strip about 2,800 km wide along the pass.

<p>
<img src="images/en-64-meteor-direct.webp" width="270" alt="Reception under way">
<img src="images/en-65-meteor-fin.webp" width="270" alt="Pass decoded">
<img src="images/en-66-meteor-galerie.webp" width="270" alt="Pictures received">
</p>

*Reception under way, with its preview · the pass decoded · the pictures received.*

<p><img src="images/meteor-67-passage.webp" width="540" alt="A whole METEOR-M2-4 pass, colour and infrared"></p>

*A whole METEOR-M2-4 pass (5 March 2026, Alaska and the Bering Sea), decoded by SatMe: colour on the left, infrared on the right.*

> **Beta.** Decoding is checked against the recording of a real METEOR-M2-4 pass (6,076 frames, 8 lost, the whole pass in pictures; two minutes of signal decoded in 14 s on a phone). It has not yet been tried live. The page says so too.

## What you need

- An **RTL-SDR dongle** (RTL2832U) on the phone, through a USB-OTG adapter — see [Extensions](Extensions).
- A **137 MHz antenna**: QFH, turnstile, V-dipole… The signal is 120 kHz wide and digital: a radio's audio output will not do.
- The satellite **METEOR-M2-3** or **M2-4** in your list (**Settings › Satellites**). The old METEOR-M2 (2014) and M2-2 send nothing any more: SatMe leaves them out.

## Live

1. Open the page of METEOR-M2-3 or M2-4 and **start the SDR dongle**, a little before AOS.
2. SatMe tunes the LRPT channel (137.900 MHz, or the 137 MHz transmitter chosen) and follows the Doppler. Sound, MP3 recording and SSTV decoding stay off: there is nothing to hear.
3. A strip on the satellite's page shows where the decoding stands; one tap opens the **METEOR pictures** page (also in the **⋮** menu).
4. When the dongle stops, the pictures are written: **colour** (channels 2-2-1: land green-brown, sea dark blue, snow and clouds white) and **infrared** (day and night). North is up: a pass going north is turned half round. **Save now** writes them mid-pass.

On the page: whether the decoder is **locked**, the lines and frames received, the symbol quality in dB (above about 6 dB the frames come through), the carrier offset found, the channels seen. If the phone falls behind, the blocks dropped are counted and show as a black band.

## Automatic

**Start by itself on every pass**: a minute before each METEOR-M2-3 or M2-4 pass, the dongle starts on the satellite; it stops 30 s after LOS and the pictures are written. The page shows the next pass.

- The dongle must be plugged in and **SatMe open**, as for any SDR reception.
- A reception started by hand is never interrupted.

## Decoding a recording

**Pick a file**: a WAV file of the raw signal — I/Q on two channels, 32-bit float, 16 or 8 bits, 150 to 3,000 kS/s. It is read where it lies, not copied (a pass is about 1 GB). The date in the file name (`20260305_0021`, `2026-03-05`…) becomes the picture's date. A recording from elsewhere gets neither your locator nor your callsign.

## The pictures

They are in the gallery of the METEOR page: share, save, delete. Like SSTV and NOAA pictures, they are also copied to the export folder chosen for the recordings, when there is one.

- A scan missing in one channel only is filled from its neighbours; longer gaps stay black.
- In colour, a place where one of the two channels is missing stays black rather than taking a false colour.

## Under the hood

LRPT is offset QPSK at 72,000 symbols per second, with a convolutional code, Reed-Solomon and CCSDS packets; the imager's lines arrive as 8 × 8 blocks compressed much like a JPEG. SatMe decodes all of it on the phone, in its own code: no server, no network.
