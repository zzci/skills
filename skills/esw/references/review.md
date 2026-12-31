# Acceptance and iteration

## Review committee

Form the committee from three independent subagents that cannot see one another's conclusions. Where the environment has no subagents, run three separate reviews yourself, each looking only at the work product. The seats are fixed; the expertise in each is assembled to suit the task:

| Seat | Watches for | Expertise drawn on, by task |
|---|---|---|
| A Image | Where the rendering departs from reality or from the site photography | Architectural, interior, landscape and nature photography; rendering engineering; vegetation and water rendering; photorealism |
| B Discipline | Whether the design or the reconstruction is professionally right | Architecture → architect; interior → interior designer and lighting designer; garden → landscape architect; planting → plant taxonomy, dendrology and ecology. All also cover environmental behavior |
| C Technical | Whether it can be built, complies with code, is accurate, and runs | Structure, construction detailing, MEP, grading and stormwater, construction and maintenance, code review, performance optimization. In rebuild mode add surveying and remote sensing (registration, accuracy, error analysis) |

When the task involves three or more disciplines, seat B may be split between two members.

## Review rules
- Look only at actual results: renderings, walkthrough recordings, drawings, the metrics table, simulation and deviation statistics, performance measurements. Do not read the design statement.
- In every round, check the hard metrics first and rule each one pass, fail or unverified; then score category by category out of 10.
- Scoring categories = the common categories (std-common.md) + the design or reconstruction categories in each discipline file involved + the categories in the mode file.
- For design work, seat B also answers every test in design-excellence.md from the evidence. A test with no evidence counts as failed, and the design-concept category then scores no higher than 6.
- What 10/10 means. For design: it holds its own next to the best built work and the best photography in the world. For reconstruction: with the clay model overlaid on the point cloud, not one spot is out of tolerance; flipping between the rendering and the site photograph, nobody can tell which is the photograph; someone who knows the site well cannot find a single thing wrong.
- Do not grade on a curve, do not give sympathy points, do not inflate scores. If any hard metric fails or is unverified, its category scores no higher than 6.
- Every criticism is specific, actionable and backed by evidence: which image, which camera position or scan station, which element or which tree, and by how much.
- Blind test (when real photographs can be obtained): for design, mix the renderings with at least 10 real photographs of the same building or landscape type; for reconstruction, crop 60°–90° views from the site photography and mix them with renderings of the same views. Anonymize the file names. The test passes only if renderings are picked out no more than 60% of the time.

## Three no-makeup tests
Every main camera position goes through: an untextured clay render, hard light at noon on the summer solstice, and flat light under full overcast. Where gardens and planting are involved, add one more: winter after leaf fall. Their purpose is to sift out images that are held up by atmosphere.

## Iteration loop
1. Produce the full verification set for the current state (fixed-camera renderings, walkthrough, metrics table; for reconstruction add deviation statistics and comparisons with site photography) and record it as the baseline.
2. The three members criticize independently.
3. Identify the largest gaps from the target and every hard metric that fails.
4. Generate several competing approaches to those problems.
5. Implement and test the most promising ones.
6. Re-render and re-record at the same camera positions, the same date and time, the same weather and the same exposure; rerun the affected simulations and statistics.
7. Compare side by side with the previous best version and with the real-world reference.
8. Keep improvements, roll back regressions, optimize performance.
9. The committee re-evaluates independently.
10. Repeat.

- When stuck in a local optimum, deliberately take a completely different route; each mode file lists what is worth reconsidering. Do not keep patching an approach that is unsound at the root.
- The end point is every hard metric met and all three members unanimously giving 10/10 in every category. If you cannot get there, do not fake it: invent no approval and report no result you have not checked.
- Hand work that can run in parallel to subagents. Fix shared baselines (coordinate system, levels, interfaces, plant IDs, the camera-and-conditions table) in one place first and then distribute them.
- Beyond meeting the standards, conceive and implement on your own one thing nobody asked for that makes people stop and look. In rebuild mode it may appear only in the presentation and the tooling.
