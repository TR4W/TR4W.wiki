# UDP Broadcasts

## Overview

TR4W can broadcast contest data over UDP using a protocol fully compatible with [N1MM Logger+](https://n1mmwp.hamdocs.com/appendices/external-udp-broadcasts/). This allows TR4W to feed a wide ecosystem of third-party tools — audio recorders, scoreboard displays, rotator controllers, antenna tuners, and WRTC scoring computers — with live contest data without requiring any tight coupling or custom interfaces.

UDP broadcasts were added in TR4W v4.45. Because the protocol is the same as N1MM's, any tool that works with N1MM broadcasts works with TR4W broadcasts.

**Developer note:** If you are writing a program that listens to TR4W's UDP broadcasts, set the `SO_REUSEADDR` socket option before binding to your socket. This allows multiple programs to simultaneously listen on the same broadcast port on the same PC.

## Compatible Applications

The following third-party programs are known to work with TR4W's UDP broadcast data:

| Application | Data Type Used | Notes |
|---|---|---|
| [qsorder](http://www.hamradiomap.com/qsorder/) | Contact Info, App Info | Contest audio recorder; keys recording from QSO data |
| [ClubPi](http://www.nx1p.net/clubpi/what-is-clubpi/) | Contact Info, App Info | Raspberry Pi-based aggregator; sends contacts to ClubLog in real time |
| [2Tone](http://www.dxsoft.com/en/products/2tone/) | Radio Info | Audio decoder; uses frequency data for filtering and display |
| [Palstar HF-Auto](https://www.palstar.com/) | Radio Info | Automatic antenna tuner; follows TR4W's radio frequency |
| [PSTRotator](http://www.qsl.net/yo3dmu/index_Page346.htm) | Rotor | Rotator control software; points beam toward worked station |
| [N1MM Rotator Control](https://n1mmwp.hamdocs.com/) | Rotor | Alternative rotator controller |
| WRTC Score Computer | Score | Real-time score display used in World Radiosport Team Championship events |
| [UDP Display (K6KAL)](http://www.qsl.net/k6kal/) | Radio Info | Shows frequency and last QSO in a large window; useful at club stations |
| [N1MM_VIEW](https://github.com/n1kdo/n1mm_view) | Contact Info | Python scripts generating graphical charts and maps for Field Day and other contests |
| [AA0Z NodeRed Contest Dashboard](https://github.com/kylekrieg/Node-Red-Contesting-Dashboard) | Contact Info, Radio Info | NodeRed flow showing a map of last contacts, radio info, and statistics |
| [UDP to COM Converter](http://n0ly.blogspot.com/p/udp-to-com-converter-for-n1mm.html) | Radio Info | Converts UDP frequency data to Kenwood-compatible COM commands for SDR and other devices |

For a full reference to the N1MM UDP broadcast protocol used by all these programs, see the [N1MM external UDP broadcasts documentation](https://n1mmwp.hamdocs.com/appendices/external-udp-broadcasts/).

## Address Configuration

The `UDP BROADCAST ADDRESS` parameter controls where broadcasts are sent:

- **`127.0.0.1` (default):** Sends broadcasts to the local computer only. Use this when all listening programs run on the same machine as TR4W.
- **Subnet broadcast address:** To send to programs on other computers on the local network, use the broadcast address for your subnet. If the TR4W computer has IP address `192.168.1.10`, use `192.168.1.255` to reach all devices on the `192.168.1.x` subnet.

Do not use a specific remote IP address — UDP broadcasts are intended for one-to-many delivery. Use the subnet broadcast address to reach multiple listeners across the network.

## Configuration Statements

All parameters are set in `tr4w.ini` (opened via **Ctrl+J**).

### What to Broadcast

#### UDP BROADCAST CONTACT INFO

**Default:** `FALSE`

If true, TR4W sends an XML broadcast of relevant contacting information to any programs listening. Note this is compatible with the N1MM format UDP broadcast so programs such as qsorder, ClubPi and N1MM to DXKeeper Gateway can use this function.

This broadcast is sent each time a QSO is logged.

#### UDP BROADCAST APP INFO

**Default:** `FALSE`

If true, TR4W sends an XML broadcast with the application information to any programs listening. Note this is compatible with the N1MM format UDP broadcast so programs such as qsorder, ClubPi and N1MM to DXKeeper Gateway can use this function.

#### UDP BROADCAST RADIO INFO

**Default:** `FALSE`

If true, TR4W sends an XML broadcast whenever the radio changes frequency. This is compatible with the N1MM broadcast so programs such as 2Tone as well as hardware that listens for this data (such as Palstar's HF-Auto) will function.

#### UDP BROADCAST SCORE

**Default:** `FALSE`

If true, TR4W sends an XML broadcast of the score to the network as defined by the UDP BROADCAST PORT SCORE. This is most often used for the WRTC score computer. Note this is broadcast on the Rotor Port (default=12060).

#### UDP BROADCAST LOOKUP INFO

**Default:** `FALSE`

If true, TR4W sends an XML broadcast of relevant contacting information to any programs listening. This is sent BEFORE the contact is logged. Specifically it is sent if a call is typed in the call window and the spacebar is pressed.

#### UDP BROADCAST ALL QSOS

**Default:** `FALSE`

If true, contacts received from the network are also broadcast via UDP. This allows a single computer to feed all QSOs to the network. Please note that if this option is TRUE, then the other computers on the network should not also have this option OR UDP BROADCAST CONTACT INFO set lest a broadcast storm is created.

> **Warning:** Setting `UDP BROADCAST ALL QSOS = TRUE` on multiple computers in a multi-operator network setup will create a broadcast storm as each computer re-broadcasts QSOs it received from other computers. Only enable this on one designated computer per network.

#### UDP BROADCAST ROTOR

**Default:** `FALSE`

If true, TR4W sends an XML broadcast of a request to turn a rotor controlled by an external rotor control program such as N1MM Rotator Control or PstRotator. Note this is broadcast on the Rotor Port (default=12040).

### Where to Send It

#### UDP BROADCAST ADDRESS

**Default:** `127.0.0.1`

The IPv4 address to which UDP messages are sent. Note that using `127.0.0.1` sends the message to the local computer. If a device is listening on a different system, then the IP address with 255 in the last octet should be used. For example, if the log computer has IP address `192.168.1.10`, then `192.168.1.255` would broadcast to any listening devices on the entire subnet.

#### UDP BROADCAST PORT CONTACT

**Default:** `12060`

The UDP broadcast port to which all CONTACT data is sent.

#### UDP BROADCAST PORT APP INFO

**Default:** `12060`

The UDP broadcast port to which the APPINFO packet is sent.

#### UDP BROADCAST PORT RADIO

**Default:** `12060`

The UDP broadcast port to which all RADIO data is sent.

#### UDP BROADCAST PORT SCORE

**Default:** `12060`

The UDP broadcast port to which all SCORE data is sent.

#### UDP BROADCAST PORT LOOKUP

**Default:** `12060`

The UDP broadcast port to which the LOOKUP INFO packet is sent.

#### UDP BROADCAST ROTOR PORT

**Default:** `12040`

The UDP broadcast port to which rotor control messages are sent.

#### UDP BROADCAST PORT — DEPRECATED

**Default:** `12060`

> **DEPRECATED.** This was the original single UDP broadcast port to which all data was sent (except rotor information). Do not use this setting in new configurations. Use the individual port settings above (`UDP BROADCAST PORT CONTACT`, `UDP BROADCAST PORT RADIO`, etc.) instead.

## Multi-Computer Setup Example

**Scenario:** TR4W is running on a computer at `192.168.1.10`. qsorder (audio recorder) is also running on the same machine. PSTRotator is running on a second computer at `192.168.1.20`.

**Settings on the TR4W computer:**

```ini
UDP BROADCAST ADDRESS=192.168.1.255
UDP BROADCAST CONTACT INFO=TRUE
UDP BROADCAST PORT CONTACT=12060
UDP BROADCAST APP INFO=TRUE
UDP BROADCAST PORT APP INFO=12060
UDP BROADCAST RADIO INFO=TRUE
UDP BROADCAST PORT RADIO=12060
UDP BROADCAST ROTOR=TRUE
UDP BROADCAST ROTOR PORT=12040
```

**qsorder** (on `192.168.1.10`): Configure it to listen on `127.0.0.1` port `12060` for Contact Info and App Info. Because TR4W is broadcasting to the subnet (`192.168.1.255`), the local machine also receives the broadcast.

**PSTRotator** (on `192.168.1.20`): Configure it to listen on port `12040`. It will receive the rotor broadcast and rotate the antenna toward the beam heading of each worked station.

No additional configuration is needed on the listener computers beyond pointing each application at the correct port.

## See Also

- [[WSJT-X Integration]] — WSJT-X-specific UDP settings (separate from the N1MM-compatible broadcasts described here)
- [[External Logger Integration]] — DXKeeper TCP integration for real-time QSO forwarding
- [[Interesting Uses of the UDP Broadcast Data]] — Additional application links and community notes
