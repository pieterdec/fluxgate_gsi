# fluxgate_gsi

Read-out and logging software for a Stefan Mayer FL1-100 fluxgate magnetometer on an **Arduino UNO Q**, used for magnetic-field measurements at HITRAP (GSI, Darmstadt) in August–September 2026.

Made by Pieter Deceuninck as part of the GSI ISSP. The web page started from Arduino's *Home Climate Monitoring* example app. The full description, calibration and results are in the internal report.

The repository holds two versions:

- **Original version** (`sketch.ino`, `main.py`, `index.html`, `app.js`, `style.css`): the software that produced the measurement data, last changed 11/09/2026.
- **Proposed version** (`*_proposed` files and `libs/`): a corrected version for a new, differential wiring. **Not tested on hardware.**

`App_old.js` is an earlier web-page script (26/08/2026). It is not used.

---

## Original version

### Hardware

| Part | Details |
|---|---|
| Sensor | Stefan Mayer FL1-100: ±100 µT, 0.1 V/µT, output ±10 V, supply ±12–16 V |
| Divider | three 1 kΩ resistors; the ADC sees 1/3 of the sensor output (measured ratio 3.0007) |
| ADC | Texas Instruments ADS1115 (16 bit) on a Reichelt DEBO module, supplied with 3.3 V, connected over I²C |
| Board | Arduino UNO Q. The STM32 microcontroller runs the sketch; the Linux side runs the Python back end and the web page |

The sensor output goes through the divider to **A0**, which is read single-ended against GND.

- **Only positive fields can be measured** (0 to +100 µT). A negative sensor output puts a negative voltage on A0, which is outside the ADC's allowed input range.
- **The field must be nulled to a small positive value**, for example by orienting the sensor or with a permanent magnet.

### Software parts

| File | Runs on | Does |
|---|---|---|
| `sketch.ino` | microcontroller | sets the ADC to gain 0 and 16 SPS, then loops: read A0, convert to volts, send to Python, wait the set interval |
| `main.py` | Linux side | computes B = 3·V/0.1 µT, time-stamps each sample, writes it to a CSV file and a database, serves the web page and the file pages, runs auto-gain and the file clean-up |
| `index.html`, `app.js`, `style.css` | browser | live chart, recording buttons, sample-interval and gain controls |

