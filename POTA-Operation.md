# POTA Operation

TR4W supports Parks on the Air (POTA) activations with park-name lookup, multi-park (2fer / Nfer) entry, and a second-operator repeat helper.

This page covers the POTA-specific workflow. For general program operation see [[Program Windows and Hot Keys]].

---

## Selecting the POTA contest

In the contest dialog (or `CONTEST =` configuration statement), select **POTA**. The exchange and scoring rules are pre-configured for POTA activations.

When POTA is the active contest, two extra items appear in the **Tools / Commands** menu:

- **Download POTA Parks** — fetches the current parks database from pota.app.
- **Repeat POTA Parks (2nd Op)** — `Ctrl+T`. See [#second-operator-repeat](#second-operator-repeat) below.

These items are hidden entirely when POTA is not the active contest.

---

## One-time setup

### 1. Set your park

Set the reference of the park you are activating. This is used to derive country prefixes for digits-only park entries and is exported as `MY_SIG_INFO` and `MY_POTA_REF` in the ADIF.

```
MY PARK = US-0663
```

`MY PARK` is a normal configuration statement and can be set from the Ctrl+J configuration window or by editing the `.cfg` / `tr4w.ini` file directly.

### 2. Download the parks database

From the **Tools** menu, choose **Download POTA Parks**. TR4W fetches `all_parks_ext.csv` from `https://pota.app/all_parks_ext.csv` and saves it as `pota_parks.csv` in the TR4W program directory.

The download runs in the background. When it finishes, TR4W loads the database and enables park-name display.

You can re-download at any time to pick up new parks.

---

## Logging a single-park QSO

In the exchange window, type the RST and the park reference:

```
59 US-1274
```

TR4W normalizes the park reference automatically:

| Input | Normalized to |
|-------|---------------|
| `US-1274` | `US-1274` (already canonical) |
| `US1274` | `US-1274` (insert hyphen) |
| `1274` | `US-1274` (prepend country from `MY PARK`) |
| `59` | (rejected as RST, not a park) |

Once a valid park reference is recognized, the park's full name is displayed alongside the exchange.

---

## 2fer / 3fer / Nfer (multi-park entry)

When the worked station is activating two or more parks at once ("Nfer"), enter all park references in the same exchange — separated by spaces:

```
57 US-0663 US-1234            (2fer)
57 US-0663 US-1234 US-5678    (3fer)
```

When you press **Enter**:

1. The first park logs a QSO in the normal way.
2. Each remaining park is auto-logged as an additional QSO on the same Enter press — same callsign, same band/mode, same RST, but a **different park reference** in the exchange.
3. No extra keypress is required and the exchange window does not refill between QSOs.

The status-bar label correctly shows "2fer", "3fer", etc. based on the total number of parks parsed.

Each leg carries its own `SRX_STRING` in the ADIF export — so each QSO reports its specific park, not the combined original string.

This is the same mechanism used for [[County-Line Operation]].

---

## Second-Operator Repeat

When two operators take turns at the same radio, the second operator typically logs the **same parks** with a **new callsign**. Pressing **Ctrl+T** (or selecting **Commands → Repeat POTA Parks (2nd Op)**) pre-fills the exchange window with the park references from the last logged POTA QSO.

Workflow:

1. Operator A logs a QSO: `57 US-0663 US-1234`.
2. Operator B takes the chair.
3. Press **Ctrl+T**. The exchange window shows `57 US-0663 US-1234` (or your RST). The callsign window is left blank.
4. Type the new station's callsign and press Enter. Both parks log against the new callsign.

This is purely a typing-saver — it doesn't change scoring, dupe-checking, or any other QSO logic.

---

## ADIF export

The POTA-specific ADIF fields written on export are:

| Field | Source | Notes |
|-------|--------|-------|
| `MY_SIG_INFO` | `MY PARK` | Your activating park |
| `MY_POTA_REF` | `MY PARK` | Your activating park (POTA-standard field) |
| `SRX_STRING` | normalized park ref | Per-QSO; in 2fer/Nfer each leg gets its own value |
| `SIG_INFO` / `POTA_REF` | the worked park | When entered in the exchange |

POTA ADIF support is from Issue [#877](https://github.com/n4af/TR4W/issues/877).

---

## Related

- [[County-Line Operation]] — same multi-entry mechanism for state QSO parties
- [[Supported Contests]] — full contest list
- [[Configuration Statements]] — full statement reference (note: `MY PARK` is not yet catalogued there)

## Implementation notes

- Issue [#864](https://github.com/n4af/TR4W/issues/864) — POTA parks database download and lookup
- Issue [#877](https://github.com/n4af/TR4W/issues/877) — POTA ADIF import/export
- Issue [#885](https://github.com/n4af/TR4W/issues/885) — one Enter press = N QSOs for multi-park
