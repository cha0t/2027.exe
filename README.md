# 2027.EXE — a year loader for the web

Live at **https://g0t.be/2027.exe/** — a neon-Tokyo terminal that loads the year.

## the arc

1. **NEW YEAR'S EVE** — `LOADING 2027 … 99%`, capped, forever. Beneath the terminal:
   - **GLOBAL ROLLOUT** — a countdown for every world capital still stuck in the old year.
     Each one flips to `✓ IN 2027` and vanishes at its own local midnight. Apia first,
     Pago Pago last (~24h later). Timezones resolved via `Intl`, so DST and +5:45 Kathmandu are correct.
   - **PRE-RELEASE SECURITY AUDIT** — a live CVE/RCE feed streaming against the year:
     `47,013 CVEs · 42 RCEs · 0 patches`. The year ships with vulnerabilities *before it even ships*.
2. **00:00 local** — the load completes: flash, chime, sparks, `2027.EXE ONLINE`.
3. **+25s** — the security audit finishes. The whole site turns red: the year is NOT production-ready.
4. **Jan 1, 23:00 local** — the site goes blank. Lights out. Nothing left.
5. **Jan 2, 2027** — this repository is deleted. The real GitHub 404 is the ending.

(If the repo survives: after 14 days the terminal re-arms for the next year. Evergreen.)

## preview params

- `?audit` — boot immediately and run the security audit flood
- `?blank` — boot, then show the void (the Jan 1 23:00 state)

## stack

One `index.html`. No build, no dependencies, no framework, no server-side anything.
Canvas sparks, WebAudio SFX (opt-in, `[ SKIP ]` denial), `Intl.DateTimeFormat` timezone math,
CSS grid floor and glitch clones. JavaScript-required because time refuses to load itself.

## repo hygiene

`gh repo delete cha0t/2027.exe --yes` on Jan 2, 2027. If nobody runs it, the blank page
holds the door closed anyway.

© chaot — the future is a scheduled release.
