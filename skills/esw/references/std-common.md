# Common standards

These apply to every task. Metrics fall into three classes (design, reconstruction, presentation), and the mode decides how binding each class is (see section 3 of SKILL.md).

## G0 Rules for values
- Give every item a measured or simulated value with evidence (a measurement taken in the model, script output, a simulation result, deviation statistics, a comparison image) and record it in the metrics table. "Looks fine by eye" does not count. If it was never computed, write "unverified". If it does not apply, write "not applicable" and the reason.
- Metrics are a floor. Meeting all of them only shows that nothing is wrong; whether the result is good is for the review committee to judge.
- Sources of values. A value followed by a code and clause in square brackets was read against the published text of that code in December 2026. [practice] marks a target this skill sets from common professional practice; it is not a code provision. [unconfirmed] marks a value that could not be checked against its source text. Values with no tag in the reconstruction and presentation sections are this skill's own targets.
- Before starting, check code values against the provisions in force at the project location: national codes are revised often, and local codes and planning conditions are frequently stricter. Where they conflict, the provision in force wins; note it. For a project outside mainland China, replace the code values with the local code and keep the [practice] targets.
- Reconstruction accuracy follows the USIBD Level of Accuracy specification (ranges at the 95% confidence level): LOA20 is 15–50 mm, LOA30 is 5–15 mm, LOA40 is 1–5 mm, LOA50 is under 1 mm [USIBD C120 v2.0, 2016; check the current edition]. Claimed accuracy must not exceed what the data supports; where the data cannot reach a tolerance, relax it to twice the measured noise and note it.
- Every reconstructed object carries a source label and a confidence level: measured from point cloud / measured from aerial / corroborated by panorama / from drawings / statistical reconstruction / inferred.

Code editions cited (Chinese national and industry standards). The mandatory general codes of the GB 55xxx series outrank the older standards; GB 50016 is cited only for numbers that GB 55037 now states in performance terms.
- Mandatory general codes: GB 55014-2021 (landscape and greening projects), GB 55015-2021 (energy and renewables), GB 55016-2021 (building environment), GB 55019-2021 (accessibility), GB 55030-2022 (waterproofing), GB 55031-2022 (civil buildings), GB 55037-2022 (fire protection), GB 55038-2025 (residential projects).
- Buildings: GB 50016-2014 (2018 edition), GB 50352-2019, GB 50180-2018, GB 50096-2011, GB 50033-2013, GB/T 50034-2024, GB 50189-2015, GB/T 50378-2019 (2024 edition), GB 50345-2012, GB 50037-2013, GB 50203-2011, GB 50209-2010, GB 50222-2017, GB 50084-2017, GB 50763-2012, GB/T 18091-2015, JGJ 100-2015, JGJ/T 331-2014, JGJ 345-2014.
- Landscape and site: GB 51192-2016 (parks), GB 50420-2007 (2016 edition), CJJ 83-2016 (grading), GB 50400-2016 (rainwater), GB/T 51345-2018 (sponge city), JGJ 155-2013 (planted roofs), JGJ/T 163-2008 (night lighting), GB 3096-2008 (noise), GB 34272-2025 (small play equipment).

