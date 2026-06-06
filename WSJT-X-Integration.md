# WSJT-X Integration

## Overview

TR4W integrates with [WSJT-X](https://wsjt.sourceforge.io/wsjtx.html) for FT8, FT4, and other digital-mode contest logging. TR4W acts as a UDP server that receives decoded callsigns broadcast by WSJT-X, checks each against the contest log for dupe/multiplier status, and sends color highlight instructions back to the WSJT-X decode window. QSOs confirmed in WSJT-X are logged directly into TR4W.

This integration allows a seamless digital contest workflow: WSJT-X handles signal decoding and transmission while TR4W handles the contest log, dupe checking, multiplier tracking, and scoring.

![TR4W and WSJT-X integration screenshot](https://user.xmission.com/~toms/WSJTX-TR4W.png)

*Red indicates a dupe; yellow indicates a multiplier. Colors match whatever the operator has configured in TR4W's Colors window.*

## How It Works

The data flow between the two programs:

1. **WSJT-X decodes signals** and broadcasts each decoded message (callsign, grid, mode, signal report) over UDP.
2. **TR4W receives the broadcast** on the configured port (default 2237) and checks each decoded callsign against the contest log.
3. **TR4W determines status** — new multiplier, already-worked (dupe), or unworked non-multiplier — using the same logic as the main logging window.
4. **TR4W sends highlight colors back** to WSJT-X via the WSJT-X UDP Highlight Callsign message, causing calls to appear color-coded in WSJT-X's Band Activity window.
5. **When WSJT-X logs a QSO** (user clicks OK in WSJT-X's Log QSO dialog), the QSO is sent to TR4W and entered into the contest log.

TR4W also displays decoded callsigns in the TR4W band map.

## Setup Steps

### In TR4W...
* open **Ctrl+J** and confirm `WSJT-X ENABLED` is set to `TRUE` (this is the default).
* Set **WSJT-X MULTICAST GROUP** to `224.0.0.1` for the multi-cast group. Note the value of `WSJT-X BROADCAST PORT` (default: `2237`).
### In WSJT-X...
* Go to **File → Settings → Reporting** tab.
* Set **WSJT-X MULTICAST GROUP** to `224.0.0.1` for the multi-cast group and the port to `2237` (or whatever port you have set in WSJT-X).
* In Outgoing Interfaces, click the drop-down and select the Ethernet option as well. This should set it to loopback and ethernet_NNNNN and loopback_0.
<img width="793" height="647" alt="image" src="https://github.com/user-attachments/assets/7aac7421-45ef-4423-815e-548c57a05751" />

* Check **Accept UDP requests** in WSJT-X.
* If you want to log contest QSOs automatically, be sure to check the log automatically checkbox on the WSJT-X reporting tab as well.

Start both TR4W and WSJT-X. Decoded calls will appear color-coded in WSJT-X's Band Activity window based on their status in the TR4W log.

No additional software or bridges are required — TR4W listens directly on the UDP port. You can freely run both TR4W and JT-Alert (or GridTracker) with WSJT-X if using the multicast address of 224.0.0.1.

## Radio Control via TR4W

WSJT-X can use TR4W's active radio connection for frequency control, eliminating the need to configure a separate CAT connection in WSJT-X. TR4W exposes a TCP server that implements the DXLab Commander protocol, which WSJT-X natively supports.

To enable this:

1. In WSJT-X, go to **File → Settings → Radio** tab.
2. Set **Rig** to `DX Lab Suite Commander`.
3. Set **CAT Control** to `TCP`.
4. Set the address to `127.0.0.1`.
5. Set the port to the value of `RADIO TCP SERVER PORT` in TR4W (default: `52002`).
6. Click **Test CAT** to verify the connection.

WSJT-X will now follow TR4W's radio for frequency information, and TR4W will relay frequency change commands from WSJT-X to the radio.

## Configuration Statements

These parameters are set in `tr4w.ini` (opened via **Ctrl+J**).

### WSJT-X ENABLED

**Default:** `TRUE`

When true, TR4W will offer the UDP server on the WSJT-X Broadcast Port. This option allows one to set this to false so TR4W does not interfere with JT-Alert or other listeners on the broadcast port. It also saves TR4W from processing commands if there is no need for it to do so.

### WSJT-X BROADCAST PORT

**Default:** `2237`

When running with an integrated WSJT-X instance, this is the UDP port on which TR4W listens for broadcasts from WSJT-X. If you change this from the default, you have to ensure the corresponding entry is changed on the WSJT-X Settings...Reporting tab under UDP Server. This will also work to accept broadcasts for the JT-Alert Last QSO API (but not at the same time as WSJT-X to avoid duplicate log entries).

### WSJT-X SEND HIGHLIGHTS

**Default:** `TRUE`

When TRUE, as CQ messages are decoded in WSJT-X, the call is highlighted in the QSOB4 or MULT colors based on the callsign's status in the TR4W log. This can be set to FALSE if a user would prefer to use the native WSJT-X colors such as when using the GENERAL LOG.

### RADIO TCP SERVER PORT

**Default:** `52002`

This is the port that TR4W listens for input to interact with the radio it is controlling. This implements the DXLab Commander protocol so OTHER programs may control the radio TR4W is using. Note this is NOT a connection to allow TR4W to control a radio via DXLab's Commander. This is an inbound connection mainly for WSJT-X to control TR4W's current radio.

## JT-Alert Compatibility

The `WSJT-X BROADCAST PORT` also accepts broadcasts from [JT-Alert](https://hamapps.com/JT-Alert/)'s Last QSO API. Set the same port number in JT-Alert's settings to have TR4W receive QSO data from JT-Alert.

## Tips

- Set `WSJT-X SEND HIGHLIGHTS = FALSE` when using the **GENERAL LOG** contest mode. In that context, TR4W's dupe logic does not apply and it is better to let WSJT-X use its own native callsign colors.
- The highlight colors sent by TR4W to WSJT-X use whatever dupe and multiplier colors are configured in TR4W's **Colors** window (opened via the menu or keyboard shortcut). Customize those colors there, not in WSJT-X.
- For technical details on the WSJT-X UDP protocol that TR4W implements (message types, binary format, schema versioning), see [[WSJT-X UDP Interface API]].
