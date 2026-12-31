# 2027.EXE

> `LOADING 2027 … 99% — DO NOT CLOSE THIS WINDOW`

A single-file neon-Tokyo boot loader for New Year's Eve. The year is still
installing. Progress is the fraction of the current year elapsed, capped at
99% until your local midnight — then `2027.EXE` goes ONLINE with an uptime
counter, sparks, and a boot chime (if you dared to enable SFX).

**Live:** <https://g0t.be/2027.exe/>

## The page

- Boot log full of questionable sysadmin decisions (pigeon comms, champagne
  defrag, tuna-compensated cats)
- `[ SKIP ]` button that never skips. Not once.
- Window close button dodges the cursor — the future cannot be terminated
- SFX toggle (tiny WebAudio bleeps; OFF by default, your speakers are safe)
- Click anywhere for neon sparks
- Evergreen: loads the *next* year all year round, shows `ONLINE` during the
  first two weeks of a new year. Works every NYE, forever — different
  timezones each boot their own midnight

## Stack

None. One `index.html`, zero frameworks, zero web fonts, zero CDN, zero build
step. Decorative skyline and synthwave floor are inline SVG/CSS.

## Run locally

Open `index.html` in a browser. That is the entire pipeline.

## Deploy notes

GitHub Pages, `main` branch, root. `.nojekyll` included — no Jekyll build.

```console
gh api -X POST repos/cha0t/2027.exe/pages -f "source[branch]=main" -f "source[path]=/"
```

## Credits

chaot — NYE 2026 → 2027, Düsseldorf. Night city noise, 118 BPM.
