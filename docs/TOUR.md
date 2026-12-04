# Tour: CONCORDIA (historical hackathon prototype)

This repository is retained for research history. It is **not maintained for deployment**.

## What to open first

1. `README.md` — purpose, retirement notice, and security status.
2. `TACITUS_RETIREMENT.md` — retention gates and restoration boundaries.
3. `tacitus-demo/index.html` — offline teaching adventure (no credentials).

## Offline teaching demo

```sh
python3 -m http.server 8769 --bind 127.0.0.1 --directory tacitus-demo
```

Open http://127.0.0.1:8769/

## Do not

- Deploy the Next.js app as a production mediation service.
- Treat Dependabot advisories as cleared; older pinned dependencies remain known-vulnerable.
- Upload confidential transcripts or personal data into this prototype.
