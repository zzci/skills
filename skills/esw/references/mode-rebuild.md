# Mode 1: Rebuild a scene

## When to use
You have survey data from the site (some combination of 360 panoramas, point cloud, aerial photography and drawings) and the goal is to reproduce an existing building, interior or garden as a 3D scene exactly as it is.

## Stance
Reconstruction is not creation. Nothing in the data may be left out, and nothing absent from the data may be added. Do not repair, beautify or complete; do not straighten what leans, renew what is old, or make flowers bloom that were not in bloom. A part with no data behind it is either left empty or labeled inferred, with its basis and confidence stated. The whole value of a reconstruction is that it can be trusted, and one quiet "improvement" makes everything else untrustworthy.

Let the sources corroborate one another. Look for the same object once in each kind of data: an edge in the point cloud should also be an edge in a panorama and a line on a drawing; a crown in the aerial imagery corresponds to a trunk in the point cloud and bark in a panorama. Where they do not agree, you have found something: either an alteration or a change between two captures, or an error in segmentation or registration. Get to the bottom of it and record it.

Method is entirely free; content is not free at all. The one exception is twigs, leaves and blades of grass that cannot be measured one by one: generate them from the species' growth pattern, constrained by the measured envelope, gap fraction, silhouette and color, and label them statistical reconstruction.

## Confirm before starting
Look for missing information in the data first (file headers, metadata, title blocks, capture information). Only when it cannot be found, make a reasonable assumption, write it at the top of the metrics table, and do not change it quietly afterwards.
- Subject: name, type, age, size, city and latitude/longitude
- Point cloud: format; tripod-mounted, mobile SLAM or airborne; whether already registered; color, intensity, multiple returns; number of stations; nominal accuracy; capture date
- 360 panoramas: number, resolution, whether HDR, poses and timestamps, whether taken at the scan stations
- Aerial (if any): photographs, video, or already-processed orthophoto, DSM or oblique model; GSD; RTK or ground control points; capture date and time
- Drawings and other material (if any): design or as-built, vector or scanned, revision date; plant schedule, heritage-tree records, ordinary photographs
- Reference epoch: which capture is authoritative. Existing condition, seasonal state and water level all follow it
- Scope and tiers: which disciplines are involved; which objects are measured one by one and which are reconstructed statistically; whether furniture, furnishings and temporary objects are included
- Form of the deliverable, toolchain and target hardware

Raw data is read-only. Do all cleaning, conversion and downsampling on copies and keep a record.

## Process
1. Inventory the data, fix the coordinate datum, measure data quality (G1).
2. Register the terrestrial scans, panorama poses, aerial data and drawings; move on only when each meets its threshold. If registration is wrong, everything after it is wrong.
3. Denoise and segment: ground, hardscape, building elements, vegetation, water, temporary objects.
4. Model by discipline, checking item by item against each discipline's reconstruction metrics.
5. Materials and appearance: identify finishes, measure real sizes, remove baked-in lighting.
6. Comparison and verification (G2), then enter the loop in review.md.

## How the standards apply
- All of std-common.md applies; G1 and G2 are hard constraints.
- The reconstruction metrics and presentation metrics of the disciplines involved are hard constraints; where a presentation metric disagrees with the site photography, the photography wins.
- Design metrics are a health check only: log what the existing condition fails in the existing-condition list and change nothing. Each discipline's scale sanity check is there to catch errors of units, scale and registration.

## Scoring categories for this mode
Data inventory and coordinate datum; quality of multi-source registration; labeling and honesty of inferred and statistically reconstructed parts; comparison results at the capture stations, from aerial views and from novel views.

## Tempting shortcuts
- Projecting the panoramas straight onto rough geometry: it always looks right from the original station and falls apart one step away.
- Shipping the oblique-photogrammetry mesh as the product: right from a distance, mush up close.
- Substituting a "close enough" tree, rock or piece of furniture from an asset library for the specific one.
- Showing only the best stations.

When stuck in a local optimum, reconsider: the registration method, ground filtering and individual tree segmentation, the modeling approach (parametric elements, mesh reconstruction or a hybrid; rebuilding branches from the point cloud or generating and fitting to the envelope), the material extraction pipeline, lighting estimation, the rendering pipeline.

## Deliverables
- A layered 3D scene in one coordinate system, with source labels
- A runnable walkthrough that can switch between final render, clay model, point cloud overlay, deviation heat map, coloring by source, and comparison with site photography
- For every station a photo / render / difference triptych; with aerial data, an orthophoto triptych as well
- Accuracy report: registration errors, deviation statistics by object class, coverage, count verification table
- Lists: discrepancies between drawings and existing condition, deformation and defects, inferred and statistically reconstructed parts, removed noise, discrepancies between capture dates
- Where planting is involved, add the tree inventory, patch table and species identification table; where gardens are involved, add contours, slope map and flow-direction map; where there are drawings, add plans, elevations and sections that can be overlaid on them
