# Mode 2: Optimize an existing scene

## When to use
You have a scene or project that opens and runs (a codebase, an engine project, model files) and the goal is to push its realism, immersion and design quality to the limit. It may have come from a design, or it may be the output of a mode 1 rebuild.

## Stance
Understand it thoroughly before touching it: the codebase and assets, the design concept, the art direction, the intended experience. Then study real-world references: photographs and footage of built work of the same type, the climate and light of the location, the way the materials age. Find every factor that makes a viewer conclude, without knowing why, "this is a rendering, not a real place" or "this could not be built, would not grow, and nobody has ever spent time here", and eliminate them systematically.

Keep the scene's core character and what it has already achieved. Optimizing means pushing it toward what it is trying to be, not swapping it for a different design.

Before starting, separate two kinds of scope, because their constraints are opposite:
- Presentation only: the design stays as it is; only materials, lighting, vegetation rendering, detail and performance change.
- Design changes: the design may change inside a defined boundary and nothing changes outside it. Judge the changes against design-excellence.md, starting with E5 (keep and transform before replacing).

## Confirm before starting
- The existing scene: where it is, engine and software, how it runs and how images are produced, target hardware
- Origin: designed or rebuilt. If rebuilt, keep its source labels and accuracy records
- Keep list: objects and features that must not change (the core concept, approved design decisions, existing conditions obtained by reconstruction)
- Scope of change: which disciplines, which areas, how far
- Assumed age since completion; planning conditions and brief where the design will change

## Process
1. Get it running. Fix a camera-and-conditions table (fixed camera positions, date and time, weather, exposure) and produce baseline images, a baseline recording and a performance baseline. The table does not change afterwards; before-and-after comparisons mean something only under identical conditions.
2. Check item by item against the standards of the disciplines involved (pass, fail, unverified) to get the gap list.
3. Sort by distance from reality. The largest gap comes first, not the easiest fix.
4. Enter the loop in review.md.

## How the standards apply
- Presentation metrics are hard constraints.
- Design metrics are hard constraints on whatever you change; for what you leave alone, log the existing condition and do not take the opportunity to modify it.
- Run a regression check on everything on the keep list: geometry, position and counts agree with the baseline (deviation ≤ 1 mm, count difference 0). Where the scene is a reconstruction, its existing reconstruction metrics must not get worse.

## Metrics specific to this mode
- In every round, re-render across the camera-and-conditions table and place the result next to the baseline and the previous best version.
- No item in the metrics table goes from pass to fail; if one does, roll back or fix it before continuing.
- Performance does not regress: frame time no higher than the baseline, or the G4 target is met.
- The previous best version can be restored at any moment.

## Scoring categories for this mode
Size of the improvement over the baseline; absence of regressions; preservation of the original character.

## Tempting shortcuts
- Manufacturing "improvement" with post-processing and atmosphere. It must also beat the baseline under the three no-makeup tests: clay, hard light and flat light.
- Fixing only the most prominent camera positions. Look at every one in the table.

When stuck in a local optimum, reconsider the foundations: rendering technique, how assets are made, shaders, scene architecture, the representation of vegetation and terrain.

## Deliverables
- A stable, runnable optimized version, and a baseline that can be switched back to at any time
- The full set of before-and-after comparisons across the camera-and-conditions table (images and recordings)
- Before-and-after metrics table and performance figures
- Change list: what changed, why, and under which standard