## G1 Data and datum (reconstruction)
- Inventory: for every file record format, units, coordinate system and vertical datum, coverage, capture time, device and nominal accuracy. For drawings record the sheet title, scale and revision, decide whether they are design or as-built drawings, and extract the grid, levels, dimensions, room names, door and window schedules and finish schedules. For aerial data also record GSD, overlap, and RTK or ground control points.
- Coverage map: for buildings and interiors by room, facade and roof; outdoors by whether there is data both above and below the canopy, above only, below only, or neither. List areas with no data separately.
- Quality: measure point cloud noise σ on at least 10 flat hard surfaces of about 0.5 m × 0.5 m; compute point spacing; record season, weather and wind at capture.
- Shift large coordinates to a local origin first and record the offset (single-precision floats resolve only about 0.1 m at magnitudes of 10⁶ m). Downsample only for speed; compute accuracy statistics at the original density.
- Coordinate system: with drawings, align to the grid and take ±0.000 at the ground-floor level; without drawings, use the aerial geodetic coordinates or the scanner's local coordinates. The Z axis is plumb; check north against shadow directions.
- Register and compute accuracy against hard surfaces only, never vegetation or water.
- Registration RMSE between terrestrial scan stations: tripod-mounted ≤ 5 mm, indoor SLAM ≤ 15 mm, outdoor SLAM ≤ 20 mm; no doubled layers of points on the same wall or the same trunk.
- Aerial check-point RMSE: horizontal ≤ 2 × GSD, vertical ≤ 3 × GSD; disagreement with the terrestrial point cloud on hard surfaces ≤ 20 mm or 2 × GSD, whichever is larger.
- Panorama pose: reprojection error median ≤ 0.2°, 95th percentile ≤ 0.5°. Multi-lens panoramas have stitching parallax on anything closer than about 1 m; do not use that near field as geometric evidence.
- If the sun azimuth computed from capture time and latitude/longitude differs from the shadows in the imagery by more than 3°, check the timestamp, time zone and north direction first.
- Check the scale of every drawing with at least 3 written dimensions in two directions. Take quantities from written dimensions, not from scaling off the sheet.
- Remove and log noise: phantom images from mirrors and glass, motion trails of people and vehicles, edge fliers, multipath, ghosting of wind-blown vegetation, mirror images and holes on water. Noise is never modeled as geometry.
- Do not model details smaller than 3 × the point spacing from the point cloud. Derive glass, mirrors, very dark and highly reflective surfaces from their frames and the imagery. Extend adjacent surfaces across occlusions. Underwater, above-ceiling and in-wall elements can only come from drawings or inference. Label the source in every case.
- Trees and thin elements in an oblique-photogrammetry mesh are outer envelopes only; do not use them as geometry.
- After denoising, at least 98% of points belong to an object, or to a named "not modeled" class with a stated reason.
- When sources conflict: geometry follows the point cloud; appearance follows the panoramas and aerial imagery; names, levels, grid and concealed construction follow the drawings. Log discrepancies caused by different capture dates separately. Put any drawing dimension that differs from the measurement by more than 20 mm on the discrepancy list; do not alter either side to fit the other.
- Deformation is information. Idealization (orthogonal, plumb, level, uniform thickness) is allowed only where the deviation stays within the tolerance for that class; beyond it, model as measured and list it.
- Reproduce existing defects as they are (cracks, spalling, missing pieces, leaks, patches, later-added pipes and cables). Do not reproduce faces, license plates, or personal information on screens and paper.

## G2 Comparison and verification (reconstruction)
- Hold out at least 20% of the panoramas for acceptance only.
- For every panorama, render an equirectangular panorama from the same pose at the same resolution: sun computed from the capture time, sky state estimated from the panorama, luminaires on or off and doors, windows and curtains open or closed as captured, exposure and white balance matched.
- Angular deviation of hard-edge contours: median ≤ 0.2°, 95th percentile ≤ 0.5°.
- Semantic segmentation IoU: large-surface classes ≥ 0.90 (≥ 0.85 for outdoor views containing vegetation); small elements such as doors, windows and columns ≥ 0.80.
- Perceptual similarity targets on hard-surface regions: SSIM ≥ 0.70, LPIPS ≤ 0.30 (mask out unmodeled people and temporary objects first). Report the distribution over all stations and the worst 5.
- Mean color difference ΔE00 ≤ 5 for each main material region, ≤ 3 for key materials.
- Aerial: render from the same poses, and also produce an orthophoto of the same extent and resolution. Hard-edge deviation 95% ≤ 3 × GSD or 30 mm, whichever is larger; ground-cover classification IoU ≥ 0.85; shadow outlines match.
- With drawings, cut plans, elevations and sections from the model at the same scale and overlay them.
- Novel views: the result also holds between stations and from angles never photographed, with no stretched projected textures and no holes. With the clay model overlaid on the point cloud, no out-of-tolerance gaps or interpenetration are visible.
- NeRF or Gaussian splatting may serve as a reference layer or a presentation layer; it cannot replace a measurable, semantically labeled model.

