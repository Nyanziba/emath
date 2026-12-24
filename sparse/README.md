# sparse

ほとんどの要素が 0 の、大きな対称行列の連立方程式を解く Pome です。数の型は `Float` だけです。

## 解く

0 でない要素だけを `(行, 列, 値)` で並べます。対称なので、`(1, 0)` と `(0, 1)` は片方だけを書きます。

```emela
import Linalg.Vector
import Sparse.Cholesky
import Sparse.Symmetric

a = Symmetric.from_triplets(
  3,
  [(0, 0, 2.0), (1, 1, 2.0), (2, 2, 1.0), (1, 0, -1.0), (2, 1, -1.0)],
)
b = Vector.from_list([0.0, 0.0, 1.0])
x = Cholesky.factor(a).map(|c| c.solve(b))
# x は Some で、中身は 1、2、3（丸め誤差を除く）
```

手で確かめられます。行列は次の形です。

```
 2 -1  0     1     2 - 2     = 0
-1  2 -1  ×  2  = -1 + 4 - 3 = 0
 0 -1  1     3    -2 + 3     = 1
```

`factor` は、行列が正定値でないと `None` を返します。ただし、大きい行列が特異なことは、丸め誤差に隠れて見つからないことがあります。その場合は、とても大きい数の答えになります。`factor` の結果は、右辺を変えて何度でも使えます。

## 中身

| モジュール | 役目 |
|---|---|
| `Symmetric` | 対称な疎行列を作る、ベクトルに掛ける |
| `Cholesky` | 分解して解く |
| `Growing` | 未知数と式が少しずつ増える連立方程式を、変わった所だけ解き直す |
| `Element` | 少しの未知数だけに触れる、小さい密な行列。大きな行列はこれらの和 |
| `Ordering` | 0 がなるべく残る、未知数を消す順番（近似最小次数法） |
| `Structure`、`Elimination` | 似た列をまとめ、小さい密な行列に分けて分解する（マルチフロンタル法） |
| `Tile` | 3×3 のかたまりの計算 |
| `Flat`、`Table` | リストを作らずに作る配列と、少しずつ書き換える大きい配列 |

上の 3 つが使うための入り口です。下のものは、連立方程式を小さい行列の和として直接渡したいときに使います。因子グラフのライブラリ [emela-factor-graph](https://github.com/Nyanziba/emela-factor-graph) は、`Growing`、`Element`、`Structure`、`Elimination`、`Tile`、`Table` を使います。
