# External Logger Integration

## Overview

TR4W can send logged QSOs in real time to an external general-purpose logging program via TCP/IP. This allows contest QSOs to flow automatically into a station's permanent log without any manual export or import steps.

Currently, **DXKeeper** is fully implemented. Support for ACLog and HRD is planned but not yet active as of this writing.

## DXKeeper Setup

[DXKeeper](https://www.dxlabsuite.com/dxkeeper/) is the logging component of the DXLab Suite. When TR4W external logger integration is enabled, each QSO logged in TR4W is immediately sent to DXKeeper over a TCP connection.

1. **Enable DXKeeper's TCP server.** In DXKeeper, go to **Config → Connections** and enable the TCP server. Note the port number it is listening on.
2. **Open TR4W configuration** with **Ctrl+J**.
3. Set `EXTERNAL LOGGER ENABLED` to `TRUE`.
4. Set `EXTERNAL LOGGER` to `DXKeeper`.
5. Set `EXTERNAL LOGGER ADDRESS` to `127.0.0.1` if DXKeeper is running on the same computer, or the IP address of the DXKeeper computer if it is on another machine on the network.
6. Set `EXTERNAL LOGGER PORT` to the port number from DXKeeper's TCP server configuration.
7. **Restart TR4W.** From this point on, each QSO logged in TR4W will be automatically sent to DXKeeper.

## Configuration Statements

These parameters are set in `tr4w.ini` (opened via **Ctrl+J**).

### EXTERNAl LOGGER ENABLED

**Default:** `FALSE`

If TRUE, then contacts are sent directly to the external logging program via a TCP/IP interface. Note loggers that use the N1MM UDP ContactInfo messages can be used by just enabling UDP Broadcasts for the Contact (see below).

### EXTERNAl LOGGER

**Default:** `None`

The external logger type (currently DXKeeper, ACLog and HRD but ACLog and HRD are not yet implemented).

Valid values:
- `DXKeeper` — fully implemented
- `ACLog` — not yet implemented
- `HRD` — not yet implemented

### EXTERNAl LOGGER ADDRESS

**Default:** `127.0.0.1`

IP address of the external logger computer.

Use `127.0.0.1` when the external logger is running on the same computer as TR4W. Use the computer's LAN IP address (e.g., `192.168.1.20`) when the logger is on a different machine.

### EXTERNAl LOGGER PORT

**Default:** `0`

TCP/IP port number used to connect to the external logger socket.

Set this to the port number that DXKeeper (or your chosen logger) is listening on. The default of `0` means no connection will be attempted. DXKeeper's default TCP server port is typically configured in DXKeeper's own settings — check DXKeeper's Config → Connections panel for the actual value.

## Alternative: UDP Contact Broadcasts

For external loggers that support the N1MM UDP ContactInfo protocol, the TCP interface described above is not required. Instead, enable `UDP BROADCAST CONTACT INFO` and the logger will receive QSOs over UDP just as it would from N1MM Logger+.

This approach is particularly useful for logging programs or utilities that have built-in N1MM UDP support, such as the [N1MM to DXKeeper Gateway](https://ny4i.com/n1mm-dxkeeper-gateway/). It also has the advantage of being a fire-and-forget broadcast — TR4W does not need to maintain a persistent TCP connection to the logger.

See [[UDP Broadcasts]] for full configuration details.

## Delete and Edit Sync

When a QSO is deleted or edited in TR4W, TR4W sends a `DeleteQSO` UDP broadcast followed by a re-add of the (revised) QSO. This keeps the external logger's log in sync with TR4W when corrections are made during the contest.

Note that this sync mechanism uses UDP broadcasts (not the TCP connection), so `UDP BROADCAST CONTACT INFO` must be enabled for delete and edit sync to work alongside the TCP logger integration.