## G3 Light and exposure (presentation)
- Compute the sun position from latitude, longitude, date and time; do not place it by hand. The sun's angular diameter is 0.53°, so shadow penumbra width ≈ distance from the occluder × 0.0093. Light patches cast through perforated panels, lattices and gaps between leaves soften at the same ratio; the patches under a tree are pinhole images of the sun.
- Physical quantities: horizontal illuminance on the ground is about 100 000 lx at clear noon and about 5 000–20 000 lx at overcast noon; deep shade receives 5%–20% of the open-ground value; interior artificial lighting is 100–500 lx. Exposure: clear daylight outdoors EV100 ≈ 15, overcast ≈ 12–13, interiors ≈ 6–8, floodlit night scenes ≈ 3–5.
- Interior and exterior differ by 7–9 stops. Let the view out of the window overexpose as a real camera would, or use restrained exposure blending; do not compress inside and outside to the same brightness.
- Color temperature: direct noon sunlight about 5500 K, overcast about 6500–7500 K, sunrise and sunset about 2000–3500 K. Shadows on a clear day are lit by skylight at about 7000–10 000 K, so they are blue, not gray. Luminaires use real luminous flux and IES distributions.
- Global illumination has no light leaks; every object has a contact shadow and nothing floats; the color bleeding of indirect light agrees with the adjacent materials.
- Compute outdoor aerial perspective from visibility (clear 20–50 km, light haze 5–10 km, fog < 1 km): distant contrast decays as exp(−3.912 × distance ÷ visibility).
- Apart from light sources, specular highlights and the overexposed view through windows, fewer than 1% of pixels clip to pure black or pure white.

## G4 Camera, walkthrough and performance (presentation)
- Eye height: standing 1.5–1.7 m, seated 1.1–1.2 m; aerial camera positions no higher than 120 m.
- Full-frame equivalent focal length: exteriors 24–50 mm, interiors 16–24 mm, details 50–100 mm, plant close-ups 85–135 mm. Verticals are vertical and the horizon is level, within 0.1°. Aperture f/8–f/11.
- Walkthrough: walking speed 0.8–1.4 m/s, step frequency about 1.7–2 Hz, vertical bob of the viewpoint ≤ 3 cm; video uses a 180° shutter.
- Real time: 4K at ≥ 60 fps on the target hardware, 1% low ≥ 50 fps, no visible LOD popping, shadow flicker or vegetation pop-in; grass and groundcover within 30 m of the camera are geometry. Offline: long edge of final images ≥ 3840 px, no visible noise at 100% zoom.

## G5 General material rules (presentation)
- PBR values fall within measured ranges: non-metal base color sRGB 30–240, dielectric F0 ≈ 0.04, glass refractive index 1.52, water 1.33. Reference albedo: new asphalt about 0.05, aged asphalt about 0.12, aged concrete 0.2–0.3, new concrete 0.4–0.55, red brick 0.2–0.4, light granite 0.3–0.4, white paint 0.7–0.85, grass 0.2–0.25, dry soil 0.2–0.3, wet soil about 0.1.
- At final image resolution every screen pixel maps to at least 1 texel; no tiling repetition is recognizable within a frame; on any surface larger than 1 m², neither roughness nor albedo is constant.
- No zero-radius sharp edges (bevel 0.5–5 mm depending on the material) and no zero-thickness facings (model real thickness wherever the edge is visible).
- Surfaces darken and become glossier when wet, porous materials most of all.
- Weathering and wear have causes. In designed scenes, derive them from the assumed age since completion, orientation, rainwater paths and intensity of use. In reconstructed scenes, reproduce the position, shape and extent seen in the imagery: that is data, not an optional distressing effect.
- In reconstructed scenes, base-color textures carry none of the shadows or highlights of the source imagery; relight at a different time and the original shadows do not appear in the frame.

## G6 Conditions, people and sound (presentation)
- Required conditions: 9:00, 12:00 and 15:00 on each of the spring equinox, summer solstice, autumn equinox and winter solstice; a night scene at blue hour; overcast; during rain and after rain. In rebuild mode, produce only the conditions the data supports and label the rest as extrapolated.
- The number of people follows function and time of day; their lighting and contact shadows agree with the scene; clothing fits the season; no cutout people whose lighting does not match.
- For walkthroughs with sound: spatialize sources and compute occlusion; a point source falls about 6 dB per doubling of distance; footsteps change with the ground material.

## Common scoring categories
Photorealism and image fidelity; immersion and sense of place; completeness of the deliverable and runtime performance; overall wow factor.
