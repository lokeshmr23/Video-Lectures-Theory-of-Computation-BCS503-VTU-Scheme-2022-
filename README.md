# BCS503 · Theory of Computation — static website

A single, self-contained course page for **VTU BCS503 Theory of Computation**
(Semester V, Scheme 2022, Credits 04). Video-lecture-first: five modules, 52
video sessions with JFLAP demonstrations, module-wise notes on Zenodo,
classroom presentations on Google Drive, and a solved question bank covering the
previous four years.

Same design system as the BCS701 / BEC755D sites — same tokens, same
components, same interactions. No build step, no framework, no dependencies
beyond Google Fonts.

---

## Files

| File | What it is |
| --- | --- |
| `index.html` | The entire site — HTML, CSS and JS in one file (~134 KB) |
| `dr_lokesh_professor_new.png` | Profile photo used in the teacher section |
| `render.yaml` | Render Blueprint for a static deploy |
| `robots.txt` | Allows all crawlers |
| `.gitignore` | Local notes / OS files |

---

## Course facts shown on the page

| Item | Value |
| --- | --- |
| Course | Theory of Computation |
| Code | BCS503 |
| Semester | V · Scheme 2022 |
| Credits | 04 |
| L:T:P:S | 3:2:0:0 |
| Pedagogy hours | 50 (30 lecture + 20 tutorial) |
| CIE | 50 marks (25 tests + 25 assignment) |
| SEE | 50 marks · 3 hours |
| Total | 100 marks |
| Textbook | Hopcroft, Motwani and Ullman, *Introduction to Automata Theory, Languages, and Computation*, 2nd Edition |
| Tool | JFLAP — free, open-source, for simulating DFA/NFA/PDA/TM |

---

## Sections

1. **Hero** — headline, four facts, featured player for M1-L1.
2. **Why this series** — three value cards.
3. **Lecture series** — course facts (BCS503, Sem V, 04 credits), featured
   player, topic search, progress bar, five accordions.
4. **January 2027 SEE** — the most-expected-questions PDF (Q1–Q36) plus the
   exam-preparation video walkthrough for **all five modules** (M1–M5), one card
   per module.
5. **Question bank** — five module banks + the full 4-year course bank.
6. **Module-wise notes** — five rows, one Zenodo DOI each.
7. **Classroom presentations** — five rows, one Drive deck each.
8. **Course outcomes** — CO1–CO5 with Bloom levels, plus the JFLAP card.
9. **Study time planner** — days left × hours per day → a day-by-day plan.
10. **Exam guide** — 4-step routine, tips, final-week revision table.
11. **Your teacher**, **Resources**, **FAQ**, **final CTA**.

---

## Lecture count — why 52, not 50

The syllabus is **50 pedagogy hours** (30 lecture + 20 tutorial). The playlist is
**52 videos**, because Modules 2 and 3 each carry 11 sessions (a topic was split
into an `A`/`B` pair). Both numbers appear on the page and never contradict:
"syllabus 50 hours" is a course fact, "52 video sessions" is what you can watch.

Per module: M1 = 10, M2 = 11, M3 = 11, M4 = 10, M5 = 10.

---

## Two corrections made to the source data

**1. Lecture codes in Modules 3, 4 and 5.**
The supplied tables label some Module 3 rows `M2-L9` and `M2-L10`. Those are
copy-paste slips — a Module 3 lecture cannot carry a Module 2 code, and it
would have produced duplicate codes and broken the progress counter. Every code
now matches its own module (`M3-L9`, `M3-L10`). **Topics and video links are
untouched.**

**2. Module COs.**
The five module headings say `CO1` for all five modules, but the "Modules
Overview" table in the same brief gives:

| Module | COs |
| --- | --- |
| M1 | CO1 |
| M2 | CO1, CO2 |
| M3 | CO3 |
| M4 | CO3 |
| M5 | CO4, CO5 |

The overview table is used, because it is the only version where five modules
map onto five COs.

**Also:** `M1-L10` and `M2-L10` share the exact topic wording of other lectures
("DFA Design Problems and JFLAP Demonstration", "Module 2 revision"). They are
kept as supplied — only you can confirm whether that is intentional.

---

## Links used (all supplied, used verbatim)

**January 2027 SEE — most expected questions with answers (Google Drive PDF)**

`https://drive.google.com/file/d/1quQ2sE_hhDSkog53sslwk_uGkUM1ystx/view?usp=drive_link`

Question ranges as numbered in that PDF: Module 1 Q1–Q9 · Module 2 Q10–Q16 ·
Module 3 Q17–Q23 · Module 4 Q24–Q29 · Module 5 Q30–Q36 (36 in total).

**January 2027 SEE — exam-preparation videos**

| Module | Video | ID |
| --- | --- | --- |
| M1 Finite Automata: DFA, NFA & ε-NFA | `https://youtu.be/TFK6A6YeCZg` | `TFK6A6YeCZg` |
| M2 Regular Expressions & Languages | `https://youtu.be/keCyInACh2U` | `keCyInACh2U` |
| M3 Context-Free Grammars & PDA | `https://youtu.be/D613oY5fR1c` | `D613oY5fR1c` |
| M4 CNF, GNF & CFL Pumping Lemma | `https://youtu.be/NSHllc2ET5c` | `NSHllc2ET5c` |
| M5 Turing Machines & Undecidability | `https://youtu.be/VRZI2I58-oQ` | `VRZI2I58-oQ` |

All five walkthroughs are published — the section is complete.

**Question bank — previous 4 years, 3 hours, CO1–CO5**
`https://doi.org/10.5281/zenodo.24335532`

**Module notes (Zenodo DOI)**

