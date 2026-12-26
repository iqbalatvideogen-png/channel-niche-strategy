---
name: channel-niche-strategy
description: "Defines a YouTube channel's strategy before any single video: target audience and their level, the promise of the channel, 3-5 content pillars, format mix (long 16:9, Shorts 9:16, series), length, posting cadence, visual identity (palette hex, type, signature style skill) and voice identity (own voice or ElevenLabs expressive TTS). Covers maths, mathematical cinematics, cinematic documentaries, global news, space, computer vision education, Claude Code mastery, AI/ML, ultimate explainers, science, history, tech docs and CS education. Use when someone says \"help me start a channel\", \"what should my channel be about\", \"pick a niche\", \"channel strategy\", \"content pillars\", \"posting schedule\", \"faceless channel idea\", \"brand my channel\" or \"my channel is not growing, rethink it\"."
---

# Channel & Niche Strategy

Writes `channel/strategy.md`: one page that decides who the channel serves, what it promises, which topics
it repeats, how each video looks and sounds, and how often it ships. Every later skill reads this page so
that 50 videos feel like one channel.

## When to use

- A new channel, or a pivot of an existing one.
- The creator has many interests (e.g. maths + space + Claude Code) and needs to decide how to combine them.
- Videos feel inconsistent and the creator wants a visual and voice identity.

## When not to use

- The channel is set and the creator wants video ideas: use `topic-discovery`.
- A single video needs a look: use `video-explainer` (routing) or the style skill directly.
- Packaging (titles, thumbnails) for one video: use `youtube-publishing-kit`.

## Inputs

Ask once, batched:

1. Which subjects do you care about enough to make 50 videos on? (list up to 5)
2. Who do you picture watching? Age, job/study, what they already know.
3. What should they get from the channel: understanding, skills, news, awe, entertainment?
4. Your capacity: hours per week, budget per month for tools, deadline pressure.
5. Face or faceless? Own voice or ElevenLabs expressive TTS?
6. Channels you admire (as style references only) and channels you do not want to resemble.
7. Existing channel? Share stats you have: top 5 videos by views and by average view duration.

## Workflow

1. **Collect** answers. If the creator has an existing channel, list their top and bottom videos with
   view duration; patterns there beat opinions.
2. **Niche test.** For each candidate subject, score 1–5 on: passion, expertise access (can you get primary
   sources?), audience size, competition gap, visual potential, production cost (inverted). Keep subjects
   scoring ≥ 20/30. Use `references/niche-profiles.md` for defaults per niche.
3. **Write the promise.** One sentence: "For <audience> who want <outcome>, this channel <unique method>."
   Example shape: "For self-taught developers who want to ship with AI agents, this channel shows real
   terminal sessions, never slides." **Gate: promise approved.**
4. **Pillars.** 3–5 pillars. Each pillar = recurring question type + format + default style skill. At least
   one pillar is evergreen (search-driven), at most one is timely (news-driven).
5. **Format mix and cadence.** Choose from the table in Method. Cadence must fit stated hours/week with
   20 % slack.
6. **Identity.** Pick one signature style skill and one insert style; palette (5 hex values), type pair,
   intro rule (no logo sting longer than 2 s), voice route and tone words. **Gate: identity approved.**
7. **First 10 videos.** Draft 10 titles across pillars as hypotheses (not facts). Hand to `topic-discovery`
   for scoring.
8. **Write** `channel/strategy.md` from `templates/channel-strategy.md`. Record decisions in the project
   `brief.md` if one exists.

## Method

### Format mix (pick one row as the starting plan)

| Capacity | Long 16:9 | Shorts 9:16 | Series |
|---|---|---|---|
| ≤ 5 h/week | 1 per month (6–10 min) | 4 per month (cut from the long) | none |
| 5–15 h/week | 2 per month (8–15 min) | 8 per month | 1 mini-series of 3 per quarter |
| 15+ h/week | 1 per week (8–20 min) | 3 per week | rolling series |

- Shorts are 30–58 s, one idea, hook in the first 1.5 s; cut them from approved long-video beats first.
- Long videos: tutorials 8–15 min, explainers 8–14 min, documentaries 15–30 min, news 5–9 min.
- Consistency beats volume: a missed week hurts less than three rushed videos.

### Pillar design

| Pillar type | Example question shape | Discovery | Default style family |
|---|---|---|---|
| Evergreen explainer | "How does X actually work?" | search | science/technical styles |
| Myth-buster | "Is X really true?" | search + browse | editorial |
| Story / documentary | "The strange history of X" | browse | noir, paper, history 3D |
| Tutorial / skill | "How to do X with Y" | search | screen recording + `bytebytego-system-design-style` |
| Timely | "What just happened with X" | browse, subscriptions | `vox-style`, maps |
| Series | "X from zero, part N" | subscriptions | one locked style |

### Visual identity rules

