# Face Audit next

## Done 2026-08-28
- **4.1.0 The Calipers:** pin roast cards in this browser (no photos stored). Fontshare Clash Display + Satoshi self-hosted.

## Done 2026-09-17 (honesty cut, still 4.1.0)
- Measurement honesty: roast is file-hash PRNG. Local crop, luma, optional face box are photo geometry, not bone.
- Calipers sanitize: drop rows that contain image/data-URL bytes. Tests in `tests/honesty.test.js`.
- Caliper desk stays visible (moved out of the upload panel). Camera dialog traps focus. Focus-visible on controls.
- No version bump. Honesty copy is the cut.

## Done 2026-10-04
- **4.2.0 Edge Density:** mean neighbor contrast on a 32x32 luma sample. Shown as pixels. Score stays file-hash PRNG. Calipers still store no photos.

## Done 2026-12-10
- **4.2.1:** The file picker can choose an existing photo on a phone. After a photo is selected, the drop zone is no longer a button wrapped around Clear. On a narrow screen the share bar no longer covers the footer.

## Done 2026-12-20 (polish pass, still 4.2.1)
- Layout: one container width for header, panels, FAQ, and footer. FAQ moved inside `main`. Steppers are ordered lists. Share actions no longer leave an orphan button.
- Accessibility: skip link first in the tab order, one focus ring for every control, focus lands on the new heading after each view change, drop zone is named by its visible text, muted text and the visit counter pass AA contrast, reduced motion turns off the scan sweep and smooth scrolling.
- Metadata: favicon (ico + svg), real 180px touch icon, web manifest, `WebSite` JSON-LD node. Canonical, Open Graph, and Twitter tags unchanged.
- Delivery: `404.html` so unknown paths return a real 404. Font files cache for a year (immutable). CSS and JS still revalidate.
- No CSP is set, so Cloudflare Web Analytics needs no allowance. If a CSP is added later, allow `static.cloudflareinsights.com` in `script-src` and `cloudflareinsights.com` in `connect-src`.

## Done 2026-12-21
- **4.2.2:** Same site as the polish pass, new asset URLs. The polish pass changed `styles.css` and `app.js` but kept `?v=4.2.1`, so edge caches could keep serving the old files next to the new page. The version bump changes every `?v=` URL.

## Next low-risk
- Bump the version whenever a shipped CSS or JS file changes, so the `?v=` asset URLs change with it.
- Do not add more pixel cues unless asked.
- EN only. ASCII dashes.
