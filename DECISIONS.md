# Design decisions

## Header hierarchy (2026-10-19), decided from a four-way prototype

- **Direction: one row, the track is a menu button.** `[Track ▾] | Map · stage chips … | search · settings`.
- Track button: current track name + caret, opens a menu listing every track with a one-line description; tracks not live yet are listed but disabled. Rendered by `tracks.js`, the only file tracks share.
- Map is the first chip (compass icon), so a track's home sits with its stages.
- Terms is a search-icon button on the right (LLM track only).
- Language and theme live together behind one settings (gear) button: a small menu with two segmented controls, Language (中文 / EN) and Theme (Light / Dark). Both menus close on Escape or an outside click and return focus to their button.
- Below 640px the track button shrinks with an ellipsis so the first row stays one line; the chips take their own row and scroll, fading at the right edge.

**Rejected**
- *Track strip above a chip row* (the first version): two different tab styles stacked, and nothing said which level ranks higher.
- *Masthead* (tracks as large section words, stages as underline tabs): clear order, but about 70px more header and the third track scrolled off on phones.
- *Rail* (stages nested under the track in a side rail, drawer on phones): showed the structure best, but took 240px from every page, broke the single centered column and hid stages behind a tap on phones.
- *Separate language and theme toggles in the top bar*: two controls that are rarely used, taking space beside the stages.

## Site home: tracks and paper posters apart (2026-11-12)

- **Root `index.html` is a small home page** with two sections: *Learning tracks* (study maps you read in order) and *Paper posters* (one page per paper). The LLM track moved from the root to `llm/`.
- **Posters are not tracks.** They live in sets under `posters/<set>/` (first: `posters/neurips-2026/`), never appear in `tracks.js`, and share no files with the tracks. A new set = a new folder + a new block on the home page.
- Every track's top bar starts with a visible *Hub* link back to the root (rendered by `tracks.js`), so every track can reach the posters. (Until 2026-11-16 this was a *Home* item at the bottom of the track menu; nobody found it.)
- A poster set still being filled carries a dashed `4/8 · in progress` tag on its title; drop it when the set is complete. Covers shrink to share the card width, so both home sections stay one column wide.
- Old LLM links (`/#card`) keep working: the home page forwards any `#hash` to `llm/`.
- When a track launches, flip it in both `tracks.js` and the home page (both on main).

**Rejected**
- *Posters as a sibling folder with the LLM track still at the root*: no URL changes, but the root URL kept meaning "the LLM track", so posters looked like part of it.
- *Posters on the ai-conferences site*: fits the NeurIPS trip, but splits paper notes across two sites.

## Learning tracks in the hub look (2026-11-16), decided from a font prototype

