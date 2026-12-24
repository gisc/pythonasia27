# PythonAsia 2027 · Singapore

Website for **PythonAsia 2027**, the regional Python conference for Asia and the Pacific, held in Singapore in June 2027. Co-organised by the [Python Asia Organization](https://pythonasia.org) and [Python User Group Singapore](https://pycon.sg).

Live on GitHub Pages: https://gisc.github.io/pythonasia27/

## Structure

| Path | What it is |
| --- | --- |
| `index.html` | Single-page home: hero, homecoming story and timeline, theme, region, programme, inclusion, Singapore + SG62, get involved, organisers, FAQ |
| `visit.html` | Practical Singapore guide for overseas participants |
| `code-of-conduct.html` | Code of Conduct and accessibility commitments |
| `404.html` | Friendly not-found page |
| `logos.html` | Internal page of batik logo options with justifications (not linked, `noindex`) |
| `assets/css/site.css` | All styles and design tokens |
| `assets/js/site.js` | Mobile nav, reading preferences (larger text, reduce motion) |
| `assets/brand/` | `mark.svg` (tile-rosette logomark), `sg62.svg` (SG62 community badge) |
| `assets/logos/` | Logo option artwork (Canva WebP + hand-coded SVG) |
| `assets/flags/` | Country flags for the timeline, from [flag-icons](https://github.com/lipis/flag-icons) (MIT) |
| `assets/img/` | Illustrations generated with Canva, exported as WebP |
| `assets/img/people/` | Travellers cut from the region map, one per community, shown in the region and get-involved sections |
| `docs/DESIGN.md` | Research notes and design decisions |
| `experiments/` | Earlier explorations, not used by the site |

Plain HTML, CSS and JS: no build step. Open `index.html` locally or run `python3 -m http.server`.

## Updating

- **Dates and venue:** search `index.html` for "to be announced" (any case), and `visit.html` for "not confirmed yet".
- **Visitor guide:** entry rules, fares and health rules in `visit.html` were checked on 22 December 2026. Recheck the linked official pages before registration opens and again before the conference, then update the "Checked" line. Once the venue is known, add it with places to stay.
- **CfP and ticket links:** the "Get involved" cards currently point to the PAO mailing list and `pyconsg@computing.sg`, the contact address for the site.
- **Not confirmed:** childcare, live captions and travel grants. Do not mention them until the organisers confirm.
- **SG62:** `assets/brand/sg62.svg` is a community celebration badge. If an official SG62 logo is released, check its usage guidelines before swapping it in.
