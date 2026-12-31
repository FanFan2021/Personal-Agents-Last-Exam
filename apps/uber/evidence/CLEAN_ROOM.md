# Clean-room verification

From the repository root, use a new output path.

```sh
python3 apps/uber/scripts/verify-clean-room.py --base 40393ae0b3678ed39435542f184b6b4c48c08ea4 --output .artifacts/uber/reproduction
```

The script exports the public baseline into two new directories, overlays only the Uber payload on one, verifies both validators, installs the pinned dependencies and Chromium into empty caches and runs each browser suite with separate state. It shares the host OS. Raw PBF extraction and OSRM graph generation are separate [data preparation](../data/cities/README.md) steps.

The [stage report](runs/ten-city/clean-room-report.json) lists commands, timing and relative log paths. The [source manifest](runs/ten-city/source-manifest.json) excludes review evidence to avoid circular hashes. The [artifact manifest](runs/ten-city/artifact-manifest.json) hashes only retained evidence. Full generated screenshots and scratch state stay outside the repository. The publisher verifies a successful run before copying the subset and refuses to overwrite existing evidence.

The separate LifePack dependency lock includes all Apps. Its mismatch after reverting the example manifest is documented in [review disposition](REVIEW_REQUESTS.md).
