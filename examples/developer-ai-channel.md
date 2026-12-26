# Worked example: combining three interests into one channel

## User request

> I'm a backend dev. I like computer vision, AI/ML in general, and I use Claude Code daily. I have about
> 8 hours a week, no budget except maybe ElevenLabs. Faceless. What should my channel be?

## Niche score (the skill's output)

| Subject | Passion | Source access | Audience | Gap | Visual | Cost inv. | Total |
|---|---|---|---|---|---|---|---|
| Computer vision education | 5 | 5 (papers, repos) | 3 | 4 | 5 | 3 | 25 |
| Claude Code mastery | 5 | 5 (docs, own sessions) | 4 | 3 | 3 | 5 | 25 |
| General AI/ML news | 3 | 4 | 5 | 1 | 3 | 4 | 20 |

Verdict: one developer audience covers the top two. AI/ML news is dropped as a pillar (crowded, timely,
costly to verify weekly) and folded into paper breakdowns.

## Promise (Gate 1)

> For working developers who want to build real vision and agent projects, this channel explains the idea
> visually, then builds it live with real code and real terminal sessions.

## Pillars

| # | Pillar | Question shape | Format | Style skill |
|---|---|---|---|---|
| 1 (lead) | Vision from zero | "How does <CV concept> actually work?" | 12–18 min | `neural-network-explainer-style` + code recordings |
| 2 | Agent workflows | "Build <small tool> with Claude Code, start to finish" | 10–15 min | real terminal + `bytebytego-system-design-style` |
| 3 | Paper in 10 minutes | "What does <paper> change?" | 8–10 min | `neural-network-explainer-style` |
| 4 | Tips Shorts | one trick, one result | 35–50 s | `kinetic-typography-style` |

## Cadence

8 h/week → 2 long per month (pillars 1–3 rotating) + 6 Shorts cut from them. Planned 6.5 h/week (19 % slack;
the skill flags this as just under 20 % and suggests 5 Shorts instead).

## Identity (Gate 2)

| Item | Value |
|---|---|
| Signature | `neural-network-explainer-style`, theme "graphite lab" |
| Palette | `#111318` bg, `#E9E6DF` ink, `#4FC3F7` accent A, `#FFB547` accent B, `#EF5350` warning |
| Type | Inter (display), JetBrains Mono (code) |
| Voice | ElevenLabs v3, one locked voice, tone "calm, precise, friendly", 150 wpm |
| Thumbnail | one glowing tensor/object + 3-word label top-left, accent B |

## Hand-off

10 title hypotheses go to `topic-discovery` for scoring; niche playbooks loaded:
`computer-vision-education-playbook` and `claude-code-mastery-playbook`.
