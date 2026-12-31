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
4. **From then on** — the year just runs. `2027.EXE` stays online indefinitely, the red
   audit verdict glowing. No shutdown, no blackout, no closing credits.

(If the repo survives: after 14 days the terminal re-arms for the next year. Evergreen.)

## preview params

- `?audit` — boot immediately and run the security audit flood

## stack

One `index.html`. No build, no dependencies, no framework, no server-side anything.
Canvas sparks, WebAudio SFX (opt-in, `[ SKIP ]` denial), `Intl.DateTimeFormat` timezone math,
CSS grid floor and glitch clones. JavaScript-required because time refuses to load itself.

## repo hygiene

This repository gets deleted at some point in 2027 — whenever it feels right. No
scheduled date: a manual `gh repo delete cha0t/2027.exe --yes` (needs the `delete_repo`
scope) or the GitHub UI Danger Zone. Until then, the page runs.

© chaot — the future is a scheduled release.