**Libraries and Bricks:**
- **Sketch:** `ADS1115-SOLDERED` (Soldered, contains Rob Tillaart's ADS1X15 0.3.1) and `Arduino_RouterBridge`.
- **Python:** the App Lab Bricks *Web UI* and *Database storage (time series)*, plus *Arduino Cloud*, which is optional.
- **Web page:** loads `libs/socket.io.min.js` from the app (part of the App Lab example app, not in this repository). It loads Chart.js and its plugins from the internet (`cdn.jsdelivr.net`).

### Installing

1. Create an app in Arduino App Lab, add the *Web UI* and *Database storage (time series)* Bricks, and install the `ADS1115-SOLDERED` library for the sketch.
2. Put `sketch.ino` in the app's sketch folder, `main.py` in its Python folder, and `index.html`, `app.js`, `style.css` and `favicon.png` in its assets folder.
3. Start the app. To start it automatically when the board is powered, switch on auto-run in App Lab. This did not always work in practice.

### Using it

- **Open the page:** `http://<board-ip>:7000` from a device on the same network as the board, or connected to it directly. The page has no login.
- **Recording:**
  - Every sample is written to a CSV file from the moment the app starts, also without pressing Start. Such a file gets an automatic name, `yyyy_mm_dd_hh_mm_ss.mmm.csv` (orange points in the chart).
  - **Start** begins a named recording (green points).
  - **Stop** and **Clear** end the current file, and recording continues in a new auto-named file. Clear also empties the chart.
  - **Save** protects the current named file from automatic deletion.
- **Sample interval:** 1000 ms after every start. The page accepts 50 ms and more. The real sample period is the interval plus about 66 ms: one conversion of 62.5 ms plus I²C and software time.
- **Gain:** codes 0, 1, 2, 4, 8, 16 = ±6.144 … ±0.256 V. Gain 16 gives 0.234 nT per step and covers 0–7.68 µT.
  - **Auto-gain** re-checks once a minute. It picks the highest gain that keeps the past minute's peak at or below 80 % of the range.
  - Use auto-gain for exploring, not for noise measurements.
- **Files:**
  - Everything is stored in the folder `data` next to `main.py`, on the board.
  - `/files` lists the saved files and `/files/unsaved` the unsaved ones, with download (single or zip), delete and save.
  - Unsaved files are deleted 7 days after creation. They are also deleted oldest-first when the disk is more than 90 % full, until it is below 85 %. Saved files are never deleted automatically.
- **CSV columns:** `timestamp_ms, timestamp_iso, voltage_V, B_field_uT, gain_code`.
  - `timestamp_iso` is UTC, without a time-zone suffix.
  - Voltages and fields are rounded to 6 decimals.
  - Files recorded before 26/08/2026 have no `gain_code` column.

### Known limitations of the original version

- **Positive fields only**, because of the single-ended wiring (see Hardware).
- **The live chart needs internet** on the viewing device, because the chart libraries come from a CDN. Measuring and storing work without internet. If the chart stays empty, give the viewing device internet while it stays on the board's network, or use the files.
- **Auto-named files cannot be saved** from the web page. Download them within 7 days. On the board itself, a file is kept if it is moved out of `data` or marked `"saved": true` in `data/sessions.json`.
- **Intervals above 1 h:** the sketch limits the interval to 1 h, but the page keeps showing the requested value.
- **The board clock** is set over the network when the board starts. A start without network gives wrong time stamps.
- **ADC power loss:** if the ADC loses power, the sketch waits for it without a time-out, and no samples are recorded until it answers again.
- **The `gain_code` label** is the gain Python last sent, not read back from the ADC. After a restart of only the sketch or only Python, the label can be wrong.
- **Arduino Cloud sync** (`B_field`, `voltage`) is in the code. It is only active if the Arduino Cloud Brick is added and configured, and it was never properly tested.

---

## Proposed version (`*_proposed` files) – not tested on hardware

This version corrects the limitations above and is written for a **differential wiring** that measures both field signs. It has not been run on the board. The original files are unchanged.

| Proposed file | Replaces |
|---|---|
| `sketch_proposed.ino` | `sketch.ino` |
| `main_proposed.py` | `main.py` |
| `index_proposed.html` | `index.html` |
| `app_proposed.js` | `app.js` |
| `libs/` (5 files) | – : Chart.js 4.4.4, chartjs-adapter-date-fns 3.0.0, hammer.js 2.0.8, chartjs-plugin-zoom 2.0.1, chartjs-plugin-annotation 3.0.1 (all MIT licence) |

`style.css` is unchanged.

### How to use it

1. Rename the proposed files to the original names; App Lab expects those names.
2. Put the five files from `libs/` in the same `libs` folder as `socket.io.min.js`, next to `index.html`.
3. Wire the sensor for the **differential input** (see the report, "Proposed wiring for the full bipolar range"): A0 = (Vs + 10 V)/6, A1 = 10 V/6 = 1.667 V, so the ADC reads A0 − A1 = Vs/6 = −1.667 … +1.667 V for −100 … +100 µT.
   - With VDD = 3.3 V, A0 reaches 3.333 V at +100 µT, slightly above VDD, so the range ends at about +98 µT.
   - To keep the old single-ended wiring, change `requestADC_Differential_0_1` back to a single-ended read of A0 in the sketch (start gain 0) and set `DIVIDER = 3.0` in `main.py`.

### What changed

1. **Differential wiring.**
   - The sketch reads A0 − A1 and starts at gain 2 (±2.048 V), the smallest range that covers ±1.667 V.
   - `B = DIVIDER · V / 0.1` with `DIVIDER = 6`, i.e. 60 µT per volt.
   - The gain menu shows the step and range in field: gain 2 gives 3.75 nT per step over ±100 µT; gain 16 gives 0.47 nT per step over ±15.4 µT.
2. **Sample interval shown correctly.** The sketch limits the interval to 50 ms … 3 600 000 ms and returns the value it really uses. The page shows that value and warns if the request was changed.
3. **All files can be saved,** auto-named ones included:
   - one by one, or with the new **Save selected** button on `/files/unsaved`;
   - with **Save** on the main page during an auto-recording.
4. **Live chart works without internet.** The chart libraries are served from the board (`libs/`).
5. **ADC time-out.** The sketch waits at most 500 ms for a conversion. If the ADC does not answer, that slot is skipped, the sketch keeps running and the page shows "ADC not answering".
6. **Gain label check.** Every 10 s, Python asks the sketch which gain it uses and corrects the `gain_code` label if they differ.
7. **Warnings on the page.** A red line next to the gain controls shows:
   - "No sample for N s" (after 10 s, or after three intervals if the interval is longer);
   - "ADC not answering".

   `/health` returns the counters and the Arduino Cloud state.
8. **Arduino Cloud.** The mechanism is the same as before. It works only if:
   - the *Arduino Cloud* Brick is added in App Lab with the device ID and secret;
   - a Thing has float variables `B_field` and `voltage`.

   Updates are now limited to one per second, and `/health` shows whether the sync is active and its last error.

The CSV format is unchanged. With the differential wiring, `voltage_V` is A0 − A1.

### Before using it

- Compile the sketch and test it on the board. The proposed sketch has not been compiled.
- Check that the chart appears with the viewing device offline.
- Check that saving an auto-named file works, and that the sample interval shown matches the measured sample period.
