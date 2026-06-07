# Supported Transceivers

This page replaces Section 0.3 of the TR4W Reference Manual (originally documented for v4.01, June 2014). The table below merges the original manual data with the current validated radio list maintained by TR4W contributors.

---

_Please note that TR4W does native rig control. In other words, it does not depend upon Hamlib, FLRig, OmniRig or others. The program has its own handlers for serial ports as well as Ethernet/Wi-Fi connections to various radios that support a network connection (Elecraft K4, Icom, Kenwood 890/990). That being said, to offer the most flexibility, TR4W can also utilize HamLib to communicate with radios. This is mostly for more obscure or older radios that we do not natively support. In all cases, if native support is available, we recommend you use that and only use HamLib if necessary. If you are using HamLib for a radio not in our radio drop-down, please see the Hamlib below.

## Native Serial/USB Control

These radios are controlled directly by TR4W via a COM port (physical RS-232, USB-to-serial adapter, or native USB-serial). Configure the port, baud rate, and (for Icom) the radio CI-V address in **Config → Radio**.

| Manufacturer | Model | Polling | PTT via CMD | Baud Rate | Network | CW by CAT | CW Speed Sync | Notes |
|---|---|---|---|---|---|---|---|---|
| Elecraft | K2 | Yes | Yes | 4800 | — | No | Yes | |
| Elecraft | K3 | Yes | Yes | 4800 | — | Yes | Yes | Validated |
| Elecraft | K4 | Yes | Yes | 4800 | K4 Direct | Yes | Yes | Validated; native TCP/IP (see below) |
| Elecraft | KX3 | Yes | Yes | 4800 | — | Yes | Yes | |
| Flex | SmartSDR (6000 series) | Yes | Yes | — | SmartSDR | Yes | — | SmartSDR TCP API (see below); added v4.87.2, network added v4.146.1 |
| Icom | IC-78 | Yes | — | 1200 | — | — | — | CI-V addr: — |
| Icom | IC-705 | Yes | — | 9600 | CI-V/IP | Yes | Yes | Portable HF/VHF/UHF; native TCP/IP (see below) |
| Icom | IC-706 | Yes | — | 1200 | — | — | — | CI-V addr: 48h |
| Icom | IC-706II | Yes | — | 1200 | — | — | — | CI-V addr: 4Eh |
| Icom | IC-706IIG | Yes | — | 1200 | — | — | — | CI-V addr: 58h |
| Icom | IC-707 | Yes | — | 1200 | — | — | — | CI-V addr: 3Eh |
| Icom | IC-718 | Yes | — | 1200 | — | — | — | CI-V addr: 5Eh |
| Icom | IC-725 | Yes | — | 1200 | — | — | — | CI-V addr: 28h |
| Icom | IC-726 | Yes | — | 1200 | — | — | — | CI-V addr: 30h |
| Icom | IC-728 | Yes | — | 1200 | — | — | — | CI-V addr: 38h |
| Icom | IC-729 | Yes | — | 1200 | — | — | — | CI-V addr: 3Ah |
| Icom | IC-735 | Yes | — | 1200 | — | — | — | CI-V addr: 04h |
| Icom | IC-736 | Yes | — | 1200 | — | — | — | CI-V addr: 40h |
| Icom | IC-737 | Yes | — | 1200 | — | — | — | CI-V addr: 3Ch |
| Icom | IC-738 | Yes | — | 1200 | — | — | — | CI-V addr: 44h |
| Icom | IC-746 | Yes | — | 1200 | — | — | — | CI-V addr: 56h |
| Icom | IC-746PRO | Yes | — | 1200 | — | — | — | CI-V addr: 66h |
| Icom | IC-756 | Yes | — | 1200 | — | — | — | CI-V addr: 50h |
| Icom | IC-756PRO | Yes | — | 9600 | — | — | — | CI-V addr: 5Ch |
| Icom | IC-756PROII | Yes | — | 9600 | — | — | — | CI-V addr: 64h |
| Icom | IC-756PROIII | Yes | — | 9600 | — | — | — | CI-V addr: 6Eh |
| Icom | IC-761 | Yes | — | 9600 | — | — | — | CI-V addr: 1Eh |
| Icom | IC-765 | Yes | — | 9600 | — | — | — | CI-V addr: 2Ch |
| Icom | IC-775 | Yes | — | 19200 | — | — | — | CI-V addr: 46h |
| Icom | IC-781 | Yes | — | 9600 | — | — | — | CI-V addr: 26h |
| Icom | IC-905 | Yes | — | 9600 | CI-V/IP | Yes | Yes | HF through 10 GHz; native TCP/IP (see below) |
| Icom | IC-910H | Yes | — | 9600 | — | — | — | CI-V addr: 60h |
| Icom | IC-970D | Yes | — | 9600 | — | — | — | CI-V addr: 2Eh |
| Icom | IC-7000 | Yes | — | 9600 | — | — | — | CI-V addr: 70h |
| Icom | IC-7100 | Yes | — | 9600 | — | Yes | Yes | Validated (serial only) |
| Icom | IC-7200 | Yes | — | 9600 | — | — | — | |
| Icom | IC-7300 | Yes | — | 9600 | CI-V/IP | Yes | Yes | Validated; native TCP/IP (see below) |
| Icom | IC-7300MK2 | Yes | — | 9600 | CI-V/IP | Yes | Yes | Validated; native TCP/IP (see below) |
| Icom | IC-7410 | Yes | — | 9600 | — | Yes | Yes | Validated |
| Icom | IC-7600 | Yes | — | 9600 | CI-V/IP | — | — | Native TCP/IP (see below) |
| Icom | IC-7610 | Yes | — | 9600 | CI-V/IP | — | — | Added v4.65.7 (issue #282); native TCP/IP (see below) |
| Icom | IC-7700 | Yes | — | 19200 | — | Yes | — | Validated |
| Icom | IC-7760 | Yes | — | 9600 | CI-V/IP | Yes | Yes | Native TCP/IP (see below) |
| Icom | IC-7800 | Yes | — | 9600 | — | Yes | Yes | CI-V addr: 6Ah |
| Icom | IC-7850 | Yes | — | 9600 | CI-V/IP | Yes | Yes | Native TCP/IP (see below) |
| Icom | IC-7851 | Yes | — | 9600 | CI-V/IP* | Yes | Yes | Uses IC-7850 driver for network; *select **IC-7850** in TR4W |
| Icom | IC-9100 | Yes | — | 9600 | — | Yes | Yes | Validated |
| Icom | IC-9700 | Yes | — | 9600 | CI-V/IP | Yes | Yes | Validated; native TCP/IP (see below) |
| Kenwood | TS-140 | Yes | Yes | 4800 | — | No | No | |
| Kenwood | TS-440 | Yes | Yes | 4800 | — | No | No | |
| Kenwood | TS-450 | Yes | Yes | 4800 | — | No | No | |
| Kenwood | TS-570 | Yes | Yes | 4800 | — | Yes | Yes | |
| Kenwood | TS-590 | Yes | Yes | 4800 | — | Yes | Yes | Validated |
| Kenwood | TS-690 | Yes | Yes | 4800 | — | — | — | |
| Kenwood | TS-850 | Yes | Yes | 4800 | — | — | — | Validated |
| Kenwood | TS-890 | Yes | Yes | 4800 | Kenwood/Direct | Yes | Yes | Validated |
| Kenwood | TS-940 | Yes | Yes | 4800 | — | — | — | |
| Kenwood | TS-950 | Yes | Yes | 4800 | — | — | — | Validated |
| Kenwood | TS-990 | Yes | Yes | 4800 | — | Yes | Yes | Needs validation |
| Kenwood | TS-2000 | Yes | Yes | 4800 | — | — | — | |
| Ten-Tec | OMNI6 | Yes | — | 9600 | — | — | — | CI-V addr: 04h |
| Ten-Tec | Orion | — | Yes | 57600 | — | — | — | |
| Yaesu | FT-100 | Yes | Yes | 4800 | — | — | — | |
| Yaesu | FT-450 | Yes | Yes | 4800 | — | No | — | |
| Yaesu | FT-736R | — | — | 4800 | — | No | — | |
| Yaesu | FT-747GX | Yes | Yes | 4800 | — | No | — | |
| Yaesu | FT-767 | Yes | — | 4800 | — | No | — | |
| Yaesu | FT-817 | Yes | Yes | 4800 | — | — | — | Behaves like FT-847 |
| Yaesu | FT-840 | Yes | Yes | 4800 | — | No | — | |
| Yaesu | FT-847 | Yes | Yes | 4800 | — | No | — | |
| Yaesu | FT-857 | Yes | — | 4800 | — | — | — | Credit: UA3DPX |
| Yaesu | FT-890 | Yes | Yes | 4800 | — | — | — | Credit: RD4WA |
| Yaesu | FT-891 | Yes | — | 4800 | — | — | — | See issue #218 (ny4i) |
| Yaesu | FT-897 | Yes | — | 4800 | — | No | Yes | Validated; behaves like FT-847 |
| Yaesu | FT-900 | Yes | Yes | 4800 | — | — | — | Behaves like FT-890 |
| Yaesu | FT-920 | Yes | — | 4800 | — | — | — | |
| Yaesu | FT-950 | Yes | Yes | 4800 | — | — | — | |
| Yaesu | FT-990 | Yes | Yes | 4800 | — | — | — | |
| Yaesu | FT-991 | Yes | — | 4800 | — | No | Yes | Validated |
| Yaesu | FT-1000 | Yes | Yes | 4800 | — | — | — | |
| Yaesu | FT-1000D | Yes | Yes | 4800 | — | — | — | |
| Yaesu | FT-1000MP | Yes | Yes | 4800 | — | — | — | Also for the Mark V |
| Yaesu | FT-1200 | Yes | — | 4800 | — | — | — | |
| Yaesu | FT-2000 | Yes | Yes | 4800 | — | — | — | |
| Yaesu | FTDX-3000 | Yes | — | 4800 | — | — | — | |
| Yaesu | FTDX-5000 | Yes | — | 4800 | — | — | — | |
| Yaesu | FTDX-9000 | Yes | Yes | 4800 | — | — | — | |
| Yaesu | FTDX-10 | Yes | Yes | 4800 | — | No| Yes | Validated; HamLib model 1042 |
| Yaesu | FTDX-101 | Yes | Yes | 4800 | — | No| Yes | HamLib model 1040 |
| Yaesu | FTX-1F / FTX-1R | Yes | Yes | 4800 | — | No| Yes | Added v4.147.x (PR #879, Issue #817); HamLib model 1051; `rtYaesu4` 30-byte IF response; split (FT3;/FT2;), DVK, C4FM mode |

**Column notes:**
- **Polling** — TR4W actively polls the radio for frequency/mode updates.
- **PTT via CMD** — Transmit keying is done via the control port command (no separate PTT line required).
- **Network** — Native TCP/IP control over Ethernet or WiFi (no COM port required). Values: **CI-V/IP** (Icom Network Control protocol), **K4 Direct** (Elecraft K4 native TCP), **SmartSDR** (FlexRadio 6000 series). See the protocol-specific sections below for setup details. Radios marked `—` have no native TCP/IP driver — for HamLib network operation via `rigctld`, see the HamLib section.
- **CW by CAT** — CW keying is sent over the control port rather than a hardware keyer line.
- **CW Speed Sync** — TR4W syncs its software CW speed to the radio's front-panel speed control.
- `—` indicates the field is not documented, not supported, or not applicable for that model.

---

## Icom Network Control (Ethernet/WiFi)

The following Icom models support native TCP/IP rig control over Ethernet or WiFi. No COM port or USB cable is required — the radio connects directly to your LAN.

**Supported models:** IC-705, IC-7300, IC-7300 MK2, IC-7600, IC-7610, IC-7760, IC-7850, IC-7851\*, IC-905, IC-9700.

\* The IC-7851 uses the IC-7850 driver — select **IC-7850** in the radio dropdown when configuring an IC-7851 for network control.

**Setup:**
1. Enable the network control function in the radio's menu (refer to your radio's manual).
2. Note the radio's IP address (assigned by DHCP or set statically).
3. In TR4W **Config → Radio**, set **RADIO ONE CONTROL PORT** to the radio's IP address and port, e.g. `192.168.1.50:50001`. Port 50001 is the standard Icom network control port.
4. No COM port entry is required.

**Relevant configuration statements:**
```
RADIO ONE CONTROL PORT = 192.168.1.50:50001
```

---

## FlexRadio 6000 Series (SmartSDR Network API)

The FlexRadio 6000 series (6300, 6400, 6500, 6600, 6700) is supported via the SmartSDR TCP API. TR4W connects directly to the radio, but operates on the slices managed by SmartSDR — **SmartSDR must be running and have at least one slice open.**

**Features:**
- Frequency and mode display for VFO A and VFO B
- Split operation (slice 0 = RX, slice 1 = TX)
- CW keying via SmartSDR's CWX subsystem (no hardware keyer required)
- Alert color on frequency display when SmartSDR is not running or no RX slice exists

**Setup:**
Start SmartSDR and open a slice on the desired band.
In TR4W **Config → Radio**, set the radio type to **FlexRadio 6000**.
Set **RADIO ONE IP ADDRESS** to the radio's IP address.
Set **RADIO ONE CONTROL PORT** to port 4992.
No COM port entry is required.

**Relevant configuration statements:**
```
RADIO ONE = FLEXRADIO 6000
RADIO ONE IP ADDRESS = 192.168.1.100
RADIO ONE CONTROL PORT = 4992
```

Added in TR4W **v4.146.1** (April 2026). See issue [#448](https://github.com/n4af/TR4W/issues/448).

---

## Elecraft K4 (K4 Direct Protocol)

The Elecraft K4 is supported via a native TCP/IP protocol ("K4 Direct") that bypasses HamLib and communicates directly with the K4 over Ethernet or WiFi.

**Setup:**
1. Connect the K4 to your LAN via Ethernet or WiFi.
1. In TR4W **Config → Radio**, set the radio type to **K4**.
1. Set **RADIO ONE IP ADDRESS** to the radio's IP address. You can also click the discover button to let TR4W find any K4s on your network.
1. Set **RADIO ONE CONTROL PORT** to the K4's default port of 9200. Note do not use 9204 or 9205 as that is for radio control programs like SDR-Control or QK4.
1. No COM port entry is required.

This method provides lower latency than HamLib and gives access to K4-specific features.

---
## Kenwood TS890/TS990 TCP Direct Protocol)

The Kenwood TS-890 and TS-990 are supported via a native TCP/IP protocol ("Kenwood Direct") that bypasses serial ports communicates directly with the radio over the network.

**Setup:**
1. Connect the TS890/TS990 to your LAN via Ethernet or WiFi.
1. In TR4W **Config → Radio**, set the radio type to **Kenwood TS-890 or TS-990**.
1. Set **RADIO ONE IP ADDRESS** to the radio's IP address.
1. Set **RADIO ONE CONTROL PORT** to the radio's control port (usually 60000 for the 890 and 50000 for the 990--yes they are different Kenwood).
1. No COM port entry is required.

---
## HamLib (200+ Radios)

HamLib support was added in TR4W **v4.125 (2023)**, providing access to over 200 radio models that are not natively supported by TR4W's built-in drivers.

See [[HamLib Rig Control]] for full setup details, including driver installation and port configuration.

**Quick setup:**
1. In the radio dropdown, select your radio by name, or choose **HamLib-Any** to use a generic HamLib connection.
2. Check **Use HamLib** in the radio configuration dialog.
3. Set the COM port and baud rate to match your radio.
You do need to edit the configuration fiule by hand today to add the HAMLIB ID if it is a radio not in our drop-down. A future change will address that issue.

**Relevant configuration statements:**
```
RADIO ONE USE HAMLIB = TRUE
RADIO ONE HAMLIB ID = <rig_id_number>
```

The HamLib rig ID number for your radio can be found by running `rigctl -l` from a command prompt after installing HamLib.

---

## Radios Supporting CW by CAT

Several radios support sending CW keystrokes and synchronizing CW speed entirely over the CAT/CI-V control port, eliminating the need for a separate hardware keyer connection to the radio.

See [[Radios that Support CWByCAT and SpeedSync]] for the full current list.

Confirmed models include:
- **Elecraft:** K3, KX3, K4
- **Icom:** IC-9100, IC-7300, IC-7300MK2, IC-7410, IC-7700, IC-7760, IC-7800, IC-7850, IC-7851, IC-9700
- **Kenwood:** TS-570, TS-590, TS-890, TS-990
- **Yaesu:** Yaesu does not support this feaure. Setting CW memories and triggering them is the lcosest way to do it but that takes too long...

Refer to the table above for per-model CW by CAT and CW Speed Sync status.
