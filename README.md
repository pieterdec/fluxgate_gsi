## Proposed version (`*_proposed` files) – not tested on hardware

Next to the files that were used for the measurements at GSI (August–September 2026), this repository contains a corrected version of the software. It has **not been run on the board**. The files with the original names (`sketch.ino`, `main.py`, `index.html`, `app.js`, `style.css`) are unchanged and describe the software that produced the measurement data.

| Proposed file | Replaces | Notes |
|---|---|---|
| `sketch_proposed.ino` | `sketch.ino` | microcontroller sketch |
| `main_proposed.py` | `main.py` | Python back end |
| `index_proposed.html` | `index.html` | web page |
| `app_proposed.js` | `app.js` | web page logic |
| `libs/` (5 files) | – | Chart.js 4.4.4, chartjs-adapter-date-fns 3.0.0, hammer.js 2.0.8, chartjs-plugin-zoom 2.0.1, chartjs-plugin-annotation 3.0.1 (all MIT licence) |

`style.css` is unchanged.

### How to use it

1. Rename the proposed files to the original names; App Lab expects those names.
2. Put the five files from `libs/` in the same `libs` folder as `socket.io.min.js`, next to `index.html`.
3. Wire the sensor for the **differential input** (see the report, section "Proposed wiring for the full bipolar range"): A0 = (Vs + 10 V)/6, A1 = 10 V/6 = 1.667 V, so the ADC reads A0 − A1 = Vs/6 = −1.667 … +1.667 V for −100 … +100 µT.
   To keep the old single-ended wiring instead, change `readADC_Differential_0_1` back to `readADC(0)` in the sketch (start gain 0) and set `DIVIDER = 3.0` in `main.py`.

### What changed

1. **Differential wiring.**
   - The sketch reads A0 − A1 and starts at gain 2 (±2.048 V), the smallest range that covers ±1.667 V.
   - `B = DIVIDER · V / 0.1` with `DIVIDER = 6`, i.e. 60 µT per volt. Before, this was hard-coded as `3 · V / 0.1`.
   - The gain menu shows the step and range in field: gain 2 gives 3.75 nT per step over ±100 µT; gain 16 gives 0.47 nT per step over ±15.4 µT.
2. **Sample interval shown correctly.**
   - The sketch limits the interval to 50 ms … 3 600 000 ms (1 h) and returns the value it really uses.
   - The page shows that value and warns if the request was changed. Before, a request of e.g. 10 h was shown as 10 h while the sketch used 1 h.
3. **All files can be saved.** Auto-named files (`yyyy_mm_dd_hh_mm_ss.mmm.csv`) can now be saved too:
   - one by one, or with the new **Save selected** button on `/files/unsaved`;
   - with **Save** on the main page during an auto-recording.
4. **Live chart works without internet.** The chart libraries are served from the board (`libs/`) instead of `cdn.jsdelivr.net`.
5. **ADC time-out.** The sketch waits at most 500 ms for a conversion. Before, it waited forever if the ADC stopped answering, for example after losing power. Now that slot is skipped, the sketch keeps running and the page shows "ADC not answering".
6. **Gain label check.** Every 10 s, Python asks the sketch which gain it uses and corrects the `gain_code` label if they differ, for example after the sketch restarted while Python kept running.
7. **Warnings on the page.** A red line next to the gain controls shows:
   - "No sample for N s" (after 10 s, or after three intervals if the interval is longer);
   - "ADC not answering".

   `/health` returns the counters and the Arduino Cloud state.
8. **Arduino Cloud.** The mechanism is the same as before. It works only if:
   - the *Arduino Cloud* Brick is added in App Lab with the device ID and secret;
   - a Thing has float variables `B_field` and `voltage`.

   Updates are now limited to one per second, and `/health` shows whether the sync is active and its last error.

The CSV format is unchanged: `timestamp_ms, timestamp_iso, voltage_V, B_field_uT, gain_code`. With the differential wiring, `voltage_V` is A0 − A1.
