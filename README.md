# emath

[Emela](https://github.com/emela-lang/emela) の数学ライブラリです。線形代数、リー群、因子グラフの最適化を、Emela だけで書きます。

まだ作り始めたところです。作るものと順番は [SPEC.md](SPEC.md) にあります。

| Pome | 中身 | 状態 |
|---|---|---|
| `linalg` | ベクトル、行列、Cholesky 分解、QR 分解 | 作成中 |
| `autodiff` | 微分を運ぶ数 | 作成中 |
| `lie` | 平面の回転 `So2` と姿勢 `Se2` | 作成中。3D は未着手 |
| [`factor-graph`](factor-graph/README.md) | 因子グラフと非線形最小二乗 | 作成中。2D の姿勢グラフを、まとめてでも、増えた分だけでも解ける。間違ったループを捨てられる |

経路生成、制御、SLAM は、別のリポジトリ `emela-robotics` に置く予定です。

座標系、単位、並び順は ROS 2 に合わせています。

## 試す

まだ版を出していないので、`Nyanziba/x` を隣に `emela-x` という名前で clone し、`feat/math` ブランチにしておきます。

```sh
cd lie
emela pome install
emela test
```
