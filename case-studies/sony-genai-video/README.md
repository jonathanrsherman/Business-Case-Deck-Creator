# Sony Music case study: working handoff

- **Prepared:** September 15, 2026, updated for GitHub December 24, 2026
- **Changed here:** the interview panel is described by role.
- **Status:** interview work for a role that has since closed. Kept as a portfolio method, not as Sony material. Vendor scores and values are illustrative.

## 1. What this is
A take-home case for a Director, Emerging Technology role: a 30-minute executive presentation to a steering committee of business, legal, technology and product leadership, followed by about 20 minutes of questions. The use case is generative AI video for the short-form visual layer around every release (vertical cuts, visualizers, loops, lyric and territory variants).

## 2. Deliverables

| File | What it is |
|---|---|
| `interactive-dashboard.html` | Interactive 12-section tool with a 16:9 presentation mode, September 17 version |
| `director-handoff.md` | Full strategy, data and presentation brief |
| `panel-drill.html` | Practice questions and answers for the panel |
| `recap-rehearsal.html` | Slide by slide rehearsal with timing |
| Case deck, white paper and scorecard | In Google Drive, not in this repo |

**To open the dashboard:** serve it over http, because video embeds are blocked from disk. In this folder run `python3 -m http.server 8000`, then open `http://localhost:8000/`. Click Present, press F11 for full screen, use the arrow keys to move and Escape to exit.

## 3. Build pipeline (scripts were not kept)
- `model.py`: single source of truth for pillars, criteria, gates, 13 vendors with scores and evidence, value model, personas, roadmap, risks, strategy plays, legal framework and sources. Writes `model.json`.
- `build_html_v6.py`: builds the tool from model.json plus embedded assets.
- `build_pptx_v2.js`: PptxGenJS deck from model.json.
- `build_docx.js`: white paper from model.json.
- `build_xlsx.py`: workbook from model.py.

## 4. Design decisions
- Colors: black #181717, white #FFFFFF, red #E4342B, maroon #842B25 as a secondary tone.
- Fonts: one display face for page titles only, a geometric sans for sub-headers and a plain sans for body.
- About 60 line icons embedded as inline SVG, so there is no font dependency.
- Voice: no em dashes, no quotation marks, short sentences.

## 5. Content decisions that matter

**Framework**
- Four knockout gates: IP posture, output ownership, vendor viability over 24 months, usable without engineering.
- Five weighted pillars: Creative Quality 25, IP and Artist Rights 25, Enterprise Readiness 15, Governance and Vendor Transparency 15, Commercial Viability 20. Twenty criteria on an anchored 1 to 5 scale, with one line of evidence per score.
- Weights can be changed live. Five presets: Balanced, Rights first, Quality first, Cost first, Workflow first.

**Vendors**
- Thirteen sourced. Kling, Hailuo and Seedance fail the IP gate. Sora fails viability.
- Balanced ranking: Adobe Firefly Video 85.8, Moonvalley Marey 76.5, Google Veo 3.1 74.0, Runway Gen-4.5 72.0, then Stability, Luma, Neural Frames, Kaiber, Pika.
- Recommendation: evaluate Adobe Firefly first, with Runway as the bake-off challenger.
- Scores are synthetic, illustrative desk research as of September 2026.

**Value model (illustrative)**
- 600 releases in scope in the pilot year, 12 assets per release, 35 percent AI-assisted, $1,800 external against $550 AI-assisted per asset.
- Pilot year: $5.5M gross, $1.4M cost, $4.0M net, payback about month six. Three-year cumulative $27.4M if scale gates are met.
- Unit of value: an artist-approved asset that ships.

**Pilot and adoption**
- Six weeks to a charter, 90-day pilot (three label groups, 10 campaigns, 25 seats), scale decision on evidence, then an enterprise phase.
- Exit gate: 60 percent approved without rework, 80 percent creator satisfaction, 100 percent provenance capture, two case studies, no material rights incident.
- ADKAR adoption plan with six personas.

**Legal and rights**
- Eight areas framed as what must be in place, evidence, who signs and what can wait: IP, copyright, artist rights, data privacy, security and permissions, compliance, incident response, vendor transparency.
- Four rights disciplines: digital rights management, digital asset management, rights and royalty management, monetization and licensing.

## 6. Reuse notes
- Artist loops are third-party footage. Swap them for owned clips before showing this outside a private setting.
- The dashboard embeds licensed brand fonts and logos. Do not publish it.
- Every number needs a source or a label that says it is an estimate.
