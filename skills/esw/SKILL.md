---
name: esw
description: Rebuild, optimize and design 3D scenes of architecture, interiors, gardens and planting, with one shared set of quantitative acceptance standards, a three-member review committee and a continuous iteration loop. Use it whenever the task is to reconstruct a building, interior or garden from 360 panoramas, point clouds, aerial photography or PDF drawings; to push an existing architectural, interior or landscape scene (rendering, walkthrough, digital twin) to the limit of realism and design quality; to design a building, courtyard, park or landscape from scratch on a new site or new terrain; or to accept, score, review or compare before and after for scenes of this kind. Use it even when the user never mentions acceptance or standards. If the job is to make an architectural or landscape scene more accurate, more real or better, this skill applies.
---

# esw

Make 3D scenes of architecture, interiors, gardens and planting hold up under an expert's eye. Three things work together: quantitative acceptance standards organized by discipline, a three-member review committee that looks only at evidence, and an iteration loop that does not stop until the standards are met.

## 1. Determine the mode

| Mode | When to use | Read |
|---|---|---|
| Rebuild a scene | There is survey data (360 panoramas, point cloud, aerial photography, drawings) and the goal is to match the real site exactly | references/mode-rebuild.md |
| Optimize an existing scene | There is a scene or project that opens and runs, and the goal is to make it more real and better | references/mode-optimize.md |
| New design | There is only a site (terrain) and a brief, and the scheme starts from zero | references/mode-new.md |

Chain modes by stage for composite tasks and accept each stage separately, for example rebuilding the existing condition and then renovating it, or modeling the site terrain accurately and then designing a new scheme on it. When the mode is unclear, look at the goal: "like the real thing" is rebuild, "better" is optimize, "new" is new design. If it is still unclear, ask the user one question.

## 2. Determine the disciplines

| Discipline | Covers | Read |
|---|---|---|
| Garden | Terrain and grading, stormwater, water features, paths, paving, facilities, rockwork, small garden structures, space and circulation, microclimate | references/std-garden.md |
| Planting | Trees, shrubs, groundcover, lawn and aquatic plants: species selection, layout, individual form, communities, seasonal change | references/std-planting.md |
| Architecture | Site planning, massing and facades, structure and construction, envelope performance, exterior materials, roofs, night lighting | references/std-architecture.md |
| Interior | Interior dimensions, furniture and furnishings, finish materials, artificial lighting, room acoustics | references/std-interior.md |

Read references/std-common.md every time. Read only the discipline files the task involves.

## 3. Apply the standards by mode

Every standards file sorts its metrics into three classes. The mode decides how binding each class is:

| | Design metrics | Reconstruction metrics | Presentation metrics |
|---|---|---|---|
| Rebuild | Health check only: log what the existing condition fails, change nothing | Hard constraint | Hard constraint; where they disagree with the site photography, the photography wins |
| Optimize | Hard constraint on what you change; log only for what you leave alone | Objects on the keep list must not drift | Hard constraint |
| New design | Hard constraint | Used only for the site base model | Hard constraint |

Design metrics are a floor. Whether a design is good is judged against references/design-excellence.md: read it in new-design mode and whenever design changes are in scope in optimize mode. It does not apply in rebuild mode.

## 4. Acceptance and iteration

Read references/review.md and follow it to convene the committee, score, and loop. Acceptance is a step in every round, not the last step.

## Throughout the work

- Run it, look at it, measure it. Reading code and parameters proves nothing.
- Write "unverified" for anything you have not verified. A fabricated pass does more damage than an honest fail, because every later judgment is built on it.
- Always keep a known-best working version, and roll back when something regresses.
- Do not hide flaws behind fog, bloom, dark tones, shallow depth of field, color grading or backlight. A hidden problem is still there in the next round.
- Follow each change through to its consequences in light, wind, water, sound, material aging and human behavior.
- Do not stop after the first success, do not substitute a roadmap for the implementation, and keep iterating as long as the budget allows.

## Produce every time

A metrics table (target, measured value, evidence, verdict), the review record for every round, before-and-after comparisons under identical conditions, and the deliverables listed in the mode file.
