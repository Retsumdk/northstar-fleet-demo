# Demo build — Fleet Dispatch & Cold-Chain Alert Portal for 35 Regional Drivers

Built bundle for the live demo. Source lives in the private client repo.

**Live:** <https://retsumdk.github.io/northstar-fleet-demo/>

A dispatcher's board for a refrigerated fleet, running with no server: eight of the client's 35 vans,
simulated telemetry, the product's cold-chain rule deciding when a van is merely warm and when it is an
alert, an acknowledgement that becomes part of the record, and the record itself as a CSV you can read
back row by row. Nothing leaves the browser tab.

## What a visitor sees

1. **The board** — eight vans with corridor, driver, cargo temperature, state and the minutes spent above
   38 °F. The table and a parallel text list carry everything the product's map carries, so the board works
   with images off, and a van that stops reporting is shown as `STALE`, never as healthy.
2. **VAN-087's morning** — it leaves the depot at 09:00 UTC at 36.0 °F, the reefer fails two minutes later
   and the van holds 41.0 °F. The tenth *consecutive* warm minute is 09:14:00Z, and that is when one alert
   opens — nine minutes is an excursion, not an alert. A dip back below 38 °F resets the clock; a gap longer
   than two minutes pauses it instead of counting silence as warm.
3. **The acknowledgement** — acknowledging asks for the corrective action that was taken (at least four
   characters) and appends a new event with that note. The alert is never edited: the correction is what
   makes it a record rather than a button.
4. **The export** — `VAN-087-cold-chain-record.csv`, one row per reading (vehicle, ISO timestamp, °C, °F,
   state, kind) plus one row per acknowledgement, so a reader can check the alert against the readings.

The clock runs 30 seconds of the van's day per tick; ten minutes therefore takes nine seconds. *Play*,
*Next 30 seconds* and *Start over* drive it, and a scenario that cannot be loaded says so on the page
instead of showing an empty board.

## How it is built

| File | What it is |
|---|---|
| `index.html` | The whole page: board, alert feed, the "how this works" panel, and the acknowledgement dialog |
| `engine.js` | The cold-chain rule in the browser — a line-for-line port of the product's `backend/app/engine/thresholds.py` |
| `app.js` | Reads the scenario, plays it through `engine.js`, renders the board and feed, writes the CSV |
| `van-087-scenario.json` | The 42 readings plus the other vans' behaviour (one runs warm for 7.5 minutes and comes back, one stops reporting) |
| `styles.css` | The page's only stylesheet — no framework, no build step |
| `404.html` | The same page, so a deep link on GitHub Pages still lands on the demo |

States are `OK`, `WATCH` (within a degree of the limit, or rising fast), `EXCURSION` (above 38 °F with the
clock running), `ALERT` (ten consecutive minutes above 38 °F) and `STALE`. Thresholds live in one frozen
object — 38.0 °F to alert, 37.0 °F to watch, ten minutes, a 120-second stale gap.

## What is simulated, and what is not

The rule is the product's rule; the readings are a file, not Samsara. In the real product telemetry arrives
signed every thirty seconds, the SMS goes out through Twilio, and the record is stored append-only in
PostgreSQL where it cannot be rewritten. Here the scenario is JSON, the SMS is a line in the feed, and the
record is a download. Nothing in this build talks to a network, holds a credential or touches client data.

## The rule is tested, not trusted

A browser copy of a rule is worse than no demo if it drifts, so the product repository drives this file and
the Python engine through the same input and fails if they disagree: the recorded VAN-087 scenario plus a
thousand seeded random sequences that include dips, gaps and the exact 38.0 °F boundary
(`backend/tests/test_demo_engine.py`), and a check that the bundle neither fetches the network nor carries an
absolute asset path that would break under `/<repo>/` (`backend/tests/test_demo_page.py`).

## Run it locally

```bash
git clone https://github.com/Retsumdk/northstar-fleet-demo.git
cd northstar-fleet-demo
python3 -m http.server 8000
# open http://localhost:8000/
```

There is no build step and no dependency: the page is plain HTML, ES modules and CSS.

## License

MIT — see [LICENSE](LICENSE). Questions: thebookmasterofficial@gmail.com
