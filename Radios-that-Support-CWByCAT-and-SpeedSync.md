# Radios that Support CW by CAT and CW Speed Sync

TR4W can send CW over the same CAT/CI-V interface it uses to read the radio's frequency and mode ("**CW by CAT**"), and it can keep the program's CW speed in sync with the radio's built-in keyer ("**CW Speed Sync**"). These two features are gated independently per radio model.

This page lists which radios have each feature enabled. The lists below are taken directly from the `RadioSupportsCWByCAT` and `RadioSupportsCWSpeedSync` sets in `LOGRADIO.PAS` (procedure `InitRadios`) — these are the sets the program uses at runtime to decide whether to attempt the feature.

This feature is enablewd in TR4W by using the Configuration option RADIO ONE CW BY CAT = TRUE. You can also implement it on RADIO TWO by setting RADIO TWO CW BY CAT to true.

Set the option CW SPEED SYNC to true to have the radio follow the CW speed set in the program.

> **Last refreshed against code:** v4.147.07 (May 2026).

---

## CW by CAT

When enabled, TR4W sends CW characters as CAT commands to the radio, and the radio generates the keying. **No external keyer or hardware keying line is required** for these models.

| Manufacturer | Models with CW by CAT |
|---|---|
| Elecraft | K2, K3, KX3, K4 |
| Icom | IC-705, IC-7100, IC-7300, IC-7300 MK2, IC-7410, IC-7600, IC-7610, IC-7700, IC-7760, IC-7800, IC-7850, IC-7851, IC-9100, IC-9700, IC-905 |
| Kenwood | TS-480, TS-570, TS-590, TS-850, TS-990, TS-2000 |
| FlexRadio | 6000 series (via SmartSDR CWX) |
| Ten-Tec | Orion |

Radios not in this list either don't support keying-via-CAT or it has not been validated in TR4W — use a WinKeyer, a parallel-port keyer, or a serial-port RTS keying line instead.

---

## CW Speed Sync

When enabled, TR4W and the radio's keyer track the same speed. This matters when you sometimes send with the program and sometimes with the radio's paddle — without sync, your paddle speed would not match what the program is sending.

(WinKeyer users typically don't need this: the paddle plugs into the WinKeyer, so program and paddle are inherently the same speed.)

| Manufacturer | Models with CW Speed Sync |
|---|---|
| Elecraft | K2, K3, K4 |
| Icom | IC-705, IC-718, IC-746, IC-746PRO, IC-756PROII, IC-756PROIII, IC-910, IC-7100, IC-7200, IC-7300, IC-7300 MK2, IC-7410, IC-7600, IC-7610, IC-7700, IC-7760, IC-7800, IC-7850, IC-7851, IC-9100, IC-9700, IC-905 |
| Kenwood | TS-480, TS-570, TS-590, TS-850, TS-990, TS-2000 |
| Yaesu | FT-450, FT-710, FT-891, FT-950, FT-991, FT-1200, FT-2000, FTDX-3000, FTDX-5000, FTDX-9000, FTDX-10, FTDX-101, FTX-1F/FTX-1R |
| FlexRadio | 6000 series |
| Ten-Tec | Orion |

---

## Notes on naming

The radio model names above match the enum identifiers used inside TR4W (`VC.pas`). In practice:

- **K3** covers both the K3 and K3S — they're indistinguishable to TR4W.
- **TS-590** covers the TS-590S and TS-590SG.
- **FTX-1F** and **FTX-1R** share the same TR4W driver (`rtYaesu4`, HamLib model 1051, 30-byte IF response).

If a radio is not listed and you believe it should be, please open an issue at [https://github.com/n4af/TR4W/issues](https://github.com/n4af/TR4W/issues).

## Related

- [[Supported Transceivers]] — full radio table including baud rates and CI-V addresses
- [[Radio Commands needed for TR4W Support]] — what TR4W needs from a radio's CAT protocol
- [[TR4W Feature to Radio Feature Matrix]] — feature support matrix
