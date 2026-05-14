# County-Line Operation

In state QSO parties, an operator located on the boundary line between two (or more) counties can offer each county as a separate QSO to the other station. TR4W supports logging multi-county QSOs from a single exchange entry — one Enter press produces one QSO per county.

This page describes how to enter and log county-line QSOs.

---

## Which contests support it?

The county-line feature is enabled on a per-contest basis via the `CountyLineAllowed` flag in `VC.pas`. As of v4.147.07 the following contests have it enabled:

- **CQP** — California QSO Party
- **FLORIDA QSO PARTY** (FCG-FQP)
- **MICH QSO PARTY**
- **MINN QSO PARTY**
- **MISSOURI QSO PARTY**
- **NC QSO PARTY**
- **OHIO QSO PARTY**
- **TEXAS QSO PARTY**
- **WISCONSIN QSO PARTY**
- **TENNESSEE QSO PARTY**
- **COLORADO QSO PARTY**
- **PA QSO PARTY**
- **IN QSO PARTY**

If a contest is not listed, only the first county in the exchange will be accepted and the rest will be discarded.

---

## How to enter a county-line exchange

In the exchange window, enter the RST followed by the county abbreviations. Counties may be separated either by a forward slash or by a space:

```
59 DAL/BAY        (slash-separated)
59 DAL BAY        (space-separated)
59 DAL/BAY/COL    (three counties)
```

TR4W validates each abbreviation against the contest's domestic file (e.g. `missouri_cty.dom`). Invalid abbreviations are ignored.

When you press **Enter**:

1. The first valid county logs a QSO in the normal way.
2. Each remaining county is auto-logged as an additional QSO on the same Enter press — same callsign, same band/mode, same RST, but a **different county** in the exchange.
3. No extra keypress is required and the exchange window does not refill between QSOs.

---

## Serial numbers and SRX_STRING

For contests that use serial numbers, all legs of a county-line QSO share the **same transmitted serial number** (fixed in Issue #892). The other station hears one serial, not three.

Each logged QSO carries its own per-QSO `SRX_STRING` in the ADIF export (Issue #889) — so each leg reports its specific county, not the combined original string. If you logged `59 DAL/BAY`, the ADIF will contain two QSOs with `SRX_STRING: DAL` and `SRX_STRING: BAY` respectively.

---

## Multi-county QSO from a rover or expedition

If you are the rover/expedition station operating on a county line, set your own location using the contest's standard configuration (typically `MY STATE = MO` or similar). The county-line mechanism only applies to **received** exchanges — i.e. when the station you're working is on a county line.

For rover-style operation where **you** move between counties, simply update your own QTH/county between locations. See the contest sponsor's rules for whether rover and county-line modes can be combined.

---

## Related

- [[POTA Operation]] — the same one-Enter-equals-N-QSOs mechanism is used for POTA 2fer/Nfer park activations.
- [[Supported Contests]] — full contest list.

## Implementation notes

- Issue [#885](https://github.com/n4af/TR4W/issues/885) — original county-line bridging and N-fer support
- Issue [#889](https://github.com/n4af/TR4W/issues/889) — per-QSO `SRX_STRING` in ADIF
- Issue [#892](https://github.com/n4af/TR4W/issues/892) — shared serial across county-line legs
- Issue [#895](https://github.com/n4af/TR4W/issues/895) — exchange parser no longer treats a county-line entry as a callsign update
