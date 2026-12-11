# Face Audit

Satirical face roast + shareable score cards. Pure frontend. Nothing leaves the browser.

| Surface | URL |
|---------|-----|
| **Primary** | https://faceaudit.jonbailey.xyz/ |
| Pages mirror | https://faceaudit-jonbailey.pages.dev/ |
| Older copy | https://faceaudit.grok.me/ |
| Author site | https://jonbailey.xyz/ |

## Features (v4.2.1 Edge Density)

- Soft / Normal / Savage intensity
- Story 9:16, square 1:1, feed 1.91:1 share cards (watermarked)
- Challenge deep-links (`#r=...`) with beat-their-score CTA + camera
- System share, download PNG, X intent, copy packs
- Findings collapsed by default (card-first UX)
- The Calipers: pin roast cards locally (no photos stored)
- Stochastic calipers - satire, not science
- Honesty readout: roast is file-hash PRNG; local crop, luma, edge density, and bbox are photo pixels, not bone
- The Calipers refuse selfie bytes in localStorage

## Local

From this folder:

```powershell
node tests/honesty.test.js
python -m http.server 8080
```

Open http://localhost:8080/ to preview. The test does not need a server.

## Deploy

```powershell
.\deploy.ps1
py -3 .\scripts\gen_og.py
```

## Disclaimer

Pure satire and entertainment. Not medical advice.

## Related

- https://editbay.jonbailey.xyz/ (long-form media criticism)
- https://jonbailey.xyz/bias-noticer/ (rhetoric highlighter)
- https://veilscan.jonbailey.xyz/ (image mark presence)
- https://jonbailey.xyz/ (author homepage)
