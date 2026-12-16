# Niche profiles

Defaults for each niche the library supports. Treat every number as a starting hypothesis to test against
the channel's own analytics. Style names refer to sibling skills.

---

## Mathematics

- Audience: high-school to early-university learners; adults who "were bad at maths" and are curious.
- Promise shape: intuition first, symbols second.
- Pillars: concept intuition (e.g. "why does X work"), famous problems, visual proofs, maths in the world.
- Length: 10–20 min long; 40–55 s Shorts showing one visual proof.
- Look: `3blue1brown-style` with `manim-animation-engine`; inserts from `kinetic-typography-style`.
- Palette example: `#16181D` bg, `#ECE8DF` ink, `#58C4DD` blue, `#F4C542` yellow, `#FC6255` red.
- Voice: calm, curious, 135–150 wpm, pauses before every reveal.
- Sources: textbooks, arXiv math, MathWorld, OEIS, original papers.
- Pitfalls: skipping steps; equations on screen longer than narration explains them; wrong LaTeX.

## Mathematical cinematics

- Audience: visual learners and general viewers who enjoy awe.
- Promise shape: maths as spectacle, but correct.
- Pillars: shapes and dimensions, chaos and fractals, infinity, maths in nature.
- Length: 8–15 min; Shorts as looping visual poems.
- Look: 3B1B-style plus 3D camera work (`camera-direction-cinematics`), music-led pacing.
- Voice: slower (120–140 wpm), more breath, emotional peaks at reveals.
- Pitfalls: beauty without explanation; mislabelled fractal dimensions; unexplained jargon.

## Cinematics / cinematic documentary

- Audience: adults 18–45 who watch long-form essays on TV screens.
- Pillars: untold histories, rise-and-fall stories, places and objects with secrets, culture essays.
- Length: 15–35 min; Shorts as single shocking moments with a "full story" link.
- Look: `lemmino-noir-style`, `history-3d-reconstruction-style`, `ted-ed-paper-cutout-style`.
- Palette example (noir): `#0B0C0E` bg, `#D9D4C7` ink, `#B8862B` amber, `#7A1F1F` oxblood, `#5E7180` steel.
- Voice: measured, low, 120–140 wpm, silence used as a tool.
- Sources: archives, newspapers of the period, court records, books with page numbers.
- Pitfalls: reconstructed scenes presented as footage; dramatised quotes. Label reconstructions.

## Global news

- Audience: informed adults who want context, not headlines.
- Pillars: weekly explainer, "why this matters" deep dives, map stories, data updates.
- Length: 6–12 min; Shorts as one-chart explainers.
- Look: `vox-style`, `johnny-harris-style`, `visual-capitalist-data-style`.
- Voice: neutral, clear, 150–165 wpm, no sarcasm about parties or nations.
- Sources: wire services, official statements, primary documents, two independent outlets per claim.
- Rules: label confirmed / reported / analysis on screen; timestamp "as of" date; correction policy in
  description. Hand to `global-news-playbook` and `source-verification`.
- Pitfalls: speed over accuracy; single-source claims; maps with contested borders drawn as settled.

## Space

- Audience: all ages; strong Shorts potential.
- Pillars: cosmic scale, missions and engineering, black holes and extremes, "what would happen if".
- Length: 10–20 min; Shorts as scale shocks.
- Look: `astrum-space-cinematic-style`, `scale-comparison-3d-style`, `kurzgesagt-style`.
- Palette example: `#05070D` bg, `#E8ECF5` ink, `#7FB2FF` cool, `#FFB35C` star warm, `#C45BFF` nebula.
- Sources: NASA, ESA, JPL Horizons, peer-reviewed papers, mission pages.
- Pitfalls: artist impressions shown as photos; wrong scale; "scientists say" without a paper.

## Computer vision education

- Audience: students, ML engineers, hobbyists building with OpenCV / PyTorch.
- Pillars: fundamentals (pixels, filters, convolutions), architectures (CNN, ViT, detection, segmentation),
  paper breakdowns, build-along projects.
- Length: 12–25 min tutorials; 8–12 min paper breakdowns; Shorts as one-op demos.
- Look: `neural-network-explainer-style`, real code screen recordings, `3blue1brown-style` for maths.
- Sources: arXiv, official repos, model cards, benchmark leaderboards with dates.
- Pitfalls: benchmark numbers without dataset and date; code that was never run.

## Claude Code mastery

- Audience: developers from beginner to senior who want to work faster with agents.
- Pillars: fundamentals, workflows (hooks, subagents, skills, MCP), real builds, tips Shorts.
- Length: 8–20 min tutorials; 30–50 s tip Shorts.
- Look: real terminal recordings, `bytebytego-system-design-style` for architecture, `kinetic-typography-style`.
- Sources: official documentation and changelogs; your own recorded sessions.
- Rules: show real runs; state the tool version and date; never fake terminal output.
- Pitfalls: outdated commands; hidden failed runs; secrets visible on screen.

## AI/ML

- Audience: curious professionals and students.
- Pillars: how models work, paper explainers, practical tooling, societal questions (clearly labelled analysis).
- Look: `neural-network-explainer-style`, `bytebytego-system-design-style`, `visual-capitalist-data-style`.
- Sources: papers, model cards, official blogs, reproducible benchmarks.
- Pitfalls: hype verbs ("thinks", "understands") without qualification; outdated leaderboards.

## Ultimate explainers

- Audience: broad and curious; long watch sessions.
- Promise: "everything about X, from zero to deep".
- Pillars: one "ultimate guide" per month plus spin-off Shorts.
- Length: 20–45 min with chapters.
- Look: one primary style per video, chosen by topic; chapter cards consistent across the channel.
- Pitfalls: length without structure. Use ladder-of-abstraction arcs (`story-architecture`).

## Science

- Audience: teens and adults; families.
- Pillars: body and life, physics of everyday things, earth and climate (data-led), myths.
- Look: `kurzgesagt-style`, `medical-3d-animation-style`, `branch-education-cutaway-style`.
- Sources: review papers, university pages, textbooks; avoid press releases as sole sources.
- Pitfalls: single-study claims; mouse results presented as human results.

## History

- Audience: adults 18–55; strong long watch time.
- Pillars: battles and campaigns, daily life, rise and fall, myths about the past.
- Look: `kings-and-generals-war-map-style`, `history-3d-reconstruction-style`, `oversimplified-style`,
  `ted-ed-paper-cutout-style`.
- Sources: primary sources in translation, academic histories; note historiographic disputes.
- Pitfalls: modern borders on ancient maps; invented dialogue presented as quotes.

## Tech docs

- Audience: practitioners who need to understand a system or standard quickly.
- Pillars: "X explained", architecture walkthroughs, comparisons, migration guides.
- Look: `bytebytego-system-design-style`, `branch-education-cutaway-style`, screen recordings.
- Sources: specifications, RFCs, official documentation with version numbers.
- Pitfalls: version drift; diagrams that contradict the docs.

## CS education

- Audience: students and interview preppers.
- Pillars: data structures, algorithms, systems, theory made visual.
- Look: `3blue1brown-style` for algorithms, `bytebytego-system-design-style` for systems,
  `whiteboard-sketch-style` for quick lessons.
- Sources: CLRS-class textbooks, lecture notes from universities, original papers.
- Pitfalls: pseudo-code that does not run; complexity claims without stating the model.
