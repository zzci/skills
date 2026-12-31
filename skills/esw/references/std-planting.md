# Planting standards

Covers species selection, layout, individual form, communities and seasonal change for trees, shrubs, groundcover, lawn and aquatic plants.

Square brackets give the source of a value: a code and clause (editions in std-common.md G0), [practice] for a target set by this skill, [unconfirmed] for a value not checked against its source text.

## Design metrics

P-D1 Green cover and quantity
- Planting is layered (trees, shrubs, groundcover), suited to the local climate and soil, non-toxic and easy to maintain [GB/T 50378 8.1.3].
- At least 3 trees per 100 m² of green space; tree canopy cover at maturity ≥ 30%; green view index ≥ 25% at main viewpoints (eye height 1.6 m); where the site contains housing, at least 3 trees are visible from the window of every main room [practice].

P-D2 Species selection [practice]
- Native species make up ≥ 70% of the species list; no species invasive in the region.
- No single species exceeds 10% of all trees, no genus 20%, no family 30%.
- Take the evergreen-to-deciduous ratio by climate zone (for reference: North China about 3:7, the Yangtze basin about 5:5, South China about 7:3) and state the actual value.

P-D3 Right plant, right place
- Overlay the sunlight simulation on the planting plan: sun-loving plants where growing-season sunlight is ≥ 6 h, part-shade plants at 3–6 h, shade-tolerant plants at < 3 h [practice].
- For every species list the scientific name, hardiness zone and water requirement, and match each against the site conditions.
- Aquatic plants grow in water 0.1–1.2 m deep [GB 50420 4.0.10]: emergent plants in about 0.1–0.5 m, floating-leaved plants in about 0.3–1.0 m [practice].

P-D4 Spacing and safety
- Tree spacing follows mature crown spread (street trees ≥ 4 m) [practice].
- From buildings [GB 51192 7.1.8]: new trees ≥ 5.0 m from the exterior wall of multi-story and taller buildings and ≥ 2.0 m from single-story buildings; shrubs and hedges ≥ 1.5 m. Trees do not block sunlight to ground-floor residents [practice].
- From the outer edge of underground utilities [GB 51192 7.1.7; GB 55014 3.3.4]: trees ≥ 1.5 m from power, telecom, water and drainage lines, ≥ 1.2 m from gas, ≥ 2.0 m from heating; shrubs ≥ 1.0 m. Trees ≥ 2.0 m from retaining walls and ≥ 1.0 m from walls under 2 m high [GB 55014 3.3.4]; ≥ 0.75 m from the edge of paths [GB 51192 7.1.17].
- No trees inside the fire-apparatus operating area or between it and the building [GB 50016 7.2.2].
- Clear height under branches ≥ 2.2 m over pedestrian areas [GB 51192 7.1.13]; no branches below 4.0 m over vehicle paths [GB 51192 7.1.17]; shade trees in parking areas clear ≥ 2.5 m over small cars and stand in pits or strips ≥ 1.5 m wide [GB 51192 7.1.18]. Shrubs along paths ≤ 0.9 m high, keeping sightlines open in the 0.9–2.2 m band [practice].
- No toxic or thorned plants in children's areas [GB 55014 3.3.3; GB 50420 5.0.12]; none that are strongly allergenic there or where crowds gather and disperse [practice].

P-D5 Planting soil depth
- Planted roofs [JGJ 155 5.7.1]: large trees ≥ 0.9 m, small trees ≥ 0.6 m, large shrubs ≥ 0.5 m, small shrubs ≥ 0.3 m, lawn and groundcover ≥ 0.1 m. Avoid tall and fast-growing trees; keep every tree farther from the roof edge than its own height; anchor trees and shrubs taller than 2.0 m [JGJ 155 5.7.3, 5.7.4].
- Tops of underground structures: more than 1.5 m of soil wherever trees are planted [GB 55014 3.3.5]; anchor trees and shrubs taller than 4.0 m [JGJ 155 5.7.4].

P-D6 Seasonal change, growth and maintenance [practice]
- In each of the four seasons at least 3 species are at their peak; flowers, foliage color and fruit together cover ≥ 10 months of the year.
- Give two sets of plant sizes: at completion and at maturity (10–15 years after planting).
- No lawn strips narrower than 1.0 m; shrub and groundcover beds are covered with 50–80 mm of organic mulch.
- Classical Chinese gardens: mainly specimen trees and clumps of three or five, never rows or grids; posture matters more than quantity.

## Reconstruction metrics

