# Supported radios

QRP-Atlas™ works with three QRP Labs transceivers: the **QMX**, the **QMX+** and the **QDX**. The Tab5 recognises the radio when you connect it. The status bar, the prompts and the settings drawer then use that radio's name.

Connect one radio at a time.

## Which radio does what

| | QMX / QMX+ | QDX |
|---|---|---|
| **Spectrum, waterfall, tap-to-tune** | Yes, 48 kHz wide | Yes, 48 kHz wide |
| **USB connector on the radio** | USB-C | USB-B |
| **Tested radio firmware** | 1.03.002 to 1.04.010, 1.05.001 | 1_10 |
| **FT8, FT4, JS8, WSPR** | Receive and transmit | Receive and transmit |
| **RTTY, PSK31, PSK63** | Receive and transmit | Receive and transmit |
| **Olivia, SSTV** | Receive and transmit | Receive only |
| **NavTex, WeFax** | Receive only | Receive only |
| **CW** | Receive and transmit, the radio is the keyer | Receive and transmit, the Tab5 is the keyer |
| **SSB and AM listening** | Yes (AM needs firmware 1.04) | Yes, the Tab5 demodulates |
| **SSB voice messages** | Yes | No |
| **Antenna Tune** | Carrier with live power and SWR | Steady tone for 15 seconds, no reading |
| **Power and SWR readings, SWR protection** | Yes | No, the radio does not measure them |
| **[SWR sweep](settings.md#swr-sweep), Calibrate Power, TX power** | Yes | No |
| **Radio menus on the Tab5** | Yes, on the second serial port | Yes. CAT and reception stop while they are open |
| **Radio volume, RF gain and RIT** | Yes | No |
| **Clock from the radio (GPS)** | Yes, if the radio has a GPS | No, use WiFi or a GPS on the Tab5 |
| **Web address** | `http://qmx.local` | `http://qdx.local` |

A mode that a QDX can only receive opens as usual. The tile says **Receive only on QDX**.

## QMX and QMX+

The radio's own firmware must be **1.03.002 or newer**. Read the version on the radio's display when you switch it on. Everything up to and including **1.04.010** works, and so does **1.05.001**. AM and Antenna Tune need firmware 1.04.

![Cables between the Tab5 and a QMX](../img/connect-qmx.png)

![Cables between the Tab5 and a QMX+](../img/connect-qmx-plus.png)

Do not use **1.04.011**. On **1.05.001**, Antenna Tune and the SWR sweep need Tab5 firmware v2.5.1 or newer. See [Quick Start](../quick-start.md).

A QMX covers the bands it was built for. A QMX+ covers 160 m to 6 m.

## QDX

QDX support comes from the work of Mark Hammond N8MH, who also tested it on the air over several weeks.

### Connect it

1. Use a **USB-A to USB-B** cable from the Tab5's USB-A port to the QDX. It must be a data cable.
2. Connect the supply that your QDX was built for: 9 V or 12 V.
3. Switch the Tab5 on and wait until the Modes page says **Turn on or reboot your transceiver now**.
4. Switch the QDX on.
5. Open the settings drawer and set **QDX model (transmit bands)**.

![Cables between the Tab5 and a QDX](../img/connect-qdx.png)

The Tab5 sets the radio to I/Q mode. If it cannot confirm this, a banner says **QDX IQ mode not confirmed**. Switch the QDX off and on.

### Set the QDX model

The radio cannot tell the Tab5 which version it is. A QDX has filters only for its own bands, so the Tab5 refuses to transmit on any other band. Set the model once:

| Setting | Transmit bands |
|---|---|
| **QDX 80-20 m** (default) | 80, 60, 40, 30, 20 m |
| **QDX 20-10 m** | 20, 17, 15, 12, 10 m |
| **QDX-M** | The one band you select, 80 m to 10 m |

This setting does not limit receive. The band plan for your IARU region applies as well: a transmission must pass both checks.

You find the setting in the drawer when a QDX is connected, and in the web page under **Settings → Radio & display**.

### Transmit

The Tab5 makes the transmit audio and sends it to the QDX over the USB cable.

- **CW** is sent by the Tab5. The speed is the Tab5's own setting. **STOP** ends the message at the element that is being sent. On a QMX, the text that the radio already holds runs to its end.
- **Antenna Tune** sends a steady 1500 Hz tone and stops after 15 seconds. A QDX does not measure SWR, so use a meter in the antenna lead.
- **WSPR** offers every standard power step. The Tab5 cannot measure the power of a QDX, so select the value that your radio makes.

If the Tab5 loses the radio at the end of a transmission, it warns that the **QDX may still be keyed**. Look at the LED on the radio, and remove its power if it is still transmitting.

### What is greyed

Settings that a QDX cannot use are grey in the drawer. Tap one, and the Tab5 says **Not available on a QDX**. They work again when a QMX is connected.

### Known limits

- Tested on QDX firmware **1_10**. One tester had transmit trouble with 1.12. If you see the same, use 1_10.
- The shape of the CW keying (key clicks) of a QDX has not been measured.
- The SSB and CW receive filters are the Tab5's own, because the QDX sends unfiltered I/Q.

## After you unplug a cable or restart the Tab5

This applies to every radio. If you restart the Tab5, or unplug the USB cable while the radio is on, switch the radio off and on again. The radio does not always answer until you do. The screen tells you when this is necessary.
