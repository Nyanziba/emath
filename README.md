# emath

[Emela](https://github.com/emela-lang/emela) の数学ライブラリです。線形代数、リー群、因子グラフの最適化を、Emela だけで書きます。

まだ作り始めたところです。作るものと順番は [SPEC.md](SPEC.md) にあります。

| Pome | 中身 | 状態 |
|---|---|---|
| `linalg` | ベクトル、行列、分解 | 作成中 |
| `lie` | `SO2`、`SE2`、`SO3`、`SE3` | 未着手 |
| `factor-graph` | 因子グラフと非線形最小二乗 | 未着手 |

経路生成、制御、SLAM は、別のリポジトリ `emela-robotics` に置く予定です。

## 試す

まだ版を出していないので、`Nyanziba/x` を隣に `emela-x` という名前で clone し、`feat/math` ブランチにしておきます。

```sh
cd linalg
emela pome install
emela test
```
