# Design notes

## What we learned from the region

| Site | What we kept |
| --- | --- |
| [PyCon SG 2026](https://pycon.sg) | The theme "where innovation meets culture" and "Python in the Lion City". We pluralise it: *innovation meets cultures*, beyond Singapore. |
| [PythonAsia 2026, Manila](https://2026.pythonasia.org) | Local cultural motifs (Kalinga pot, Baybayin) used with respect; "Everyone who can, pays"; aid scholarships; PyLadies lunch; open spaces; clear PAO co-organiser credit. |
| [PyCon JP 2026](https://2026.pycon.jp/en/about) | Childcare, travel grants, bilingual pages, a translation app, "Okonomi" lightning talks with a local name (our "Rojak lightning talks"). |
| PyCon US | Financial aid, open spaces, sprints, a clear "first PyCon?" welcome, a strong code of conduct. |
| PyCon TW, KR, HK, ID, MY | Community-first copy and showing the organising community, not just sponsors. |

History (from the [Python wiki](https://wiki.python.org/python/conferences/pycon/PyConAPAC.html), [PyCon TW 2026 talk](https://tw.pycon.org/2026/en-us/conference/talk/373) and [PAO blog](https://pythonasia.org/blog/pythonasia-2027-singapore-pycon-sg-2026/)): PyCon APAC was inaugurated in Singapore in 2010, rotated across the region, held its last edition as PyCon APAC in Manila in 2025, and continued as PythonAsia (first edition Manila, March 2026). PAO was founded in August 2024. PythonAsia 2027 was announced at PyCon SG 2026's closing keynote.

## Design decisions

- **Not the skyline.** The hero is a hawker-centre table where people from across the region share food and code. Marina Bay appears only as a faint background detail. The Singapore section shows shophouses, places of worship of several faiths, void decks and the MRT.
- **Signature tile.** A Peranakan-style tile with batik/songket borders, circuit lines and a blue-and-yellow bloom at its centre; shown large in the theme section and beside the mailing-list sign-up.
- **No snakes.** Python is named after *Monty Python's Flying Circus*, not the reptile ([Python FAQ](https://docs.python.org/3/faq/general.html#why-is-it-called-python)). Apart from the official PSF logo, our artwork uses the Monty Python foot or boot (the foot comes from Bronzino's *An Allegory with Venus and Cupid*, c. 1545, via Terry Gilliam's animation) as original, stylised drawings, never copies of the Monty Python artwork.
- **Palette.** Warm cream ground, deep ink, Python blue and saffron, teal and terracotta from Peranakan tiles. SG red is reserved for Singapore in the timeline and SG62.
- **Type.** Fraunces (warm display serif) for headings, with Plus Jakarta Sans, a typeface designed for Jakarta's city identity.
- **Welcome ribbon** in 20 languages of the region, each with a `lang` attribute for correct screen-reader pronunciation and font fallback.
- **Accessibility.** Skip link, landmarks, descriptive alt text on every illustration, visible focus, `prefers-reduced-motion` plus on-page "Larger text" and "Reduce motion" toggles, colour contrast checked against cream.
- **Honesty.** Dates, venue, CfP and ticketing are marked as coming; inclusion items are framed as plans with details to follow. Childcare, captions and travel grants are left out until confirmed.

## Voice and style (24 December 2026)

Gi asked for less AI slop, then said the compact rewrite had also lost some human and community feel. The balance to keep:

- **Headings speak to people.** One strong line per section ("Come for Python. Stay for the kopi."). The table, the homecoming and the welcome are the thread that ties the page together.
- **The text under a heading is short and concrete:** a fact, a place or an action. No groups of abstract nouns, and no second slogan where one will do.
- **Show people.** The travellers from the region map appear beside their communities and the get-involved call (`assets/img/people/`).
- **Leave out decoration that says nothing:** small caps labels above headings, emoji icons, numbered cards, gradients, tilted or floating pictures, fade-in on scroll, and boxes around everything.
- **Ticks** imply something is confirmed. Plans are listed without them.
- **The red "s"** in the hero marks the theme: PyCon SG's "culture" made plural.

## Canva assets

All illustrations were generated with Canva and upscaled there (media ids): hero `MAHeLqXTIBQ`, tile (snake-free) `MAHeLw6PIPA`, Singapore neighbourhoods `MAHeLsU8F7Y`, inclusion `MAHeLp1uZD4`.

Visitor guide (`visit.html`): arrival hall `MAHecyytm2o`, train carriage `MAHec29neco`, rain shower `MAHecx40pX4` (a stray tote-bag logo was painted out in our copy), hawker table `MAHeczIvHeg`. Icons on that page are drawn in SVG.

Region map: the coastline is real geography ([Natural Earth](https://www.naturalearthdata.com/), public domain), Pacific-centred and drawn without national borders. The travellers are Canva figures (sheets `MAHecuG1hGE`, `MAHecqH87yA`, `MAHecrrIO0M`, `MAHecqewdx8`), each placed near the community it represents. Dots without a figure mark more communities.

Logo options (logos.html): canting foot `MAHeL4Ag_34`, parang footsteps `MAHeLylkXMc`, orchid boot `MAHeL8NUJ_E`, mega mendung `MAHeLmFQfWc`, patchwork foot `MAHeL1AOZaM`.
