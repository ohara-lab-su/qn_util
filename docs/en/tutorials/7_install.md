# Running the SiO₂ analysis script

`analyze_sio2_qn.py` looks for `CONTCAR`, `POSCAR`, `POSCAR.vasp`, `aaa.vasp`, and `aaa.cfg`, in that order. `pip install qn-util` also installs `rmc-util`, which provides the converter. For CFG input, set `ELEMENT_INFO` in CFG atom-type order. The SiO₂ example uses `["Si", "O"]`.

From the directory containing the input, run the script from the local checkout.

```bash
python /path/to/qn_util/scripts/analyze_sio2_qn.py
```

For CFG input, `rmc_util.util.cfg2poscar.cfg2poscar()` writes `aaa.vasp`, and the script analyzes that file directly. The working `POSCAR` is left untouched. Qn counts and fractions go to standard output. Set `PARAMETER_MODE` to `"manual"` to use the embedded `QN_CONFIG` or `"rmc_dat"` to read the `[ SNC ]` section of a free-format DAT file.