- One signature look carries 70 %+ of screen time across the channel. Inserts from one other style only.
- Palette: 1 background, 1 ink, 2 accents, 1 warning colour. Check accent vs background contrast ≥ 4.5:1
  for text. Example neutral set: `#0F1115` bg, `#F2EFE8` ink, `#3DA9FC` accent A, `#F2B33D` accent B,
  `#E4572E` warning.
- Type: one display face, one text face, both open-licence (e.g. Inter, Source Serif, IBM Plex, JetBrains Mono).
- Thumbnail grammar fixed per pillar (e.g. object + 3-word label, same corner, same accent).
- Intro: cold open into the hook; the idea is on screen within 3.5 s; channel ident ≤ 2 s or none, and
  never before the hook.
- Light is part of the identity, not a fixed default: the palette must work in at least two moods (for
  example daylight and night) so acts can change light at the turn. Avoid a channel that is dark navy
  with neon in every frame unless that is a deliberate signature (docs/ART-DIRECTION.md §4).

### Voice identity rules

- Route (a) own voice: same mic, room and distance every time; record a 30 s reference read for loudness
  and tone matching.
- Route (b) ElevenLabs expressive TTS (v3 or newer, with line-level emotion tags; key only from the
  `ELEVENLABS_API_KEY` environment variable): lock one voice id per channel; write 3 tone words (e.g. "warm, precise,
  wry") and a default pace (140–160 wpm explainers, 120–140 documentaries, 160–175 Shorts).
- No free or robotic TTS engines, not even as drafts. Hand detailed direction to `voiceover-direction`.

### Niche quick map

Detailed audience, pillars, look and pitfalls per niche: `references/niche-profiles.md`.

| Niche | Playbook | Signature style |
|---|---|---|
| Mathematics | `math-channel-playbook` | `3blue1brown-style` |
| Mathematical cinematics | `math-channel-playbook` | `3blue1brown-style` + `camera-direction-cinematics` |
| Cinematics / cinematic documentary | `cinematic-documentary-playbook` | `lemmino-noir-style` or `history-3d-reconstruction-style` |
| Global news | `global-news-playbook` | `vox-style`, `johnny-harris-style` |
| Space | `space-astronomy-playbook` | `astrum-space-cinematic-style` |
| Computer vision education | `computer-vision-education-playbook` | `neural-network-explainer-style` |
| Claude Code mastery | `claude-code-mastery-playbook` | screen recordings + `bytebytego-system-design-style` |
| AI/ML | `computer-vision-education-playbook` or `ultimate-explainer-playbook` | `neural-network-explainer-style` |
| Ultimate explainers | `ultimate-explainer-playbook` | mixed, one locked per series |
| Science | `ultimate-explainer-playbook` | `kurzgesagt-style` |
| History | `cinematic-documentary-playbook` | `kings-and-generals-war-map-style`, `ted-ed-paper-cutout-style` |
| Tech docs | `ultimate-explainer-playbook` | `bytebytego-system-design-style`, `branch-education-cutaway-style` |
| CS education | `ultimate-explainer-playbook` | `3blue1brown-style` (algorithms), `bytebytego-system-design-style` |

### Combining niches

Combine only when one audience wants both. Good: "AI/ML + computer vision + Claude Code" (one developer
audience). Risky: "space + Claude Code" (two audiences). If risky, run them as separate pillars with a
shared look and announce the series name in titles, or start two channels.

## Quality checklist

- [ ] Promise is one sentence and names audience, outcome, method.
- [ ] 3–5 pillars, each with question shape, format, style skill and 3 example titles.
- [ ] Cadence fits capacity with ≥ 20 % slack.
- [ ] Palette has 5 hex values; text contrast ≥ 4.5:1 checked; a light and a dark mood variant named.
- [ ] Voice route chosen; voice id or mic setup recorded.
- [ ] Each niche mapped to a playbook skill.
- [ ] 10 first-video hypotheses handed to `topic-discovery`.

## Common mistakes

- Picking a niche by CPM alone. Without passion and source access, the channel stalls at video 8.
- Five pillars of equal weight. Lead with one; the others support it.
- Changing the look every video. Viewers recognise thumbnails and openings before titles.
- Copying a reference channel's mascot, colours and intro. Use it only as "X-style" inspiration.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Creator cannot choose between niches | Score them; make the top one the lead pillar, others as a monthly series for 3 months, then review stats. |
| Existing channel, low retention | Compare top-5 vs bottom-5 by average view duration; keep the pillar and format of the top 5. |
| No budget | Own voice, code-rendered styles, Shorts cut from long videos. |
| Audience too broad ("everyone") | Name one person: age, job, what they Googled last week. Write for that person. |

## Works with

Receives from `video-explainer`. Hands off to `topic-discovery` (first 10 ideas), the niche playbooks
(`math-channel-playbook`, `cinematic-documentary-playbook`, `global-news-playbook`, `space-astronomy-playbook`,
`computer-vision-education-playbook`, `claude-code-mastery-playbook`, `ultimate-explainer-playbook`),
`voiceover-direction` (voice identity), `youtube-publishing-kit` (thumbnail grammar) and the chosen style skill.
