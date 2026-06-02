# Interface Circuits

This page covers the suggested hardware interface circuits for CW keying, PTT, and band switching in TR4W, including serial port and parallel port wiring.

*Source: TR4W Reference Manual v4.01, Section 0.20 / 1.1.1 — [TR4W Reference Manual PDF](https://tr4w.net/TR4W_Reference_Manual_4.01.pdf)*

---

## Serial Port Pinout

### Standard TNC / Radio / Network Wiring (Data Lines)

| DB-25 Pin | DB-9 Pin | Signal |
|-----------|----------|--------|
| 2 | 3 | Serial output from CPU |
| 3 | 2 | Serial input to CPU |
| 7 | 5 | Ground |

### CW and PTT Output Wiring

| DB-25 Pin | DB-9 Pin | Signal |
|-----------|----------|--------|
| 20 | 4 | CW key output (use Circuit A) |
| 4 | 7 | PTT out (use another Circuit A) |
| 7 | 5 | Ground |

*Source: TR4W Reference Manual v4.01, page 28 — [TR4W Reference Manual PDF](https://tr4w.net/TR4W_Reference_Manual_4.01.pdf)*

---

## CW Interface Jumper Notes

Some TNCs or radio interfaces may require one or both of the following jumpers to work properly. These jumpers are applied on the TNC/radio side of the serial interface cable, not on the computer side:

- **DB-25:** Connect pin 6 to pin 8; connect pin 4 to pin 5.
- **DB-9:** Connect pin 1 to pin 6; connect pin 4 to pin 7.

It has also been reported that some rigs — notably the **Kenwood TS-870** — require that the CTS and RTS lines be carried between the rig and the computer. On a DB-25 these are pins 4 and 5; on a DB-9 they are pins 7 and 8.

*Source: TR4W Reference Manual v4.01, page 28 — [TR4W Reference Manual PDF](https://tr4w.net/TR4W_Reference_Manual_4.01.pdf)*

---

## Circuit A: Serial Port CW and PTT

Circuit A is a standard opto-isolator keying circuit for serial port CW and PTT output. Refer to the [TR4W Reference Manual v4.01 PDF](https://tr4w.net/TR4W_Reference_Manual_4.01.pdf) (page 29) for the schematic diagram.

---

## Parallel Port Pinout

If you are still using parallel ports for control, you will have to download the INPOUT32.DLL driver and place it in the same directory as TR4W.EXE. 
The installer no longer includes inpout32.dll — the component several antivirus engines flagged as a "vulnerable driver," which is what caused some browsers and antivirus tools to block the download. Serial, USB, and network keying and rig control are completely unaffected. If you use direct parallel-port (LPT) keying, footswitch, paddle, or band-data output, you now supply inpout32.dll yourself: download it from highrez.co.uk and place it in the same folder as tr4w.exe. If you have an LPT port configured but the file isn't present, TR4W now shows a reminder and keeps running, instead of failing to start.

The following table lists the DB-25 parallel port pin assignments used by TR4W for band output, DVK outputs, paddle inputs, PTT, and CW keying.

| DB-25 Pin | Signal |
|-----------|--------|
| 1 | Strobe. Goes to emitter of all Circuit B transistors. |
| 2 | External relay band output bit 0 (see `RADIO ONE BAND OUTPUT PORT` or DVK abort). |
| 3 | DVK output #1 (positive-going pulse — see `DVK PORT`). |
| 4 | DVK output #2 |
| 5 | DVK output #3 |
| 6 | DVK output #4 |
| 7 | External relay band output bit 1 / DVK output #5 |
| 8 | External relay band output bit 2 / DVK output #6 |
| 9 | External relay band output bit 3 |
| 12 | Dit paddle contact input. Connect a 10K pull-up resistor between this pin and pin 14. |
| 13 | Dah paddle contact input. Connect a 10K pull-up resistor between this pin and pin 14. |
| 14 | +5 V pull-up. If using the paddle or foot switch inputs, connect 10K pull-up resistors between this pin and the paddle or foot switch inputs (one resistor per input). Pin 14 can also be used to control an external relay to switch between two transmitters — see `RELAY CONTROL PORT`. |
| 15 | Foot switch input. See `FOOT SWITCH PORT` for more information. |
| 16 | PTT output. Use separate Circuit B; goes to 1K resistor. |
| 17 | CW output. Use separate Circuit B; goes to 1K resistor. |
| 18 | Ground for CW and PTT (connect to rig). |
| 25 | Ground for paddle. |

*Source: TR4W Reference Manual v4.01, page 30 — [TR4W Reference Manual PDF](https://tr4w.net/TR4W_Reference_Manual_4.01.pdf)*

---

## Circuit B: Parallel Port CW and PTT

Circuit B is used for parallel port CW and PTT keying. The TR4W Reference Manual also includes a two-page detailed adapter design from N0SS for parallel port CW/PTT keying and paddle input for the internal keyer.

Refer to the [TR4W Reference Manual v4.01 PDF](https://tr4w.net/TR4W_Reference_Manual_4.01.pdf) (pages 31–33) for the Circuit B schematic and the N0SS adapter schematic diagrams.
