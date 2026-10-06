🇫🇷 [Version française](Journal-des-passages)

# Pass journal

**⋮ › Pass journal**: every pass you followed, kept on the phone — and what came of it. Replay it with its sound, on the sky or on the map, and share it as a picture, a video or a GIF.

<p>
<img src="images/en-40-journal-list.webp" width="270" alt="The passes kept">
<img src="images/en-41-journal-sky.webp" width="270" alt="A pass on the sky, an SSTV picture arriving">
<img src="images/en-42-journal-map.webp" width="270" alt="The same pass on the map, RS0ISS heard">
</p>

*The passes kept · the sky during the replay, an SSTV picture arriving · the map with the footprint and the RS0ISS card (ISS, 3 October).*

From 20.79 the page is organised by theme, behind icons: **Passes**, **Summary**, **Find** (past passes, pass file, notification). A pass too: the sky or map and the replay stay on top, then **Moments** (contacts, pictures, APRS frames, bookmarks), **Replay** (accelerated replay, what shows), **Summary**, **Share** (exports, pass file, delete).

## What is kept

A pass is kept when a satellite is followed (its page open) for at least a minute above the horizon:

- the trajectory really followed, a point every 5 s;
- the rig's frequencies as read over CAT, and where the antennas really pointed;
- the recordings made during the pass, the station profile and the last station test.

Found at their time and drawn on the pass: the **contacts** of the log, the **SSTV pictures**, the **APRS frames** (those relayed by the ISS in yellow). Kept on the phone only, the 500 most recent passes.

### Kept by itself (from 20.79)

A pass is also kept when the recorder runs while the satellite's page is not open, screen off included. The list and the card say who started it:

- **automatic SSTV**: the recorder armed for the ISS; the transmitter is the one automatic SSTV tuned;
- **every pass under CAT**: the [Audio recording](Audio-recording#record-every-pass-under-cat) option; the transmitter is the one chosen when it armed;
- **recording in the background**: a recording started by hand, then the page left.

Opening or leaving the page mid-pass still makes one entry. At its end a quiet notification (no sound) says so: time, max elevation, sound, SSTV pictures, contacts, APRS. Tapping it opens that pass in the journal. It is turned off in the journal's **Find** tab ("Tell me when a pass is kept by itself").

<p><img src="images/en-46-journal-auto.webp" width="270" alt="A pass kept by itself"></p>

### Bookmarks (from 20.79)

During a pass, the purple **flag ⚑** — on the pass line, next to the calendar, and at the top of the [contact entry](Logbook) — marks the moment: a callsign heard but not logged, an odd signal. Nothing is written to the log; a word confirms the time. The bookmark is a purple point on the sky and the map, listed in **Moments** (jump to it, remove it with ✕), the accelerated replay slows down around it as for a contact, and it travels in the pass file.

After the pass, a bookmark's **pencil** lets you write what was heard ("EA4… calling CQ"): the note shows next to the ⚑ on the sky and the map. If it was a contact, **To the log** enters it there, with its callsign and locator, at the bookmark's time (azimuth and elevation recomputed), and the bookmark goes away.

## Sky or map

- **Sky**: the pass as followed (solid) against the prediction (dashed), framed on the trajectory — a low pass is enlarged. Pinch to zoom, drag to move, double tap to come back; **Whole sky**.
- **Map** (OpenStreetMap): the ground track and the **footprint** of the satellite (where it is above the horizon from), the stations at their locator or APRS position in grey, linked to where the satellite was at that moment; your station.

On both, a contact or an APRS frame is a point with its callsign; an **SSTV picture** is the stretch of trajectory it took to arrive, in orange.

## Replay

**Replay with the sound** when the recording is still on the phone (without it, ten times faster). The slider moves through the pass; position, frequencies and antennas follow.

- An **SSTV picture** appears from its first line and is drawn as it arrives, then stays 3, 5 or 10 s once complete. Its size is set with a slider.
- **Cards** for the log contact and the APRS station: callsign, name, town and country, locator and distance, mode and reports or the APRS comment. From the log, the APRS position, then QRZ.com when its credentials are set up. RS0ISS has its own: the ISS's digipeater.
- **Log contacts** can be put back a few seconds (up to two minutes): logged after the contact ended, they then fall where they are heard.
- Pictures: **received live**, **decoded again** or all; and one by one, ✓ or ✕ (the small mark in their corner).

### Go straight to a moment (from 20.79)

In a pass's **Moments** tab, tapping a **callsign** (log contacts), an **SSTV picture**, an **APRS frame** or a **bookmark** starts the replay just before it, with the sound, and brings the view back to the top. **Start before** sets how long (0 to 60 s, 10 s by default) for a contact or a frame; a picture starts 1 s before its reception began.

### Accelerated replay (from 20.79)

An option under the replay, ×5, ×10, ×20 or ×50: the replay rushes without sound where nothing was logged, and goes back to normal speed, with the sound, around each item:

- a **log contact** (voice): from "Start before" to **Go on after a contact** (0 to 120 s, 30 s by default) — the talk goes on after it was logged;
- an **SSTV picture**: from 1 s before it starts to its end;
- an **APRS frame**: from "Start before" to 3 s after;
- a **bookmark**: as a contact.

Two items less than 5 s apart make one stretch.

**Slow down on activity heard too** (on by default): SatMe listens to the pass's sound and finds where there is a voice, a carrier or an SSTV picture, even with nothing logged. The accelerated replay goes back to normal speed there (from 1 s before to 2 s after), and a thin grey bar under the slider shows those moments, with the contacts, pictures, frames and bookmarks in their colours. Not the loudness: the share of the voice band against the highs, where the hiss lives; the threshold follows each recording. The spoken header at the start never counts. Worked out once per recording, then kept next to it (`.activite`). A recording busy from start to end, with no hiss at all, shows nothing: there is nothing to compare it with.

## Export what is shown

<p><img src="images/en-43-journal-export.webp" width="270" alt="Export"></p>

The view as shown — sky or map, as zoomed — as:

- a **Picture** (the moment replayed, or the end of the pass);
- a **Video**: real time with the recording's sound, or ten times faster without, or **accelerated as the replay** (from 20.79: silent where it rushes, the sound around contacts, pictures and frames); very light (480 px), light (720 px) or HD (1080 px);
- an animated **GIF**: the pass in about fifteen seconds, looping.

Options: **open on a title** (satellite, UTC date and time, the receiving station's callsign and locator, the SatMe logo) and **end on a summary** (the SSTV pictures full screen, then the pictures, the stations worked and heard, your locator). Then **Share** or **Save**.

## Extract of a contact or a bookmark (from 20.79)

In **Moments**, the share icon of a contact or a bookmark makes an extract, from "Start before" to "Go on after": the **sound** alone (WAV, playable anywhere) or a short **video** with the sky, the title and the sound. Then **Share** or **Save** — to send a correspondent the recording of your QSO. The extract comes from the recording, even for a contact logged after the pass followed ended; when the recording does not cover it, a message says so.

## Journal summary (from 20.79)

The page's **Summary** tab: the totals (passes, contacts and callsigns, SSTV pictures, APRS stations heard, bookmarks), then one line per satellite. **Stations map** draws on OpenStreetMap every station worked (at its locator) and every APRS station heard (where it said it was), and your station in black; to share or save.

## Past passes

**Find past passes** (**Find** tab) looks for the passes of what SatMe already kept: the log's contacts, the SSTV pictures, the APRS frames relayed by the ISS (last 7 days), the recordings. A pass with a contact, a picture or a recording is offered; its sound comes with it when a recording covers it. The trajectory is the predicted one (today's elements, from the locator of the time), marked *rebuilt*.

Recordings made before 20.76 did not keep the length of their spoken header: it is estimated (the file's length less the time between its name and its last write), so the sound and the pictures decoded again from them come back to the time they were received.

## A pass in one file (from 20.79)

In a pass's **Share** tab, **Make the pass file**: the pass, its recording and its SSTV pictures in one `.zip` file, to **share** or **save** — to keep it elsewhere or give it to another SatMe station. Pictures set aside are left out; the pass's bookmarks go with it; the log's contacts and the APRS frames stay in their log.

<p><img src="images/en-47-journal-file.webp" width="270" alt="This pass in one file"></p>

On the other phone, **Open a pass file** (**Find** tab) puts the sound and the pictures in place and opens the pass; if it is already there, the two are merged. Nothing is overwritten; a file that is not a SatMe pass, or too big (300 MB), is refused.

See also: [SSTV](SSTV) · [Passes and tracking](Passes-and-tracking) · [Audio recording](Audio-recording)