- **Tracks share the hub's look** (root `index.html`, ai-conferences agenda): green-black `#121614` with a dot grid, notched cards, square controls, one peach accent `#E8B48A` for links, active states and focus. Paper and stage colors stay as identifiers.
- **Dark is the default.** Light stays in settings as a paper-colored version of the same look. The page no longer follows the system theme.
- **Type roles**, because tracks are long reads and the pixel font is not:
  - *Pixel* (Pixelify Sans): only the wordmark (`> AI Papers to Product`) and stage numbers. Never Chinese, never more than a few words.
  - *Headings* (Chakra Petch): page, section and card titles, chips, the track button. Its cut corners echo the notched cards.
  - *Body* (IBM Plex Sans): all reading text and figure labels.
  - *Labels* (JetBrains Mono, the hub's text font): eyebrows, kickers, table heads, citations, numbers.
  - Chinese falls through to Noto Sans SC in every role; ZCOOL QingKe is not used in tracks.

**Compared and not chosen** (tradeoffs seen in the prototype)
- *JetBrains Mono headings*: closest to the hub, but wide; long paper titles wrap early.
- *Space Grotesk headings*: easiest to read, but the least digital.
- *Mono body text*: matches the hub, but long English paragraphs read slower.

## Consolidated poster gallery and a second set (2026-12-15)

- **A second set, `posters/neurips-2026-hall/`** ("From the poster hall"): 38 papers photographed in the NeurIPS 2026 poster sessions, one poster each, ranked by relevance to enterprise agent design. It follows the set rules above: its own folder, its own `poster.css` copy, a reading list, and a card on the hub.
- **`posters/index.html` is the gallery of all sets**, linked as *All posters* beside the hub's Paper posters heading. It uses the hub's look and shows each poster as the hub's paper cover (headline only), grouped by set, with filter chips for set and topic. Unwritten posters stay as dashed placeholders, like the hub's spines.
- **The hub shelf holds four covers per set.** A larger set shows its top four and a dashed `+N more` tile linking to the set's list.
- **After NeurIPS (Dec 9–13):** tracks are back above posters, and the agenda card moved from *Upcoming events* to *Past events* with an `ended` tag (no blinking dot). An event moves there once it ends.
- Poster-hall posters were read from the authors' posters, not the papers. The set's list, README and gallery say so: check the paper before citing a number.

**Rejected**
- *One merged folder for both sets*: both number from 01, so merging would renumber the published posters and break their links.
- *Live iframe thumbnails in the gallery*: true previews, but 40+ full pages loading at once, and unreadable at card size anyway.
- *Every poster-hall cover on the hub*: 38 covers made the hub a gallery; the gallery page does that job.

## One posters page instead of set pages (2026-12-15)

**Decided:** the two NeurIPS 2026 sets (agent trust, poster hall) are no longer separate pages. `posters/index.html` is the one posters page: every poster grouped by topic, the four unwritten agent-trust papers as dashed "to read" placeholders in their topics, and a Covers / List switch. The hub has one Paper posters card with four picks and a "+38" tile.

**Why:** both sets are NeurIPS 2026 papers on the same subjects, so splitting by where I found the paper made two pages that answered the same question. Topic is how I look for a paper again.

**How:**
- Covers drop their number: 01–08 and 01–38 would collide on one page. The rule at the top of the cover stays, and the paper name sits at the bottom.
- The List view replaces the per-set reading lists (title, authors, paper link, one-line takeaway), so nothing they held is lost.
- The poster files stay in their folders and keep their URLs and their own top-bar numbering. The old set `index.html` pages are meta-refresh stubs to `../`.

**Rejected:** keeping set sections inside the gallery (still two collections, which is what the change removes); renumbering all posters 01–46 (it breaks the numbers printed in each poster's top bar and in old links).

## ★ Most relevant posters (2026-12-15)

**Decided:** a red ★ on 12 covers (and before the title in the List view) marks the papers most relevant to my work: designing enterprise AI agents, and product management. Starred papers come first within their topic, and the hub shelf shows only starred picks.

**Which:** the poster review's Tier 1 (hall 01–07), the two papers its starting set pairs with them (KEEL, Loyalty Capture), and the three finished Agent trust posters that are direct agent-design guidance (memory, defense architecture, instruction-following). Unwritten posters get no star until they're read.

**Why a star, not a separate section:** relevance is a property of a paper, not a place. A section would bring back the split that the single posters page removed.

## "In plain words" replaces "Ask the authors" on every poster (2026-12-15)

**Decided:** every poster drops the dark "Ask the authors" band at the foot. Right under the headline and paper title, above the first chart, each poster now has an **In plain words** block: 2–3 everyday sentences on what the paper argues and why it matters (no jargon, no numbers), then "Useful if you…" and "Skip it if you…". The lede shrank to the paper title plus at most one result. Everything below the block (hero, mechanism, apply, limitations) is the evidence for it.

**Why:** NeurIPS is over, so questions for the authors no longer have anyone to go to. And the charts made a reader decode the argument before knowing whether the paper was for them. The test now: someone who reads only the top third knows what the paper says and whether it matters to them.

**How:** `.gist` / `.fit` live in the shared `poster.css` (the band's styles are gone from it), and every poster passes the fit check at 560, 870 and 1165px. A strict pass, where no section may shrink, makes sure no hero was squashed to make room.

**Rejected:** moving the questions into the limitations (they'd still be questions for a session that's over), and a dark block at the top (it fought the black hero panels for attention).

## Concrete headlines and a dark core block (2026-12-15), decided from a HYVE pilot

**Decided:**
- Every poster's headline now says what happens, to what, and the fix or result, in plain words. For example, "LLMs quietly drop values from large log data. *Let code fill them back in.*" replaces "Show the model less. *Keep every value.*"
- The block under it is titled **What this paper is about**. It is the poster's only dark block.
- Everything after a small "The evidence" divider is quieter: tints instead of black fills, smaller numbers, thin rules, grey labels, and red only on failures.
- Diagrams that only repeated the core block's mechanism were cut. Covers on the hub and posters page take their headline from the poster file.

**Why:**
- The old headlines were slogans that made sense only after reading the poster.
- With black hero panels, the core block competed for attention. The goal is for the top third to tell a reader what the paper says and whether it's for them; the rest supports it.

**How:**
- The headline style was picked from five options on the HYVE pilot (problem → fix, advice, method, concrete example, result). The user chose problem → fix.
- Papers that are measurements with no fix state the finding instead.
- Headline claims were checked against each poster's own numbers. One overclaim (AISPA) was rewritten.
- All 42 pass a strict fit check, where no section may shrink, with at most about 5% of the width left empty at the bottom.

**Rejected:** a light core block with a heavier hero (the eye went to the chart first), and keeping the mechanism diagrams under the core block (they said the same thing twice).

## Stars follow a re-tiered review (2026-12-15)

**Decided:** the ★ now marks Tier 1 of a re-tiered poster review, 14 papers in two groups:
- **1A, design process and decisions:** the three synthetic-user papers, SkillsBench, Loyalty Capture, AISPA, Coding with the Enemy, and the instruction-files paper.
- **1B, Splunk business:** HYVE, RECAST, ExploitGym, Persuadable Agents, Best-Laid SCHEMEs, and the defense-architecture paper.

Selective Prediction, KEEL and Don't Just Trust Your Memory lost their stars. The hub shelf swaps Don't Just Trust Your Memory for LLM-SAA.

**Why:** the reader is a design org. Papers that improve design decisions and the design process come first, then papers that matter to Splunk's business. Foundational agent-orchestration papers are Tier 2. Within a tier, work from big companies and well-known labs ranks higher.

**Kept:** the posters' printed numbers (01–38, from the earlier ranking), because changing them would break links.


## Every poster links to its paper (2026-12-16)

Each poster's paper title (the bold start of the lede) now links to the paper, marked with a small red ↗. The link goes to arXiv where the paper is there, and to OpenReview otherwise. The posters page's list view uses the same links. SkillsBench, Selective Prediction and Meta² now link to their arXiv papers instead of their project sites.

**Why:** the posters are study notes, so the original paper should be one click away.

**Not linked:** 23, "Whose Behavior and Biases Are We Simulating?", because no public copy of the paper was found yet.

**Trimmed:** the ↗ pushed five ledes onto an extra line at laptop size, so each lost a few words: 05, 19, 21, 26 and 34.

## Credit footer on every poster (2026-12-16)

Every poster ends with one quiet line: "Made with `/paper-poster` skill by **Mengxue Bi**". A hairline above it echoes the heavy rule under the top bar. The skill name is set in monospace, like the command you type, and it and the name are black on a grey line. The style lives in each set's `poster.css`.

**Why:** credit the skill that made the posters, without competing with the paper.

**How it fits:** the footer sits in the sheet's bottom margin (absolutely positioned), so adding it changed no poster's layout. All 42 still pass the strict fit check.

**Not linked:** the paper-poster repo is private. Link the skill name if the repo goes public.
