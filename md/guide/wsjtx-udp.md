# WSJT-X UDP

The Tab5 can send its FT8 and FT4 decodes and your logged contacts to a program on another computer in the **WSJT-X UDP format**. GridTracker, JTAlert, N1MM+ and other programs that listen for WSJT-X read it. The Tab5 only **sends**. It receives nothing from the program.

It is **off until you give it an address.**

## Set it up

- **On the Tab5:** open the settings drawer, in the FT8 section, tap **WSJT-X UDP**. Type the **PC address** (an IPv4 address such as `192.168.1.20`) and the **Port**, then tap **Save**. The default port is **2237**, the port WSJT-X uses. **Turn off** removes the address. **Clear** empties the field. The right side of the window shows how many logged contacts wait and why. An entry that is not an IPv4 address and a port is refused.
- **In the browser:** menu, **WSJT-X UDP**. The same address, port, ping switch and waiting count.
- **By API:** `{"action":"wsjtx_udp","host":"192.168.1.20","port":2237}`. An empty `host` turns it off. Without a host the call returns the stored address.

![The WSJT-X UDP window with a PC address and port](../img/wsjtx-udp.png)

Set the receiving program to listen for WSJT-X on the same port. The Tab5 and the PC must be on the same network.

## What is sent

- **Heartbeat and status** every 15 seconds, and at once when the dial changes. The status carries the dial frequency, FT8 or FT4, your callsign and your grid. The receiving program takes the band of a decode from the last status.
- **Decodes** as the FT8 page hears them: time, signal-to-noise, time offset, audio frequency and message text.
- **Logged contacts.** A contact is sent as an ADIF record **after it was written to the log**. Contacts logged on the other pages (RTTY, PSK31, Olivia and others) are sent too. Practice contacts and contacts of the FT8 simulation are not sent.

The program name in the messages is `QRP-Atlas`.

## Contacts logged with no WiFi

Contacts that you log away from home are not lost. They **wait in the log** and are sent, oldest first, when the WiFi is back and the PC answers. This also works after a restart of the Tab5. Each contact is sent once.

- **Wait until the PC answers ping** is on by default. Before each contact the Tab5 asks the PC for a ping answer. If the PC is off, the contacts wait.
- The check is used only **after the PC has answered a ping once**. Many PCs never answer, because their firewall blocks it. For such a PC the contacts are sent as soon as the WiFi is up.
- If the PC is on and the contacts still wait, turn the switch off.
- When you set a **new address**, only contacts logged from then on are sent to it. Contacts that you import or restore into the log are not sent either, unless other contacts wait at that moment.

## Send a contact again

- **On the Tab5:** open the log, hold a contact until it is marked, release, then tap **Send to PC**.
- **In the browser:** menu, **View / edit log**, tick one or more contacts, then **Send to PC**.

## Limits

- UDP gives **no receipt**. The Tab5 knows that the PC is on, not that the program is running. If GridTracker was closed when the contacts were sent, send them again from the log.
- The Tab5 sends to one address only.
- The format was checked on the PC with a test program. A run against GridTracker or JTAlert with real decodes has not been done by the author.
