# Tour: CONCORDIA teaching demo (offline)

This repository is a **historical hackathon prototype**. It is **not** a maintained product and **should not be deployed** or exposed to real users as-is (older pinned dependencies; see the security note in `README.md`).

The useful offline inspection path is the bundled teaching adventure, not the Next.js mediation stack.

## 1. Inspect the teaching demo offline

From the repository root:

```sh
python3 -m http.server 8765 --bind 127.0.0.1 --directory tacitus-demo
```

Open `http://127.0.0.1:8765/` (or open `tacitus-demo/index.html` directly in a browser that allows local files).

- Entry point: `tacitus-demo/index.html`
- In-demo project page: `tacitus-demo/project.html` (safe when the demo is served from `tacitus-demo/` alone)
- Credits: `tacitus-demo/CREDITS.md`

No Gemini key, Node install, or Docker is required for the mansion demo. It makes no network requests.

## 2. What not to treat as a product

- `npm run dev` / Docker / Cloud Build paths are retained prototype scaffolding.
- Passing local unit tests does not certify voice transport, consent, or safe deployment.
- Do not upload confidential case material to this stack.

## 3. Read next

- `README.md` — status, security/not-for-deploy boundary
- `TACITUS_GUIDE.md` — purpose, code map, verification limits
- `TACITUS_RETIREMENT.md` — retirement gates and restoration notes