| Module | DOI |
| --- | --- |
| M1 Introduction to Finite Automata | `zenodo.24335981` |
| M2 Regular Expressions and Properties | `zenodo.24336102` |
| M3 CFG and Pushdown Automata | `zenodo.24336261` |
| M4 Normal Forms and Properties of CFLs | `zenodo.24411758` |
| M5 Turing Machines and Undecidability | `zenodo.24734678` |

**Classroom slides (Google Drive file ids)**

`10oSZxrA0vds3qoR__RJ9QC67E-XSw629` · `1Z9o-REgWQZvo6wcgnWccDTkmaPiyL3Ll` ·
`1-1JbaTeCjbaSuiiqLuWUI76bRRrSGPVW` · `1k5p7YqWj24IWRWbBxM24Fpr06YLBf_8C` ·
`1LHi4gJPiGKaHmVZBuXJ-mIfteWMe5AoP`

**Community** — YouTube `@Dr.LokeshMR`, LinkedIn `lokesh-m-r-b6880b169`,
Instagram `lokeshmrmysore`, Telegram `-1003930242341`,
WhatsApp `0029VbE13OS7dmeY7Rsgf12o`, GitHub `lokeshmr23`, JFLAP `jflap.org`.

No other external hosts are referenced. The page loads nothing from the network
except Google Fonts.

---

## Updating the January 2027 block

Everything for that section comes from `JAN2027` in `bcs503_data.py`:

```python
JAN2027 = {
    "pdf": "https://drive.google.com/file/d/<id>/view?usp=drive_link",
    "ranges": [("Module 1", "Q1–Q9"), ...],          # shown as the Q-ranges list
    "videos": {"M1": ("Finite Automata: DFA, NFA & ε-NFA", "TFK6A6YeCZg")},
}
```

The block is complete, but the mechanism stays useful: add or replace an entry
in `videos` and rebuild. A new `"M2": ("<title>", "<youtube-id>")` turns that
module's tile from "Coming soon" into a live YouTube link, and the FAQ sentence
("all five module walkthroughs are live") rewrites itself from the same dict —
the page handles 1–5 videos with no layout or copy changes. Removing an entry
puts the tile back to "Coming soon".

---

## Editing content

All course data lives in one `MODULES` config at the top of the `<script>` block,
plus an `OUTCOMES` array and a `COURSE` object:

```js
const MODULES = [
 { id:1, title:"Introduction to Finite Automata", hours:10, co:"CO1",
   notes:"https://doi.org/10.5281/zenodo.24335981",
   slides:"https://drive.google.com/file/d/.../view?usp=drive_link",
   qbank:"https://doi.org/10.5281/zenodo.24335532",
   lectures:[
  {code:"M1-L1", topic:"Introduction to Finite Automata", url:"https://youtu.be/YNv9m_pyhqA"},
  ...
 ]},
];
```

* Fix or add a lecture → edit that module's `lectures` array.
* Change notes / slides / question bank → edit `notes`, `slides`, `qbank`.
  An empty string removes that button for that module.
* Add a CO → append to `OUTCOMES`; the table renders itself.

### Data-driven vs. written text

| From the configs | Written in the HTML |
| --- | --- |
| 52 lecture cards and links | Hero headline and sub-line |
| Module titles, hours, CO chips | "Why students use it" cards |
| Notes / slides / bank buttons | Exam routine and tips |
| CO table, JFLAP card | FAQ answers, teacher paragraph |

---

## Behaviour

- **Watched state is in memory only** — ticks reset on reload. `localStorage` is
  used only for the light/dark theme.
- **Videos load on click** — a poster facade first, the iframe only on play.
- **Accessible** — skip link, landmarks, `aria-expanded`, progress bars with
  `aria-valuenow`, visible focus rings, keyboard operable.
- **Responsive** — no horizontal overflow at 320, 390, 768 or 1440 px.

---

## Deploy (GitHub → Render)

This folder is the site root: `index.html` at the top, nothing nested.

**1. Push to GitHub**

```bash
git init
git add .
git commit -m "BCS503 Theory of Computation — lecture series site"
git branch -M main
git remote add origin https://github.com/lokeshmr23/Video-Lectures-Theory-of-Computation-BCS503-VTU-Scheme-2022-.git
git push -u origin main
```

Create the repo empty first at <https://github.com/new> — no README, no
.gitignore, or the first push is rejected.

**2. Render — static site**

| Field | Value |
| --- | --- |
| Root Directory | *(empty)* |
| Build Command | *(empty)* |
| **Publish Directory** | **`.`** |

Or use **New → Blueprint** and let `render.yaml` configure it (cache headers,
auto-deploy on push).

You get a `*.onrender.com` URL — whatever name Render assigns to the service.

**3. After the first deploy**, replace the guessed canonical URL in `index.html`
(`https://video-lectures-theory-of-computation.onrender.com`) with your real one —
two lines in `<head>` — then `git push`. Render redeploys automatically.

Every later edit is the same loop: **edit `index.html` → commit → push**. There
is no build step.

## Placeholders to fill

| Placeholder | Where |
| --- | --- |
| `[Add institution]` | Teacher section |
| `[Add institution]` | Footer blurb |
| Canonical + `og:url` | `<head>` — replace the guessed Render URL |

Nothing on the page invents pass rates, rankings, fees, video durations,
publication counts or VTU rules. Every number is either supplied in the brief or
derived from the supplied lecture lists.

---

## Rebuilding from source

```bash
python3 build_bcs503.py     # -> bcs503-site/index.html
```

- `bcs503_data.py` — modules, lectures, notes, slides, banks, COs
- `build_bcs503.py` — reads the BCS701 site as a template and rewrites it
- `verify_bcs503.py` — Playwright suite, 40 checks (includes the January 2027 block)

Editing `index.html` directly is fine too; the `MODULES` config inside it is the
same data.
