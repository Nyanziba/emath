# emath

[Emela](https://github.com/emela-lang/emela) の汎用の数学ライブラリです。C++ の Eigen の代わりになることを目指し、線形代数、疎行列、リー群、自動微分を、Emela だけで書きます。

まだ作り始めたところです。作るものと順番は [SPEC.md](SPEC.md) にあります。

| Pome | 中身 | 状態 |
|---|---|---|
| `linalg` | ベクトル、行列、分解（LU、Cholesky、LDLT、QR、固有値、特異値） | 作成中 |
| [`autodiff`](autodiff/README.md) | 値と微分を一緒に求める数 `Dual` | 作成中 |
| `lie` | 平面の回転 `So2` と姿勢 `Se2`、空間の回転 `So3` と姿勢 `Se3` | 作成中 |
| [`sparse`](sparse/README.md) | 対称な疎行列と、その連立方程式。少しずつ増えるものも解ける | 作成中 |

`sparse` が連立方程式を解く流れは、[docs/sparse-solve.md](docs/sparse-solve.md) で説明しています。

因子グラフと最適化は [emela-factor-graph](https://github.com/Nyanziba/emela-factor-graph) にあります。経路生成、制御、SLAM は、`emela-robotics` に置く予定です。

座標系、単位、並び順は ROS 2 に合わせています。

## 試す

まだ版を出していないので、[Nyanziba/x](https://github.com/Nyanziba/x) を、このリポジトリの隣に `emela-x` という名前で clone しておきます。

```sh
cd lie
emela pome install
emela test
```
