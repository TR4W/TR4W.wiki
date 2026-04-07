# YCCC SO2R+ Box Testing

This document is the test plan for the YCCC SO2R+ box integration (Issue #61).
The tester should work through each section in order, noting pass/fail and any observations.

---

## Prerequisites

- YCCC SO2R+ box connected via USB
- TR4W built from the `Issue61-YCCC` branch
- Two radios connected and working in TR4W
- Debug logging enabled: add `DEBUG LOG LEVEL = DEBUG` to `settings/tr4w.ini`
- Log file location: `tr4w/target/tr4w.log`

---

## 1. Device Open

**Config:** Add `YCCC SO2R ENABLE = TRUE` to your `.cfg` file or `settings/tr4w.ini`.

**Steps:**
1. Start TR4W with the YCCC box plugged in.
2. Open `tr4w.log`.

**Expected log entries (in order):**
```
info  TR4WDebugLog  - Opening YCCC SO2R box
debug uYCCCSO2R     - YCCC opening device
debug uYCCCSO2R     - YCCC device found at HID index N
debug uYCCCSO2R     - YCCC write thread started
debug uYCCCSO2R     - YCCC TX: cmd=$30 val=$00   (SO2R state = TX1/RX1)
debug uYCCCSO2R     - YCCC TX: cmd=$11 val=$19   (CW speed = 25 wpm)
debug uYCCCSO2R     - YCCC TX: cmd=$12 val=$00   (keyer config)
debug uYCCCSO2R     - YCCC read thread started
debug uYCCCSO2R     - YCCC opened successfully (overlapped I/O)
```

**Also expected:** The box should echo back each init command (visible as RX lines in the log).

| Check | Result |
|-------|--------|
| "YCCC device found" appears in log | |
| "YCCC opened successfully" appears in log | |
| Three init TX commands appear | |
| Box echoes commands back (RX lines) | |

---

## 2. Device Open — Box Not Connected

**Steps:**
1. Unplug the YCCC box.
2. Start TR4W with `YCCC SO2R ENABLE = TRUE`.
3. Check log.

**Expected:**
```
info  TR4WDebugLog  - Opening YCCC SO2R box
warn  TR4WDebugLog  - YCCC SO2R box not found or failed to open
```
TR4W should start normally — no crash.

| Check | Result |
|-------|--------|
| TR4W starts without crash | |
| Warning message appears in log | |

---

## 3. TX Switching (SO2R Radio Swap)

**Steps:**
1. Start TR4W with both radios active and YCCC box connected.
2. Press the radio swap key (or use Alt-D / configured swap key).
3. Check log and observe box LEDs/relays.

**Expected log (swap to Radio 2):**
```
debug uYCCCSO2R - YCCC SO2R state -> radio 2 (state=$03)
debug uYCCCSO2R - YCCC TX: cmd=$30 val=$03
```

**Expected log (swap back to Radio 1):**
```
debug uYCCCSO2R - YCCC SO2R state -> radio 1 (state=$00)
debug uYCCCSO2R - YCCC TX: cmd=$30 val=$00
```

| Check | Result |
|-------|--------|
| TX switches to Radio 2 relay on swap | |
| TX switches back to Radio 1 on swap | |
| No program hang or "Not Responding" | |
| Log shows correct state values ($00 / $03) | |

---

## 4. RX Switching via OTRSP Commands

For each sub-test, assign the corresponding command as a function key message using the TR4W command syntax.
For example, to assign OTRSP=RX1 to F2, set the F2 message to:

```
<03>OTRSP=RX1<04>
```

where `<03>` and `<04>` are literal ASCII control characters entered in the TR4W message editor as `^C` and `^D` (hold Ctrl and press C or D).

**Test each key and check the log and box behaviour:**

### 4a. OTRSP=RX1 (always hear Radio 1)

**Expected log:**
```
debug uYCCCSO2R - YCCC RX mode: rx2=False stereo=False (state=$00 or $01)
debug uYCCCSO2R - YCCC TX: cmd=$30 val=...
```
Box RX relay should switch to Radio 1 audio.

| Check | Result |
|-------|--------|
| Box switches RX to Radio 1 | |
| TX relay unchanged | |

### 4b. OTRSP=RX2 (always hear Radio 2)

**Expected log:**
```
debug uYCCCSO2R - YCCC RX mode: rx2=True stereo=False
```
Box RX relay should switch to Radio 2 audio.

| Check | Result |
|-------|--------|
| Box switches RX to Radio 2 | |
| TX relay unchanged | |

### 4c. OTRSP=RXA (follow active/TX radio)

With Radio 1 active: RX should go to Radio 1.
With Radio 2 active: RX should go to Radio 2.

| Check | Result |
|-------|--------|
| RX follows active radio correctly | |

### 4d. OTRSP=RXI (hear inactive radio)

With Radio 1 active: RX should go to Radio 2.
With Radio 2 active: RX should go to Radio 1.
Useful for monitoring the S&P radio while running on the other.

| Check | Result |
|-------|--------|
| RX switches to inactive radio | |
| TX relay unchanged | |

---

## 5. Stereo Mode

Add to a function key: `<03>TOGGLESTEREOPIN<04>`

**Steps:**
1. Press the TOGGLESTEREOPIN key.
2. Check log and box behaviour.

**Expected log:**
```
debug uYCCCSO2R - YCCC stereo=True (state=$04 or $07)
debug uYCCCSO2R - YCCC TX: cmd=$30 val=...
```
Both radio audio channels should be audible simultaneously.

Press again to toggle back to mono.

**Also test:** `<03>OTRSP=STEREO<04>` directly — should produce the same result.

| Check | Result |
|-------|--------|
| Stereo mode activates (both radios audible) | |
| Second press returns to mono | |
| OTRSP=STEREO also works | |

---

## 6. CW Keying

**Steps:**
1. Set a CW message on a function key, e.g. `F1 = CQ TEST N0CALL N0CALL`
2. Press F1.
3. Check log and listen for CW output from box.

**Expected log:**
```
debug uYCCCSO2R - YCCC CW buffer: "CQ TEST N0CALL N0CALL"
debug uYCCCSO2R - YCCC CW send char: C
debug uYCCCSO2R - YCCC TX: cmd=$13 val=$43
debug uYCCCSO2R - YCCC keyer event: 1        (END_CHAR)
debug uYCCCSO2R - YCCC CW send char: Q
... (one char at a time)
debug uYCCCSO2R - YCCC keyer event: 2        (IDLE - message complete)
```

| Check | Result |
|-------|--------|
| CW is sent via box keyer (not computer LPT/WinKey) | |
| Characters advance one at a time | |
| IDLE event fires at end of message | |

---

## 7. CW Speed Control

**Steps:**
1. Use Ctrl-PgUp / Ctrl-PgDn (or configured speed keys) to change CW speed.
2. Check log.

**Expected log:**
```
debug uYCCCSO2R - YCCC CW speed 28 wpm
debug uYCCCSO2R - YCCC TX: cmd=$11 val=$1C
```

| Check | Result |
|-------|--------|
| Speed changes reflected on box | |
| Keyer sends at new speed | |

---

## 8. CW Abort (Escape)

**Steps:**
1. Start a long CW message.
2. Press Escape to abort mid-message.
3. Check log.

**Expected log:**
```
debug uYCCCSO2R - YCCC CW flush
debug uYCCCSO2R - YCCC TX: cmd=$15 val=$00    (KEYER_ABORT)
```

| Check | Result |
|-------|--------|
| CW stops immediately on Escape | |
| KEYER_ABORT command sent | |

---

## 9. Clean Shutdown

**Steps:**
1. Exit TR4W normally.
2. Check log.

**Expected log:**
```
debug uYCCCSO2R - YCCC read thread: stop requested
debug uYCCCSO2R - YCCC read thread stopped
debug uYCCCSO2R - YCCC write thread stopped
debug uYCCCSO2R - YCCC closed
```

| Check | Result |
|-------|--------|
| Both threads stop cleanly | |
| No hang on exit | |

---

## 10. Paddle Interrupt

**Steps:**
1. Start sending a long CW message via function key.
2. While message is sending, use the box's paddle to send a character.

**Expected log:**
```
debug uYCCCSO2R - YCCC paddle interrupt - CW buffer cleared
```
The queued message should stop and the paddle takes over.

| Check | Result |
|-------|--------|
| Paddle interrupts queued message | |
| Buffer clears correctly | |

---

## Notes / Observations

_Use this space to record anything unexpected._

```
Date tested:
TR4W version:
Box firmware version (if known):
Radio 1:
Radio 2:

Observations:
```
