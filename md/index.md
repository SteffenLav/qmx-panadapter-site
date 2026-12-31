# QRP-Atlas™

A standalone real-time panadapter — spectrum analyser and waterfall — for the [QRP Labs QMX, QMX+](https://www.qrp-labs.com/qmxp.html) and QDX HF transceivers.

Running on the [M5Stack Tab5](https://docs.m5stack.com/en/core/tab5) (ESP32-P4 with a 5" 720×1280 touch display), the Tab5 connects to the radio as a USB host, decodes the I/Q in real time, and renders a touch-driven interface with tap-to-tune, pinch-zoom, a 12-tile mode picker, onboard FT8, FT4, JS8, RTTY, PSK31, PSK63, Olivia and WSPR decoding and transmit, SSTV, WeFax and NavTex, a CW page, portable-activation tools, ADIF logging, and a matching browser web UI.

![Panadapter on 20 m CW](img/panadapter-20m-cw.png)

![The Modes page](img/modes-page.png)

**By Steffen Lav (OZ1LAV)**

## Get Started

**New here?** [Watch the 7-minute introduction video on YouTube](https://youtu.be/-MQmr9t9JR8) — how to connect the radio, the panadapter, FT8 without a computer, and more. It has chapters, so you can jump to the part you need.

![Introduction video](img/intro-video.jpg)

**New user?** Start with the [Quick Start](quick-start.md) guide — 10 minutes to on-air.

**Stuck, or not sure what something is called?** The Tab5 can help you itself — see [Getting Help](getting-help.md).

**Want the whole guide at once?** Download the [User Guide PDF](QRP-Atlas-UserGuide-v2.6.0.pdf) — the whole user guide as one printable document.

**Builder?** Head to [Build from Source](build/build.md) for ESP-IDF setup and the complete module map.

## The radio connection

The QMX, QMX+ and QDX each have two USB interfaces that the Tab5 uses. See [Supported radios](guide/radios.md) for the differences.


| Interface | Data |
|-----------|------|
| **UAC** (USB Audio Class) | I/Q stereo audio, 48 kHz, 24-bit |
| **CDC-ACM** (serial) | Kenwood-style CAT commands (FA, MD, FW, TX, RX, etc.) |

The Tab5 connects as a **USB host**, receiving both streams over a single USB cable: USB-A to USB-C for a QMX or QMX+, USB-A to USB-B for a QDX. No drivers needed on the Tab5 — they're built into ESP-IDF.

## Where to buy

- **M5Stack Tab5**, with battery (K145) or without (C145): [M5Stack](https://shop.m5stack.com/products/m5stack-tab5-iot-development-kit-esp32-p4), [DigiKey](https://www.digikey.com/en/products/detail/m5stack-technology-co-ltd/K145/26740594), [Mouser](https://www.mouser.com/new/m5stack/m5stack-c145-k145-kits/) or [The Pi Hut (UK)](https://thepihut.com/products/m5stack-tab5)
- **QMX and QDX**, from QRP Labs: [shop.qrp-labs.com](https://shop.qrp-labs.com)

I have no affiliation with these shops.

## Quick Links

- **[GitHub Repository](https://github.com/SteffenLav/QRP-Atlas)** — source code, releases, issue tracking
- **[QRP Labs QMX Manual](https://www.qrp-labs.com/qmx.html)** — radio specs and CAT reference
- **[QRP Labs QDX page](https://qrp-labs.com/qdx.html)** — radio specs and manuals
- **[M5Stack Tab5 Docs](https://docs.m5stack.com/en/core/tab5)** — hardware documentation

## What it does

Everything below is in the firmware **today**. Nothing needs a PC; only the items marked
*(needs WiFi)* need a network.

### The short version

- **A complete station with no PC.** A panadapter, the digital modes **FT8, FT4, JS8, RTTY,
  PSK31, PSK63, Olivia and WSPR**, and a CW page, on a 5-inch tablet that connects to the radio with one USB cable. Decoding, transmitting,
  logging and uploading all run on the device.
- **A real panadapter.** 48 kHz of spectrum and waterfall at 30 frames a second, a true
  zoom-FFT to ×24, tap and drag to tune, and a spectrum that holds still while you tune
  across it. See [Panadapter](guide/panadapter.md).
- **FT8 and FT4 from one tap to the logbook.** Tap a station. The Tab5 runs the exchange,
  writes the ADIF record and uploads it to QRZ, eQSL, ARRL LoTW and Cloudlog or Wavelog.
  LoTW records are signed on the device with your own certificate.
- **A second operating position in any browser** *(needs WiFi)*. The spectrum, the
  controls, the CW and RTTY pages, the log and the radio's audio. **From v1.26.0 the browser has
  noise reduction and an auto-notch**, and they cost the Tab5 nothing. See
  [Web UI](guide/web-ui.md) and [Web DSP](guide/web-dsp.md).
- **Audio made on the device.** CW, SSB and AM demodulated from the I/Q, **binaural CW**
  that separates two stations by direction, and a CW peak filter ahead of the AGC. See
  [Audio](guide/audio.md).
- **A CW page**. The radio's decoded text with a noise squelch, a hint line, a
  station card, two macro sets, one-tap logging, and type-ahead sending from the browser.
  See [CW](guide/cw.md).
- **RTTY, receive and send, on the device.** Tap a signal to decode it; speed, shift and
  polarity follow the station by themselves. CQ, Answer, Exch and 73 in one press, or
  type live - on the Tab5 or in the browser. See [RTTY](guide/rtty.md).
- **You see who is there, and who hears you** *(needs WiFi)*. POTA, RBN and DX cluster
  spots drawn on the trace, and a world map of the stations that reported your signal.
  See [Live Spots](guide/spots.md) and [Spot Map](guide/spot-map.md).
- **One tap to any of 12 modes.** Swipe in from the left edge, or tap the **MODE:** title, and a
  wall of tiles opens, grouped Operate, Weak signal, Keyboard text and Pictures and charts. The
  browser has the same board.  See [Keyboard modes](guide/keyboard-modes.md).
- **Keyboard text and pictures, decoded on the device.** PSK31, PSK63 and Olivia send and receive
  text. SSTV, WeFax and NavTex receive pictures, weather charts and maritime messages; SSTV also sends.
- **Portable activation** *(needs WiFi)*. Self-spot, On air now, Places nearby (stored on the SD
  card per grid square), spot alerts and NCDXF beacons on the spot map.  See [Activations](guide/field-work.md).
- **Voice messages and a recorder.** Four SSB voice messages you record in the browser, and an
  RX audio recorder to the SD card. WSJT-X UDP output feeds GridTracker and JTAlert.
- **WSPR with measured power.** The Tab5 measures real RF output per band, so the power
  you declare is the power that goes out. See [WSPR](guide/wspr.md).
- **The radio's own menus on the screen**. For a QMX+ with no control panel this is the only
  way in. See [Radio Menus](guide/radio-menus.md).
- **It works with your other software** *(needs WiFi)*. A Hamlib rigctld server on port
  4532 for loggers, and a plain HTTP API for scripts. See
  [Hamlib rigctld](reference/rigctld.md) and [Web API](reference/web-api.md).
- **It guards your licence and your finals.** Every transmission the Tab5 starts is
  checked against your region's band plan before the radio is keyed, and SWR protection
  cuts a transmission short above your limit.
- **Built for the field.** WiFi is optional. Time, date and grid come from a GPS. The
  manual is inside the firmware, and updates arrive over the air.

### In detail

- **Spectrum & waterfall** — a 48 kHz window at 30 Hz, adaptive per-bin noise floor,
  flat-spectrum mode, adjustable waterfall black level and contrast, selectable FFT
  window, a dBm-calibrated S-meter, and a colour band-plan strip that follows the VFO.
- **A spectrum that holds still** — from ×2 up, the spectrum and waterfall stay put and
  the VFO marker moves across them, so a signal stays where you last saw it and the
  waterfall's history lines up under the frequency it belongs to. The view re-frames only
  when your filter passband reaches the edge. The band above dial+12 kHz is hatched, because
  the radio genuinely cannot hear it. See [Panadapter](guide/panadapter.md).
- **Touch tuning** — tap or drag to tune with mode-aware snapping, pinch-zoom (a real
  zoom-FFT, not a stretch), one-finger pan-and-retune, edge-swipe navigation between
  screens, and a frequency keypad.
- **Audio, and binaural CW** — the I/Q the radio already sends becomes sound on
  the device. The **panoramic CW split** places two stations on different frequencies to
  the left and right of the stereo image rather than on top of each other, with **pan
  width**, **pan blend** and **overlap** adjustable live while you listen. It plays to
  something your ears do far better than any decoder — separating two sources by where
  they come from. A single-channel reader must pull both signals out of one waveform;
  binaural CW gives the job to the part of your hearing built for it, and two stations
  calling together stop being a jumble. Best at **300 Hz bandwidth and up**; **below
  200 Hz there is little separation**, because the signals then share too much of the
  audio passband. Long-press the top bar on the Panadapter page for **Resource
  Management**, where audio is switched on and off. See [Audio](guide/audio.md).
- **AM, demodulated on the Tab5** — from the raw I/Q, so the bandwidth is yours to choose:
  2.0 to 9.6 kHz from the **BW** control. See [Audio](guide/audio.md).
- **Listen in the browser, with noise reduction and auto-notch** *(needs WiFi)* — the web
  page plays the same audio as the Tab5's speaker. From v1.26.0 the browser can clean it
  first: a **speech model** (RNNoise) for SSB and AM voice, a **spectral** noise reduction
  that also works on CW, and an **auto-notch** that finds a steady carrier in about a
  second and removes up to four at once. It all runs in the browser, so it costs the Tab5
  no CPU and no memory. ⚠ Spectral on SSB and the auto-notch are measured and not yet
  judged by ear on a live band *(Samuel W7STF)*. See [Web DSP](guide/web-dsp.md).
- **Receive from the 3.5 mm jack** *(Tony, @tony1tf, #17)* — the panadapter can take
  its signal from the Tab5's own headphone jack instead of the radio's USB audio. The jack
  is one real audio channel, not I/Q, so the second is synthesised by a 255-tap filter.
  Level meter, clip indicator, and the jack wiring drawn on screen.
  ⚠ **Nothing has been decoded through it yet** — the path runs and the levels read
  correctly, and that is all that is proven. ⛔ The USB radio connection is off in this
  mode by design. See [Audio](guide/audio.md).
- **MODE: CW page** — on the Tab5 and in the browser. The radio's own decode
  ticker with noise squelch, a copilot hint line, a station card, and two named macro
  sets (**General**/**Contest**). A **Log** button opens the log window with the station
  filled in, and a red **STOP** drops text that is still queued. In the browser you can
  type the other station's callsign, type ahead while the radio keys, and log the name,
  QTH and remarks. See [CW](guide/cw.md).
- **Web Radio** — an internet radio player on the Tab5: search and genre filter over the
  radio-browser.info directory, six memory slots, playback that keeps running after you
  close the player. See [Web Radio](guide/webradio.md).
- **Radio control** — frequency, mode (USB/LSB/CW/DiGi, plus AM on QMX firmware 1.04+),
  SSB filter width, CW passband, TX power and SWR, and QMX volume in decibels matching
  the radio's own display. **Each band remembers its own frequency and mode**, across a
  restart from v1.26.0. 32 memory channels, and **RIT** you set by tapping the caller you
  want to hear.
- **A band guard on every transmission** — before the Tab5 keys the radio it checks the
  frequency that will actually go out against your IARU region's band plan, and refuses
  if it is outside. FT8, FT4, JS8, RTTY, WSPR, Antenna Tune, power calibration and, from
  v1.26.0, CW sent from a macro or the keyboard. See
  [Settings](guide/settings.md#transmitting-outside-the-band-plan).
- **Radio menus** — the QMX's own 80×24 menu system on the Tab5 and in the browser, over
  the radio's *second* USB serial port, so the panadapter keeps decoding while you are in
  there. For a QMX+ with no control panel it is the only way in.
  See [Radio Menus](guide/radio-menus.md).
- **FT8 & FT4 receive** — continuous on-device decoding of both modes, in the same view
  as the panadapter (**JS8** is a third sub-mode of this page; see below). Callsign, country, signal report, slot-timing offset, audio tone,
  distance and bearing; include/exclude filters; band-aware worked-before exclusion; a
  pileup tracker; and the station you are working held at the top of the list.
- **FT8 & FT4 transmit** — tap a station to send the correct *next* message; call CQ from
  editable presets with an optional stop-after-N-calls limit; the full automatic exchange
  through to `73` and a log entry; a resend if your partner never heard your final; a
  polite hold for a station already working someone else; grey-listing; an optional
  unattended auto-answer robot; a drag-to-pick TX tone with a live occupancy strip, TX
  Hold and an ANY/EVEN/ODD time-window choice; and ARRL Field Day mode.
- **JS8 — a keyboard mode, on the device**. JS8 carries **free text** on FT8's
  modulation, so stations hold short conversations instead of trading a fixed exchange.
  The whole of it runs on the Tab5: sync, LDPC error correction and the CRC check on the
  way in, and the encoder and transmitter on the way out. It is a sub-mode of the same
  page as FT8 and FT4 — pick **JS8** in the preset picker — and it shows **Stations**,
  **Conversation** and a type box together, so you can read what has been said as well as
  who is on the band. To send, type in the box, or use the composer on the web page;
  both tell you how many frames the message takes and how many seconds it holds the
  frequency *before* the radio is keyed. Directed messages and heartbeats are read and
  shown with the sender's callsign and grid. **Send HB** sends one heartbeat, and your own
  messages are in the conversation list too *(v2.5.0)*. See [JS8](guide/js8.md).
- **RTTY** — a page of its own, opened from the page picker: tap the **RTTY** tile. RTTY
  decoded and sent by the Tab5 itself, on the radio's I/Q, with no PC and no sound card.
  Tap a signal and the decoder locks on it; **Auto** finds the speed, shift and polarity
  and keeps a change only when the copy gets better. Tap a callsign to work it, then
  **CQ**, **Answer**, **Exch** and **73**, or type live from the on-screen, Bluetooth or
  snap-on keyboard. The browser has the same page, including sending, and shares the
  station you are working with the Tab5. The radio is switched to DiGi and every over
  passes the band guard. See [RTTY](guide/rtty.md).
- **WSPR** — a page of its own, opened from the page picker. A propagation beacon rather than a
  contact mode: a very slow, very weak signal carrying your callsign, grid and power,
  which stations worldwide report hearing. What was heard each two-minute cycle with band,
  distance and bearing, and the furthest of the session. Receiving is
  the default; transmitting is opt-in, with a transmit schedule and optional band hopping.
  **Calibrate Power** measures real RF output per band on a dummy load, so **Declared
  power** only offers standard dBm steps the radio actually reaches — labelled with the
  real wattage, not a textbook figure — which is also how you protect the finals for a
  long beacon run. A separate **Output power** slider covers every other mode. See
  [WSPR](guide/wspr.md).
- **Logging & upload** — every QSO written to an ADIF log on the device, readable and
  editable on the Tab5 or in the browser, and uploaded *(needs WiFi)* to **QRZ Logbook**,
  **eQSL**, **ARRL LoTW** and **your own Cloudlog or Wavelog** — LoTW QSOs signed on the
  device with your own certificate.
- **Activation logging** — start a **POTA** or **SOTA** activation and every contact is
  stamped with the reference as it is logged and counted against the threshold, with a
  single-reference ADIF export for uploading.
- **Live spots** *(needs WiFi)* — **POTA** activations, and optionally **RBN** CW skimmer
  spots and **DX cluster** spots, which are where phone activity comes from. Drawn on the
  trace where the station actually is, grey once you have worked them on that band, and one
  entry per station however many sources report it. Press and drag to pick one and lift to
  tune it *with the right mode*. See [Live Spots](guide/spots.md).
- **Spot map** *(needs WiFi)* — a full-screen world map of the stations that reported
  *your* signal, from RBN, PSK Reporter and WSPR, each drawn as a line from your grid to
  theirs *(Uwe DL8UG)*. See [Spot Map](guide/spot-map.md).
- **Knowing you are getting out** *(needs WiFi)* — **Who is hearing me** asks PSK Reporter
  which receivers copied *your* call, with distance, bearing and the report they gave you.
  **SWR protection** cuts a transmission short and latches the transmitter off above your
  chosen limit.
- **PSK Reporter** *(needs WiFi)* — the stations you decode are reported to the PSK
  Reporter map the way WSJT-X does. On by default, one checkbox to turn off, and never
  anything on the air.
- **Web UI** *(needs WiFi)* — the whole panadapter in a browser on the LAN: live spectrum
  and waterfall, click/drag/wheel tuning, band-mode-bandwidth-zoom control, the FT8/FT4
  band presets, live TX status with a **Call CQ** button, a sortable QSO log you can
  correct entries in, config download and upload, a microSD file browser, screenshots,
  and the diagnostic log.
- **Works with your logger** *(needs WiFi)* — a Hamlib **NET rigctl** server on TCP port
  4532, so a logger, WSJT-X, fldigi or N1MM reads and sets the radio's frequency and mode
  with nothing installed on the PC. See [Hamlib rigctld](reference/rigctld.md).
- **Web API** *(needs WiFi)* — every control the browser page uses is a plain HTTP
  endpoint, so a script or home automation can drive the radio. See
  [Web API](reference/web-api.md).
- **Server mode** — the Tab5 stops drawing its screen and keeps serving the web page, for
  running the radio from another room. Touch the Tab5 to come back.
- **Updating from the device** *(needs WiFi)* — tap the version line, press **Download
  now**, then **Restart now**. Nothing is fetched or installed until you ask.
  ⚠ **Coming from v1.14.x or earlier? v1.15.0 needed a one-time USB-C cable
  update** — do that first and everything after it is over the air. See
  [Settings](guide/settings.md#firmware-updates).
- **Built-in manual** — this whole guide is compiled into the firmware, so it is instant
  and needs no WiFi and no card. It opens at the chapter for the screen you are on,
  warning banners are tappable, and a **Need guidance?** panel takes your symptom in plain
  words. See [Getting Help](getting-help.md).
- **Time, on or offline** — SNTP *(needs WiFi)*, the Tab5's own supercap-backed RTC across
  power-off, a QMX's clock as an offline fallback, automatic GPS phase-lock if your QMX
  has one, a manual set-and-sync panel, and FT8 timing that self-corrects from the decoded
  band consensus.
- **A GPS of your own, and a sky view** — two receivers work and both are confirmed on
  hardware: an **M5Stack Unit GPS v1.1** on PORT.A,
  and a **Module GPS v2.1** on the 30-pin bus. Either gives you UTC **and the full date**
  offline, which no other offline source on this device does, and fills your grid from the
  fix without ever overwriting one you typed. **GPS Stats** — its own page under Radio in
  the drawer, and on the web — draws the satellites in use on an elevation-ring sky view
  beside the fix, the satellite count and which receiver is answering.
  See [Time sync](guide/time-sync.md).
- **CW keyer speed** *(Ralph Hellmig)* — a slider in the drawer above IF calibration, and
  the same control in the browser. It sets the speed over CAT and shows what the radio
  actually took, because the radio is the authority and does not store it. **0 means a
  straight key**, not "unset". See [Radio menus](guide/radio-menus.md).
- **microSD backup** — insert a card (restart afterwards) and your ADIF log, full config,
  LoTW certificate and key, and diagnostic log are mirrored automatically. Continuous with
  WiFi off; one complete backup per start-up with WiFi on. The SD dot is green while writes
  are reaching the card and yellow when nothing has landed lately.
- **Diagnostics** — an always-on log with nothing to enable: 5 MB in RAM, a rolling copy
  in flash that survives a power cut, and a full mirror to microSD. A crash survives the
  reboot and is reported on the next boot, so a diagnostic download is enough to answer
  an unexpected restart. Downloadable from the browser or over USB serial.
- **Practice mode** — phantom stations that call and reply through the real decode
  pipeline, so you can rehearse a whole QSO with **no radio connected** — with a hard
  interlock that never keys an attached radio.
- **Keyboard & mouse** — the M5Stack Tab5 snap-on keyboard, attachable at any time, which
  drives the radio's menus and carries Ctrl shortcuts you can reassign. A **Bluetooth
  keyboard** types into every field (US layout only). A **Bluetooth mouse** works *while
  the radio stays plugged in*, and its wheel tunes over the spectrum. A USB mouse and
  keyboard work alongside the radio through a
  [USB hub](guide/usb-hub.md).
- **Settings you decide the shape of** — every setting on the Tab5 and in the browser,
  with a **Basic** and an **Advanced** view whose contents you choose from the web UI.
- **Field-ready** — WiFi entirely optional, and a static address if you want a browser
  bookmark to keep working. Battery percentage with a charge limit, display sleep, a
  180-degree flip for awkward mounting, config backup and restore as a text file, and a
  settings reset that needs no reflash.

## Status

The newest releases, newest first. Every release is on the [Releases](releases.md) page.

**v2.6.0 adds FST4W-120 beside WSPR.** The WSPR page also receives and sends FST4W-120, the radio's own menus work on a QDX, contacts logged with no WiFi go to your WSJT-X UDP address later, and the QSO log saves edits in a long log again. See [Releases](releases.md).

**v2.5.1 is a patch release.** Antenna Tune and the SWR sweep work on QMX firmware 1.05.001, CW simulation also stops a paddle in the radio from transmitting, FT8 simulation says in words that it is on, and the log editor and WiFi are fixed. See [Releases](releases.md).

**v2.5.0 is the first release under the name QRP-Atlas™** (before: QMX-Panadapter). It adds the QDX as a supported radio, about 3 dB better receive in FT8, FT4, JS8 and WSPR, a start page with all modes, a new settings drawer with favourites, one Audio window and an SWR sweep. See [Supported radios](guide/radios.md) and [Releases](releases.md).

**v2.4.1 is a patch release.** The browser shows the WSPR waterfall, the digital-text page has pen and Log buttons, and PSK31 transmit at low power and the CW page on a quiet band are fixed. See [Releases](releases.md).

**v2.4.0 adds a mode picker and six new modes.** One screen of 12 tiles opens every mode. PSK31, PSK63, Olivia, SSTV, WeFax and NavTex are decoded on the Tab5 itself. For portable work there are Self-spot, On air now, Places nearby, spot alerts and NCDXF beacons on the spot map. Also new: SSB voice messages, an RX recorder, WSJT-X UDP output and a rebuilt Web Radio. See [Keyboard modes](guide/keyboard-modes.md), [Activations](guide/field-work.md) and [Releases](releases.md).

**v2.3.0 adds an FT8 Roster** *(Dan AD8LV)*: the COUNTRY cell shows whether an entity is new,
worked or confirmed, and the new Roster window can hide all but the stations you need -
wanted entities, States and provinces, LoTW users - with confirmations from your LoTW report
or your Wavelog server. The FT8 Options window is rebuilt. See [Roster](guide/ft8-rx.md#roster-v230)
and [Releases](releases.md).

**v2.2.1 fixes FT8 Fox/Hound and re-calls**: pending re-calls show on the Tab5 and in the browser,
and Cancel clears them. A slashed call such as VP2V/WE9G shows the right country, and WSPR reports
every decode to wsprnet, as WSJT-X does. See [Releases](releases.md).

**v2.2.0 puts a USB mouse and keyboard beside the QMX** through any USB hub on the USB-A
port, so Bluetooth can stay off - see [USB Hub, Mouse & Keyboard](guide/usb-hub.md). FT8 and
FT4 can hop between bands on a schedule, Radio menus never press Enter on a menu they cannot
see, and a tap on the battery gives Power off and Restart. See [Releases](releases.md).

**v2.1.2 makes WSPR receive again** after v2.1.1 ran it out of memory, and "Who has heard me"
now keeps the whole day of PSK Reporter reports. See [Releases](releases.md).

**v2.1.1 brings a busy-dropped FT8 pounce back.** If the station answers within 5 minutes
the QSO resumes, and when it finishes with the other station the Tab5 calls it again. Also
Tap to Auto-work, a spectrum/waterfall boundary you can drag, stereo binaural CW in the
browser, and a Bluetooth mouse wheel that no longer breaks up the audio. See
[Releases](releases.md).

**v2.1.0 decodes about 20% more FT8 stations per cycle.** A second decode pass works through
the signals the first pass could not resolve - measured on the air over 1213 cycles. The
spectrum no longer breaks up on a busy band, live spots work again after a fault that had
collected nothing since 6 November, and there is a new chapter on reaching the Tab5 from
outside your home. See [Remote Access](guide/remote-access.md) and [Releases](releases.md).

**v2.0.2 logs RTTY contacts**, on the Tab5 and in the browser, with a contest mode. The log
window moves out of the way, the Panadapter page has a **Log** button, and the web radio has a
new MP3 decoder. See [Releases](releases.md).

**v2.0.1** fixes the card-archive offer: with WiFi on, **Use them** and **Leave it** now take
effect. See [Releases](releases.md).

**v2.0.0 — every goal on the original roadmap is met.** A complete, self-contained station
with no PC in the loop: the digital modes **FT8, FT4, JS8, RTTY and WSPR** and a **CW page**,
each one a page of its own in the left drawer, plus a second operating position in any
browser, an internet radio player, and the radio's own menus on the screen. The panadapter,
every mode page, ADIF logging and all four logbook uploads — QRZ, eQSL, ARRL LoTW and your own
Cloudlog or Wavelog — are in daily use. No page is a beta: where a limit remains, its guide
page states it.

**v2.0.0 adds MODE: RTTY.** RTTY decoded and sent by the Tab5 itself, on the Tab5 and in the
browser: tap a signal, and **Auto** follows its speed, shift and polarity; **CQ**, **Answer**,
**Exch** and **73** in one press, or type live. **Receive audio no longer breaks up or drifts
in pitch on a busy band.** See [RTTY](guide/rtty.md) and [Releases](releases.md).

!!! warning "Coming from v1.14.x or earlier? One USB-C cable update first"

    **v1.15.0** reclaimed 2.81 MB of unused flash, which meant rewriting the
    partition table — something an over-the-air update cannot do. If you are
    still on v1.14.x or earlier you need that one **flasher download**, over
    the same USB-C cable you used the first time. **Everything from v1.15.0
    onwards, including this release, is over the air again** with more than
    twice the room. **Your settings, QSO log and LoTW certificate are kept** —
    press **Enter** at the flash-type prompt, never **E**. New users are
    unaffected, and anyone already on v1.15.0 simply updates from the device.

**Every earlier release** is on the [Releases](releases.md) page, and in full detail in
[version-history.md](https://github.com/SteffenLav/QRP-Atlas/blob/main/docs/version-history.md).

---

*QMX, QMX+ and QDX are products of [QRP Labs](https://www.qrp-labs.com). Tab5 is a product of [M5Stack](https://m5stack.com).*
