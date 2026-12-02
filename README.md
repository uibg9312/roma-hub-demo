# Roma Hub — Portfolio Demo

Independent local-first PWA for choir management, PDF score reading, study and SATB starting tones. Uses a separate public-domain sample catalog and no production database, OAuth, choir membership or server-side MIDI processing. Preferences and PDF caches are local to this origin.

## Run

```sh
python3 -m http.server 8000 --directory src
```

Vercel: static project with root directory `src` and output directory `.`. No environment variables or production services are required. Public-domain editions are independently sourced; see SCORES.md. Third-party libraries retain their licenses.

## Update policy

Copy reviewed application code only from the official project, never merge its history or copy its catalog, credentials, real study tracks, notes, private assets, or deployment configuration. Preserve the demo config and synthetic data. Check every change before publication.

## Portfolio refresh — 2026-12-02

Six sample scores: five previously documented public-domain editions and an original SATB cadence with four locally generated MIDI tracks, matching its PDF. The sequential SATB playback cycle is available to demo visitors without administrative privileges. Sample lists and notice are synthetic; no production data is used. Remote services are blocked by the demo CSP.
