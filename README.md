# Photo to Three.js module generator

Writes one Three.js module for each prompt photo through the competition witness. Entry point: `main.py` ->
`async generate(image, seed, witness) -> str | None`. The plan is `ACTIVE_PLAN` in `miner404/versions.py`, the per-prompt
limits are in `miner404/budget.py`.

One draft is reviewed and then rewritten and edited round by round; a round's result stays only when a check on two front
views does not judge it worse than what it replaces. The first round works on pose, silhouette and proportions, the second on
materials and surface patterns, the later ones on details. The writer sees each close-up of the current module next to the
photo. A small helper library (`miner404/factory.js`) is put in front of every module, and the written code calls it.

The object keeps the pose it has in the photo (`miner404/angle.py`, `miner404/tiltpick.py`: renders and arithmetic compared
with the photo's outline).

## Third-party code

See `NOTICE`.
