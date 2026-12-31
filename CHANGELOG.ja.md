# 変更履歴

[![en](https://img.shields.io/badge/lang-en-red.svg)](CHANGELOG.md)
[![ja](https://img.shields.io/badge/lang-ja-yellow.svg)](CHANGELOG.ja.md)

[![GitHub](https://img.shields.io/badge/GitHub-ohara--lab--su%2Fqn_util-181717?logo=github)](https://github.com/ohara-lab-su/qn_util/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Documentation-222222?logo=githubpages&logoColor=white)](https://ohara-lab-su.github.io/qn_util/ja/)
[![Ohara Lab](https://img.shields.io/badge/Ohara%20Lab-Home-4B5563?logo=homeassistant&logoColor=white)](https://ohara-lab-su.github.io/index.ja.html)

## v0.0.9 (2026-12-31)

- 直前の24時間に行った一連の修正に致命的な不具合が多数見つかったため、
  v0.0.8 の変更を取り消し、SNC の読み込み、Qn 集計、FNC・CSV の出力と
  スクリプト配置を v0.0.7 の実装に戻しました。
  [v0.0.8 の変更](https://github.com/ohara-lab-su/qn_util/pull/19)を取り込む直前の `main` と、
  [復元版 v0.0.9](https://github.com/ohara-lab-su/qn_util/pull/20) の差は、
  `pyproject.toml` の版番号と変更履歴だけです。v0.0.8 のタグも残しました。
  <!-- modified by K.NAKADA (kengo.nakada@gmail.com,kengo.nakada@mat.shimane-u.ac.jp) -->

## v0.0.8 (2026-12-31)

- Qn の近接条件の読込み・集計、FNC・CSV の出力、スクリプト配置で条件分岐と
  反復を明示しました。既存の SiO₂ 構造と SNC 入力で、Qn 分布と出力ファイルが
  v0.0.7 と一致しました。
  <!-- modified by K.NAKADA (kengo.nakada@gmail.com,kengo.nakada@mat.shimane-u.ac.jp) -->

## v0.0.7 (2026-12-24)

- bugfix
  <!-- modified by K.NAKADA (kengo.nakada@gmail.com,kengo.nakada@mat.shimane-u.ac.jp) -->

## v0.0.6 (2026-12-24)

- bugfix
  <!-- modified by K.NAKADA (kengo.nakada@gmail.com,kengo.nakada@mat.shimane-u.ac.jp) -->

## v0.0.5 (2026-12-22)

- Python ファイルの直接起動で、python で選ばれた Python を使用する。
  <!-- modified by Kengo NAKADA (kengo.nakada@gmail.com) -->

## v0.0.4 (2026-12-22)

- パッケージの `__version__` と `version.py` の `version()` で、
  インストールした配布物の版を取得できる。版番号は pyproject.toml で管理する。
  <!-- modified by Kengo NAKADA (kengo.nakada@gmail.com) -->

## v0.0.3, 2026.12.18

- `qn_util.install.install()` の型注釈を `typing` の記法に統一し、コピー先を
  `Optional[Path]`、戻り値を `List[Path]` とした。呼び出し方、コピー処理、
  対応 Python（3.10 以上）に変更はない。

## v0.0.2

- RMC_POT の CFG を入力に使う SiO₂ 解析スクリプトが、RMC パッケージ分離後も動作するよう修正。旧 `RmcPot.cfg2poscar()` の代わりに `rmc_util.util.cfg2poscar.cfg2poscar()` を直接呼び、生成した `aaa.vasp` から Qn 分布を集計する。作業用 `POSCAR` は作成・更新しない。
- パッケージ入口と解析スクリプトの import パスを `qn_util` に揃え、変換関数を提供する `rmc-util>=0.2.0` を依存関係に指定した。VASP 入力の探索順、SNC に基づく Qn 判定と標準出力の集計形式は従来どおり。
- README と公開ドキュメントに、CFG の型番号順に元素を指定し、ソースツリーのスクリプトを作業ディレクトリから実行する手順を追加した。

## v0.0.1, 2026.10.29

- pages 整理
- ネームスペースを qn --> qn_util
- example を scripts として qn_util install デカレンへとコピー

## v0.0.0

- 最低限の使っていたコードの整理と最低限のREADMEの作成
