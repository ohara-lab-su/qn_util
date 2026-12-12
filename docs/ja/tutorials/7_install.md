# SiO₂ 解析スクリプトの実行

`analyze_sio2_qn.py` は `CONTCAR`、`POSCAR`、`POSCAR.vasp`、`aaa.vasp`、`aaa.cfg` の順に入力を探します。`pip install qn-util` で変換に使う `rmc-util` も導入されます。CFG を使う場合は、`ELEMENT_INFO` を CFG の型番号順に設定します。SiO₂ の設定例は `["Si", "O"]` です。

入力ファイルがあるディレクトリで、ローカルのソースにあるスクリプトを実行します。

```bash
python /path/to/qn_util/scripts/analyze_sio2_qn.py
```

CFG 入力では `rmc_util.util.cfg2poscar.cfg2poscar()` が `aaa.vasp` を作り、スクリプトがそのファイルを直接解析します。作業用 `POSCAR` は作成・更新しません。Qn の個数と比率は標準出力に表示します。`PARAMETER_MODE` が `"manual"` の場合はスクリプトの `QN_CONFIG`、`"rmc_dat"` の場合は自由形式 DAT の `[ SNC ]` を使います。
