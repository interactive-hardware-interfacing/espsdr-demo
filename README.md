# espsdr-demo

A browser demo that turns a **Seeed XIAO ESP32-C3** into a 2.4 GHz
software-defined radio: live power spectrum, scrolling waterfall, and a raw
I/Q scatter plot — all over Web Serial, no install, no server.

**Live page:** <https://interactive-hardware-interfacing.github.io/espsdr-demo/>
· **Try without hardware** runs the whole page against a built-in simulator.

Part of [Interactive Hardware Interfacing](https://interactive-hardware-interfacing.github.io/).
One of a family of standalone tour demos — this repo is self-contained and
copies nothing from the others.

## What you see

- **Spectrum** — energy vs. frequency across the 2.4 GHz band, with Wi-Fi
  channel markers.
- **Waterfall** — the spectrum scrolling over time.
- **I/Q scatter** — the raw radio samples as dots; the raw material a
  constellation is drawn from. Turn on the beacon and watch it spread.

## Hardware

- 1× XIAO ESP32-C3 (receiver) + u.FL antenna — the only board the browser needs.
- Optional: a 2nd XIAO ESP32-C3 as a low-power "beacon" so there's always a
  signal to point at. (Before v0.3 this was called the *jammer*; it's the same
  board and wiring, renamed because it never jammed anything — it's a
  classroom-level ESP-NOW transmitter in the ISM band.) See [`wiring/`](wiring/) and [`firmware/beacon/`](firmware/beacon/).

The receiver runs **stock [ESP-SDR](https://github.com/ESPARGOS/esp-sdr)
firmware** (flash it from the [browser installer](https://espargos.net/espsdr/app/flash.html));
this repo ships only the page, not the receiver firmware. See
[`firmware/VERSION.txt`](firmware/VERSION.txt) and [`PROTOCOL.md`](PROTOCOL.md).

## Putting the firmware on the boards

**Receiver:** ESPARGOS's installer, linked above. The page's **Firmware** tab
walks through it.

**Beacon (optional):** the page does it. Open the **Firmware** tab, plug in
the second XIAO ESP32-C3, click **Install beacon**, pick the port. The page
writes `firmware/beacon/code.py` through CircuitPython's raw REPL over Web
Serial (the C3 has no `CIRCUITPY` drive, so this is the only USB path),
verifies size and CRC32 on the board, reboots it, and waits for its
`beacon ready` line.

A beacon board that has never run CircuitPython needs it installed once:
download the `.bin` for the XIAO ESP32-C3 from
[circuitpython.org](https://circuitpython.org/board/seeed_xiao_esp32c3/),
pick it on the Firmware tab, click **Flash CircuitPython**. That path uses
[esptool-js](https://github.com/espressif/esptool-js), kept in
[`flasher/`](flasher/) under its own licence.

## What's in the repo

| Path | What it is |
|---|---|
| `index.html`, `css/`, `js/app.js` | The page: instrument, plus Hardware / Firmware / About views (`js/views.js`). `app.js` is the capture loop and glue. |
| `js/ui/` | One module per view or panel: `spectrum.js`, `waterfall.js`, `iq.js`, `stats.js`, `logging.js`, `replay.js`, `beacon.js`, plus shared helpers in `dom.js`. |
| `js/radio.js` | Web Serial client for ESP-SDR and the FFT. Adapted from ESPARGOS's esp-web-sdr. |
| `js/sim.js` | A fake radio for **Try without hardware**. |
| `js/install.js`, `js/device/` | The Firmware tab: CircuitPython raw REPL over Web Serial (write, verify, reboot) for the beacon. |
| `flasher/` | CircuitPython flashing for a bare beacon board (esptool-js). Apache-2.0, see `LICENSES.md`. |
| `firmware/beacon/code.py` | The optional beacon node. |
| `firmware/VERSION.txt` | Which ESP-SDR build the receiver was tested with. |
| `js/labs.js` | The guided labs' steps and questions, as data. |
| `notebooks/analyze_log.ipynb` | Opens a downloaded log: overview, waterfall, channel occupancy, path-loss fit, one capture in time. |
| `tests/`, `.github/workflows/check.yml` | Automated checks; see [Checks](#checks). |
| `fonts/`, `favicon.svg` | Self-hosted fonts (OFL-1.1, see `LICENSES.md`) and the tab icon. |
| `PROTOCOL.md`, `wiring/` | The serial contract and the hookup. |

## On the page

- **Guided labs** (top of the instrument) — six short exercises: reading the
  band, span vs. resolution, packets in time, who's busy, path loss, and
  reading Morse off the waterfall. **Set it up** moves the controls to where a
  step wants them; **Copy worksheet** copies the steps and questions as
  Markdown; `?lab=<id>&step=<n>` opens a lab directly (ids: `read`, `span`,
  `time`, `busy`, `loss`, `morse`). Content is plain data in `js/labs.js`.

- **Presenter** (or press `P`) hides the log, settings and logging panel and
  enlarges the spectrum, waterfall and I/Q for a projector. `Esc` leaves it;
  the choice is remembered. `?presenter` in the URL turns it on.
- **Trace → peak hold / max hold.** Peak hold (yellow) decays about 1 dB per
  frame; max hold (magenta) is frozen until *Reset hold*. Both draw over the
  live trace.
- **Span** picks the sample rate (80, 40 or 16 MS/s on the C3): slower zooms
  in, and the **kHz / bin** readout shows how much finer each FFT bin gets.
  **Analog filter** sets ESP-SDR's `BANDWIDTH` (14–62 MHz on the C3); *Auto*
  leaves the calibrated filter alone.
- **Time domain** plots one capture sample by sample — the envelope |I+jQ|
  or I and Q — over the whole burst or its first ¼ or 1⁄16. Packets show as the
  envelope stepping up and down. The readout gives *on air* (share of samples
  ~10 dB above a noise estimate from the quietest samples) and flags *clipping* (samples at full
  scale).
- **Channel occupancy** shows, per channel of the chosen band, the share of
  the last 50 / 200 / 1000 captures in which it was busy (average power over
  its width at least +6 / +10 / +15 dB above the floor, the 20th-percentile
  bin). Captures are snapshots, so it's a sample of the air, not a duty cycle.
- **Trace → persistence** colours the plot by how often the spectrum has
  been at each level lately, so rare bursts stay visible under the trace.
- **Band overlay** draws Wi-Fi channels, Bluetooth LE (advertising 37/38/39
  shaded, data channels when zoomed in), IEEE 802.15.4 / Zigbee / Thread, all
  three, or nothing. Channel tables are in `js/ui/bands.js`.
- **Click the spectrum to tune** there (rounded to 1 MHz). Hover shows the
  frequency under the cursor. **Shift-click** places a marker (up to two) with
  a live dB readout; shift-click a marker to remove it. With two markers the
  page shades the span between them and shows Δf, ΔdB, the total power between
  them (bins summed, divided by the Hann window's 1.5-bin noise bandwidth) the
  floor in dBFS per bin (20th-percentile bin), and the SNR over that band.
- **Beacon control** opens the beacon board's own USB port (a second Web
  Serial port) for transmit on/off, channel, power (2–20 dBm), a channel
  sweep, **power steps** (20 → 2 dBm, 3 dB apart, 3 s each, with a mark at
  each — the path-loss lab), and **Morse** keying at 5/8/12 WPM that you read
  off the waterfall. In the simulator it drives a simulated beacon. The
  commands are listed in `PROTOCOL.md` and at the top of `code.py`.
- **Sweep** steps the beacon across channels 1→13 once a second, which draws
  a diagonal across the waterfall. It needs the beacon board and the single
  enable wire: the page pulses GPIO4 low for 30 ms per step and the beacon
  firmware counts the pulses (a low longer than 300 ms is a real "off").
- **Mark** (on the logging row) stamps a labelled event into `marks.csv` and
  paints a magenta row with the label into the waterfall, so it scrolls with
  the history it tags. Marking starts a recording if none is running.
- **Replay a log…** plays a zip downloaded earlier back into the page at the
  recorded pace — spectrum, waterfall, stats, marks, and I/Q where `.npy`
  snapshots were kept. No board needed, so a demo can run from a good
  recording when the room's RF is boring. Needs `spectrum.csv` in the zip.

## Logging data

The **Data logging** panel records captures while connected (simulator
included) and hands them over as one `.zip`:

| file | contents |
|---|---|
| `marks.csv` | labelled events: time, capture index, label |
| `summary.csv` | one row per capture: time, centre, rate, FFT size, bits, gain, peak frequency and level, capture time, retries, beacon on/off (column was `jammer` before v0.3), analog filter, beacon channel and power when it's connected over USB |
| `spectrum.csv` | one row per capture, one column per FFT bin in dBFS; header row is the bin centre in MHz. A waterfall in a file — about 250 kB/s at 2048 bins. **A new header row appears whenever the tuning, span or FFT size changes**, so a log with a retune is several tables in one file (see below) |
| `iq_NNNNN.npy` | raw I/Q of one capture as a NumPy `float32` array of shape `(n, 2)`, scaled to ±1. One per capture (or every 5th / 20th / 100th) |

Nothing touches disk until you click **Download**; the page stops recording
by itself at 200 MB.

Open `notebooks/analyze_log.ipynb`, set `ZIP`, and run all cells: it
rebuilds the waterfall, computes channel occupancy the way the page does, fits
the path-loss runs (marks like `d=1m`, `d=3m` split them by distance) and
plots one capture's envelope. By hand:

```python
import io, numpy as np, pandas as pd
s  = pd.read_csv('summary.csv')
iq = np.load('iq_00000.npy'); z = iq[:, 0] + 1j * iq[:, 1]

# spectrum.csv: one table per tuning. Split on the header rows (they start with "capture,").
text = open('spectrum.csv').read()
parts = ['capture,' + p for p in text.split('capture,') if p.strip()]
segments = [pd.read_csv(io.StringIO(p)) for p in parts]
sp = segments[0]                          # sp.iloc[:, 2:] is the waterfall; column names are MHz
```

If you never retuned, there is one segment and `pd.read_csv('spectrum.csv')`
works on its own.

## Run locally

```
python -m http.server 8000
```

then open <http://localhost:8000/> — the ES modules won't load from `file://`.
Web Serial needs HTTPS or localhost.

## Checks

`.github/workflows/check.yml` runs on every push and pull request (the Pages
deploy is separate):

| check | runs |
|---|---|
| page | `node tests/check_imports.mjs` — every module parses, every relative import exists, every `$('#id')` is in `index.html`, every stylesheet and font file is in the repo, nothing loads from another site |
| browser | `python tests/page_test.py` — the page in headless Chrome with the simulator: captures run, the controls sit above the plots, no script or console errors, no requests to another site (`pip install playwright`) |
| simulator | `node tests/sim_test.mjs` — C3 rates and burst size, beacon channel/power, clipping vs AGC |
| beacon firmware | `python tests/beacon_firmware_test.py` — serial commands and Morse timing, CircuitPython mocked |
| notebook | `python tests/make_fixture_log.py` then `tests/run_notebook.py` — the notebook end to end on a synthetic log |

None of them touch hardware; the hardware test is still you, a board and the
checklist in `firmware/VERSION.txt`.

## Browser support

Chrome or Edge on a laptop/desktop (Web Serial). The simulator works anywhere.

## License

Page, JS and docs: **GPL-3.0-or-later** (see [`LICENSE`](LICENSE)) — the Web
Serial client borrows structure from ESPARGOS's GPL-3.0 `esp-web-sdr`, so the
page inherits GPL-3.0. `flasher/` is Apache-2.0 (it bundles esptool-js); see
[`LICENSES.md`](LICENSES.md). The receiver firmware is ESPARGOS's and keeps its
own license.

Maintained by [LC Linkous](https://github.com/LC-Linkous).
