# Changelog

[![en](https://img.shields.io/badge/lang-en-red.svg)](CHANGELOG.md)
[![ja](https://img.shields.io/badge/lang-ja-yellow.svg)](CHANGELOG.ja.md)

[![GitHub](https://img.shields.io/badge/GitHub-ohara--lab--su%2Fqn_util-181717?logo=github)](https://github.com/ohara-lab-su/qn_util/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Documentation-222222?logo=githubpages&logoColor=white)](https://ohara-lab-su.github.io/qn_util/en/)
[![Ohara Lab](https://img.shields.io/badge/Ohara%20Lab-Home-4B5563?logo=homeassistant&logoColor=white)](https://ohara-lab-su.github.io/index.en.html)

## v0.0.9 (2026-12-31)

- Because numerous critical bugs were found in the changes made over the preceding
  24 hours, this release reverts
  the v0.0.8 changes to SNC input, Qn analysis, FNC and CSV output,
  and script installation. These now use the v0.0.7 implementation.
  The only differences between `main` just before the [v0.0.8](https://github.com/ohara-lab-su/qn_util/pull/19)
  update and the [v0.0.9 rollback](https://github.com/ohara-lab-su/qn_util/pull/20) are the version
  in `pyproject.toml` and the changelogs. The v0.0.8 tag remains in place.
  <!-- modified by K.NAKADA (kengo.nakada@gmail.com,kengo.nakada@mat.shimane-u.ac.jp) -->

## v0.0.8 (2026-12-31)

- Use explicit branching and iteration when loading Qn neighbourhood
  conditions, counting Qn, writing FNC and CSV files, and locating scripts.
  The Qn counts and generated files matched v0.0.7 for the existing SiO₂
  structure and SNC input.
  <!-- modified by K.NAKADA (kengo.nakada@gmail.com,kengo.nakada@mat.shimane-u.ac.jp) -->

## v0.0.7 (2026-12-24)

- bugfix
  <!-- modified by K.NAKADA (kengo.nakada@gmail.com,kengo.nakada@mat.shimane-u.ac.jp) -->

## v0.0.6 (2026-12-24)

- bugfix
  <!-- modified by K.NAKADA (kengo.nakada@gmail.com,kengo.nakada@mat.shimane-u.ac.jp) -->

## v0.0.5 (2026-12-22)

- Use the Python selected by python when launching Python files directly.
  <!-- modified by Kengo NAKADA (kengo.nakada@gmail.com) -->

## v0.0.4 (2026-12-22)

- Exposed the installed distribution version through the package
  `__version__` and `version.py`'s `version()`. Manage the version in
  pyproject.toml.
  <!-- modified by Kengo NAKADA (kengo.nakada@gmail.com) -->

## v0.0.3, 2026.12.18

- Standardized the annotations in `qn_util.install.install()` on `typing` types.
  The destination uses `Optional[Path]` and the return type uses `List[Path]`.
  Calls, copying behavior, and the Python requirement (3.10+) are unchanged.

## v0.0.2

- Restored support for RMC_POT CFG input in the SiO₂ analysis script after the RMC package split. The script calls `rmc_util.util.cfg2poscar.cfg2poscar()` directly in place of the former `RmcPot.cfg2poscar()` method and counts Qn species from the generated `aaa.vasp`. It leaves the working `POSCAR` untouched.
- Aligned the package and script imports with the `qn_util` namespace and declared `rmc-util>=0.2.0` as the converter dependency. VASP input priority, SNC-based Qn counting, and the standard output format are unchanged.
- Documented how to specify elements in CFG atom-type order and run the script from a source checkout in the input directory.

## v0.0.1, 2026.10.29

- Organized the Pages documentation.
- Renamed the package namespace from `qn` to `qn_util`.
- Moved examples under `scripts/` for copying into the working directory with `qn_util install`.

## v0.0.0

- Organized the existing code and added a basic README.