P-R1 Inventory
- Record every tree with DBH ≥ 5 cm individually and check each against the panoramas and aerial imagery, with zero omissions and zero false detections. For each tree record: ID, species (scientific name), trunk-base coordinates, DBH (diameter at 1.3 m above ground), height, crown spread (two directions), crown base height, number of stems, lean direction and angle, health and deadwood, staking and tree pit.
- Record individual shrubs and clipped balls one by one. Record massed shrubs, groundcover, flower borders and aquatic plants by patch: boundary, species mix, height, cover.
- Species identification: a plant counts as identified to species only when at least two of leaf, flower, fruit, bark and habit support it, with the supporting photographs cited. With less evidence, identify to genus or family. Where it cannot be identified, say so; do not fill in a common species. The result must be consistent with the phenology at capture time.
- Sanity check: for each tree the relationship between DBH, height and crown spread falls within the usual range for the species; for clear outliers, suspect the individual tree segmentation first.

P-R2 Individual accuracy
- Trunk-base position deviation ≤ 50 mm; DBH ≤ 10 mm or 5%, whichever is larger; height ≤ 0.3 m or 3%; crown spread ≤ 0.3 m or 5%; crown base height ≤ 0.2 m; lean angle ≤ 2°.
- Cross-check tree height between aerial data and the terrestrial point cloud, and on level ground compute it once more from shadow length (height = shadow length × tan of solar elevation). If the three differ by more than 5%, find out why.
- IoU between the model's crown projection and the crown extent in the aerial orthophoto ≥ 0.80.

P-R3 Tiered reconstruction
- Tier 1 (heritage trees, specimen feature trees, trained and shaped trees): reconstruct the trunk and first- and second-order branches branch by branch from the point cloud, with branching-point position deviation ≤ 0.1 m and direction deviation ≤ 10°. Reproduce bark, scars, cavities, supports and pruning cuts from the panoramas. Label branches hidden by foliage in the leaf-on season as inferred. Do not substitute a tree of the same species from an asset library. Silhouette IoU in the panoramas ≥ 0.85.
- Tier 2 (ordinary trees and shrubs): all individual parameters measured; the outer envelope of trunk form and crown form agrees with the point cloud; twigs and leaves inside the envelope are generated from the species' growth pattern and labeled statistical reconstruction.
- Tier 3 (woodland blocks and background): reconstructed statistically by stand, with stem count, height distribution, species proportions and canopy cover matching the measurements; stem count deviation ≤ 5%.
- Canopy gap fraction: compute it from the upper hemisphere of under-canopy panoramas; the value rendered from the model at the same position differs by ≤ 0.10. Sky view factor differs by ≤ 0.05, green view index by ≤ 5 percentage points. Do not compare vegetation regions pixel by pixel.

P-R4 Lawn, groundcover and seasonal state
- Surfaces of clipped hedges and topiary 95% ≤ 50 mm (LOA20); outer envelope height and width of informal shrub masses within 0.1 m.
- The boundary between lawn and paving within 50 mm; boundaries between plant patches within 0.1 m.
- Bare patches, worn desire paths, mowing stripes and waterlogged spots in the lawn agree in position and extent with the aerial orthophoto.
- Plant state follows the reference epoch: degree of leaf-out, leaf color, flowers, fruit, deadwood and grass color agree with the imagery of that date; the distribution of leaf litter, weeds, moss, mulch and bare soil agrees with the imagery.

## Presentation metrics
- Species level: crown form, branching, leaf arrangement, bark and seasonal appearance agree with the real species; DBH, height and crown spread fit nursery stock specifications for the species (a tree of 15 cm DBH is about 6–7 m tall with a crown spread of 3.5–4.5 m). Bark and leaf textures come from real photographs of that species.
- At least 5 form variants per species, size randomized by ±15%, orientation randomized; no clones recognizable in a frame.
- Trunk bases have a root flare, not a cylinder stuck in the ground. Trees planted within 3 years of completion carry support stakes. 5%–10% of leaves show yellowing, insect holes or disease spots.
- Leaves transmit light and glow when backlit.
- Lawn is 30–60 mm high with mowing stripes, trampling marks and ragged edges. Under trees lie the leaves, flowers or fruit of the season, gathered in sheltered corners and drainage channels. Mulch, bare soil and drip irrigation lines are visible in planting beds.
- Wind: Beaufort 2–3 by default (1.6–5.4 m/s): leaves tremble, twigs sway lightly, trunks stay still; grass, leaves, branches and trunks each move at their own frequency. In reconstructed scenes motion may be added, but the rest pose equals the measured state and the motion can be switched off with one click.
- Phenology: in four-season images from the same camera position, the timing of leaf-out, flowering, color change and leaf fall for each species agrees with local phenology. Add a winter scene after leaf fall and a comparison at maturity.
- Living things: birds, bees, butterflies and fish appear in seasons, hours and places consistent with their habitat. Birdsong is densest in early morning, cicadas sing only on summer days, frogs call only on warm-season nights near water; the sound of leaves changes with species and wind speed.

## Scoring categories
- Design: planting design (communities, layering, seasonal change); ecology and right plant, right place; the relationship of plants to space and buildings; maintainability.
- Reconstruction: completeness of the plant inventory and species identification; reconstruction of individual form; reconstruction of communities, groundcover and lawn; fidelity to seasonal state.
