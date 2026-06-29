# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

First extraction of the proven forcing + config + calibration scaffolding
pipeline (formerly `setup_watershed.py` in a study repo) into a reusable, tested
package. Nothing has been released yet; everything below ships in the first
tagged version.

### Added

- `mnished-builder new`: generate a complete MNiShed calibration study from a
  one-screen watershed config (USGS gauge ID, projection, forcing period,
  warm-start parameters). Writes, under the study root, the per-decade
  calibration scaffolding (`decades/<start>-<end>/params.yml`, the driver
  scripts) and the GRASS forcing-data pipeline scripts (`<name>_pipeline*.sh`)
  that drive the GRASS-addon producers, plus the SLURM submission script and
  shared study-root helpers.
- `mnished-builder validate`: a pre-flight that checks a built MNiShed config and
  its forcing CSV against MNiShed's input contract (`mnished.io.validate_inputs`),
  reporting every contract problem at once and distinguishing errors (exit 1)
  from warnings (`--strict` promotes warnings to failures too). MNiShed is an
  optional dependency (`pip install 'mnished-builder[validate]'`); study
  generation does not need it.
- The generated `run.sh` runs the input-contract check automatically as a
  pre-flight before each Dakota run.
- Watershed config supports a nested `grass:` block (`location` / `epsg`) with the
  legacy flat `grass_location` / `grass_epsg` keys still accepted, a configurable
  decade `span`, and a `scaffold:` block (`params_template`, `driver_python`,
  `conda_env`, `output_subdir`).
- Pure-Python implementation (`pyyaml` only): the package emits shell scripts that
  call the GRASS addons rather than importing GRASS, so its generation logic is
  fully testable without a GRASS install.

[Unreleased]: https://github.com/MNiMORPH/MNiShed-builder/commits/main
