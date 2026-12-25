# 疎な連立方程式を解く流れ

Pome `sparse` の `Ordering`、`Structure`、`Elimination`、`Growing` が、どの順で何を渡し合うかを説明します。`Cholesky` を呼ぶだけなら、[sparse/README.md](../sparse/README.md) で足ります。この方法を選んだ理由は [SPEC の 6 章](../SPEC.md#6-sparse)に、測った速さは 7 章の[「`sparse` の速さ」](../SPEC.md#sparse-の速さ)にあります。

## 全体の流れ

<details><summary>元のコード</summary>

- `sparse/src/ordering.emel`：`Step`、`minimum_degree`、`eliminated`
- `sparse/src/structure.emel`：`Front`、`Structure`、`analyze`、`analyze_part`、`forest`、`grouped`、`absorbed`、`fronts_from`、`placed`、`targeted`
- `sparse/src/elimination.emel`：`System`、`fill`、`sum_of_tiles`、`sum_of_vectors`、`Eliminated`、`eliminate_front`、`Factor`、`factor`、`without_remainder`、`solve`、`solve_for`、`forward`、`back`
- `sparse/src/element.emel`：`Element`
- `sparse/src/symmetric.emel`：`elements`
- `sparse/src/cholesky.emel`：`factor`、`solve`

</details>

行列は、少しの未知数だけに触れる小さい行列（`Element`、以下「要素」）の和として渡します。`cliques` は、要素ごとに、触れる未知数の番号を並べたものです。

フロントは、まとめて消す列と、そこに 0 でない数が出る「下の行」からなる、小さい密な行列です。

```mermaid
flowchart TD
  cliques(["cliques と<br>未知数の大きさ"])
  numbers(["要素の数値<br>（Element）"])
  order["消す順番を決める<br>minimum_degree"]
  group["フロントに分け、<br>数値を足す先を<br>決める<br>analyze"]
  fill["数値を足し込む<br>fill"]
  eliminate["フロントを<br>葉から根へ消す<br>eliminate_front"]
  back["根から葉へ<br>値を求める<br>back"]
  x(["答え"])

  cliques --> order
  order -- "Step の並び" --> group
  cliques --> group
  group -- "Structure" --> fill
  numbers --> fill
  fill -- "System" --> eliminate
  eliminate -- "子の残りを<br>親へ" --> eliminate
  eliminate -- "Factor" --> back
  back --> x

  classDef symbolic fill:#fff0d6,stroke:#c77700,color:#222
  classDef numeric fill:#dcefff,stroke:#1f6fb2,color:#222
  class order,group symbolic
  class fill,eliminate,back numeric
```

| 渡すもの | 中身 |
|---|---|
| `Step` | 消す未知数と、そのとき結び付いている、まだ消していない未知数。並びは、最後に消すものが先頭 |
| `Structure` | フロントの並び（子が親より先）と、要素の数値を足す先 |
| `System` | 要素の数値を足し終えた行列と右辺 |
| `Factor` | フロントごとの `L` と、途中まで計算した右辺 |

橙の 2 段は、どちらも `Structure.analyze` の中で行われ、要素の数値を見ません。`cliques` と大きさが同じで数値だけが違うなら、1 つの `Structure` を使い回し、`fill` からやり直せます。

`Elimination.solve` は、`fill` が作った `System` を受け取り、残りの青い 2 段を続けて行います。右辺だけを変えて何度も解くときは、`Elimination.factor` の結果を `Elimination.solve_for` に渡します。`solve` は消しながら右辺も計算しますが、`solve_for` は新しい右辺を葉から根へ計算し直して（`forward`）から、`back` を呼びます。

`Cholesky` は、`Symmetric` の 3 行を 1 つの未知数として、この流れを呼びます。`Cholesky.factor` は、呼ぶたびに `Structure` を作り直します。

## 番号の種類

<details><summary>元のコード</summary>

- `sparse/src/structure.emel`：`Front`、`Structure`、`NOWHERE`、`turned`、`places`、`analyze_part`、`forest`、`grouped`、`absorbed`、`started`、`fronts_from`、`sorted`、`placed`、`targeted`、`target_of`
- `sparse/src/ordering.emel`：`Step`
- `sparse/src/elimination.emel`：`Outcome`、`Factoring`、`Reduction`、`Remainder`、`sum_of_tiles`、`sum_of_vectors`、`eliminate_front`、`factor`、`solve`、`solve_for`、`by_unknowns`
- `sparse/src/growing.emel`：`Loose`、`Node`、`with_unknowns`、`placed`、`tiles_by_place`、`built`、`places_of`、`solve`

</details>

どの番号も、ただの `Int` です。取り違えても、型では見つかりません。

| 番号 | 付け方 | 出てくる所 |
|---|---|---|
| 未知数 | 呼ぶ側が並べた順 | `cliques` と `Step`（`Growing` の中では、解くたびに振り直したもの）、`Growing` の `Loose` |
| タイル | 未知数を番号順に並べ、行列の 3 行ごとに 1 つ振る | `Solved` と `solve_for` の並び、`Undetermined`、`Stuck` |
| 場所（place） | タイルを、消す順に並べ直して振る | `Front` の `first` と `below`、`Structure` の `starts` と `vectors`、`Remainder` の `places`、`Stopped` |
| 足す先（target） | 全フロントの消す列を 1 本につないだ配列の位置 | `Front` の `start`、`Structure` の `targets` |

- **場所の順は、`Ordering` が決めた消す順と同じとは限りません。** 木の枝ごとにまとめて、子が親より先に来るように並べ直します。
- **`targets` と `vectors` の負の数には意味があります。** −1 は、足さずに捨てる印です。`targets` の −2 以下は、転置してから足す印です。要素の中と場所とで未知数の前後が逆になると、転置が要ります。
- **場所は、その `Structure` の中でしか通じません。** `Growing` は解くたびに `Structure` を作るので、フロントの行をタイルの番号で覚えておき、使うときに今の場所へ直します。

## フロントを 1 枚ずつ消す

<details><summary>元のコード</summary>

- `sparse/src/elimination.emel`：`System`、`Eliminated`、`Remainder`、`Reduction`、`eliminate_front`、`with_tiles`、`with_loads`、`factored`、`damped`、`descended`、`factor`、`without_remainder`、`Factoring`、`solve`、`Outcome`
- `sparse/src/structure.emel`：`Front`、`row_at`、`places`、`grouped`、`absorbed`
- `sparse/src/tile.emel`：`inverse_factor`
- `sparse/src/growing.emel`：`Loose`、`Node`、`solve`、`built`、`places_of`
- `sparse/src/cholesky.emel`：`factor`

</details>

`eliminate_front` は、フロント 1 枚を次の順に計算します。

1. 自分が消す列の数値を、`System` から写す。
2. 子の `Remainder` を足す。どの行に足すかは、`places` の場所から決める。
3. 要素の数値だけを足した対角の `damping` 倍を、対角に足す。
4. 消す列を `L` に書き換え、残りの列からその積を引く。`L` の対角のタイルは、逆行列にして持つ。
5. 右辺も同じように進める。

消し終えたフロントは、下の行の場所を付けて `Remainder` にし、親の番まで待たせます。待たせ方は、`eliminate_front` を呼ぶ 2 つの関数で違います。

| | `Elimination.factor` | `Growing.solve` |
|---|---|---|
| 親を待つ残りの置き場 | スタック。上から `Front.children` 枚を取る | 場所ごとの表。下の行のうち最初のものを消すフロントが取る |
| 親に足したあとの残り | 捨てる | 持っておく。子を残して親を消し直すときに、また足す |
| `damping` | 引数で受け取る | いつも 0 |

値の決まらない行があると、`eliminate_front` は `Stopped` で場所を返します。それを、`Elimination` の `factor` と `solve` はタイルの番号、`Growing.solve` は未知数の番号に直して返します。`Cholesky.factor` は `None` だけを返します。

## 増えた分だけ解き直す

<details><summary>元のコード</summary>

- `sparse/src/growing.emel`：`Growing`、`Node`、`with_unknowns`、`with_elements`、`with_replaced`、`cleared`、`elements_at`、`solve`、`places_of`、`owners_of`、`lifted`、`Hung`、`built`、`substituted`、`carried`、`is_any`、`stepped`、`are_within`
- `sparse/src/structure.emel`：`analyze_part`、`forest`、`grouped`、`absorbed`、`MOST_MISSING`、`MOST_PIVOTS`、`tiles_in`、`placed`、`targeted`、`NOWHERE`
- `sparse/src/ordering.emel`：`minimum_degree`、`delayed`、`first_degrees`、`eliminated`、`sorted_in`
- `sparse/src/elimination.emel`：`fill`、`sum_of_tiles`、`sum_of_vectors`、`eliminate_front`、`substitute_front`

</details>

考え方は [SPEC の 6.3](../SPEC.md#63-増えた分だけ解き直す)にあります。ここでは、`Growing.solve` がほかのモジュールに渡すものを見ます。図は、鎖につないだ 12 個の未知数（0〜11）に、12 を足したときのフロントの木です。

```mermaid
flowchart TD
  subgraph before["足す前"]
    direction LR
    b0["0"] --> b1["1〜5"] --> b6["6〜11"]
  end
  subgraph after["12 を 11 につないで解いたあと"]
    direction LR
    a0["0"] --> a1["1〜5"] -- "前の残りを<br>また足す" --> a6["6"] --> a7["7〜12"]
  end
  before --> after

  classDef kept fill:#dcefff,stroke:#1f6fb2,color:#222
  classDef redone fill:#fff0d6,stroke:#c77700,color:#222
  class b0,b1,a0,a1 kept
  class b6,a6,a7 redone
```

箱がフロントで、中の数はそこで消す未知数です。箱と箱をつなぐ矢印は、子から親へ向きます。青は残すフロント、橙は取り除くフロントと、新しく作るフロントです。

1. 新しい未知数、新しい要素や数値を替えた要素がつなぐ未知数、`cleared` した未知数と同じ要素に入っている未知数を集める。それを消したフロントから根までを取り除く。図では 6〜11 の 1 枚。
2. 取り除いたフロントの未知数と新しい未知数に、0 から番号を振り直し、`Structure.analyze_part` に渡す。

   | 引数 | 中身 | 図の場合（6〜12 が 0〜6 になる） |
   |---|---|---|
   | `cliques` | その未知数に触れる要素すべて。前からある要素も入る。残すフロントの未知数は、番号の代わりに、タイルの数を負にして書く | 5 と 6 のばねは `[-1, 0]` |
   | `ties` | 残した部分木ごとに、その根の下の行の未知数。要素が直接つないでいなくても、もう結び付いているため | `[[0]]` |
   | `last` | 新しい要素がつなぐ未知数。最後に消す | `[5, 6]` |

3. 同じ要素の数値を `fill` に渡す。残すフロントの未知数に触れるタイルは捨てられる。そのフロントを消したときに、もう足してあるため。
4. 残した部分木の `Remainder` を表に置いてから、新しいフロントを順に消す。
5. 根から葉へ値を求める。
   - 新しく作ったフロントの値は、そのまま書き込む。
   - 残したフロントは、下の行の値がどれか変わったときだけ計算し、変化がすべて `limit` 以下なら、前の値のままにする。その場合も子のフロントは調べる。もっと上の、変わった値を使っているかもしれないため。下の行の値が 1 つも変わっていなければ、その下の部分木ごと飛ばす。
   - `limit` を前より小さくしたときだけは、全部のフロントを計算する。新しく作ったフロントも、変化が `limit` 以下なら前の値のままにする。足したばかりの未知数なら、0 のまま残る。

## 動かして確かめる

<details><summary>元のコード</summary>

- `sparse/src/ordering.emel`：`minimum_degree`、`first_degrees`、`eliminated`、`sorted_in`
- `sparse/src/structure.emel`：`Front`、`analyze`、`analyze_part`、`forest`、`grouped`、`absorbed`、`started`、`MOST_MISSING`、`MOST_PIVOTS`
- `sparse/src/elimination.emel`：`Outcome`、`fill`、`sum_of_vectors`、`solve`
- `sparse/src/element.emel`：`Element`
- `sparse/src/growing.emel`：`Loose`、`empty`、`with_unknowns`、`with_elements`、`solve`、`lifted`、`substituted`、`carried`、`stepped`、`are_within`、`size`、`value`、`moved_over`
- `sparse/Pome.toml`
- `linalg/Pome.toml`
- `linalg/src/mat3.emel`：`zero`、`identity`、`scale`
- `linalg/src/vec3.emel`：`Vec3`、`zero`

</details>

上の図の鎖を解きます。未知数 0 は壁に、ほかは隣にばねでつながり、端の 11 を力 1 で引きます。答えは 1、2、…、12 です。

まだ版を出していないので、[README の「試す」](../README.md#試す)のとおりに clone し、`emath` と `emela-x` の隣に Pome を作ります。

```toml
# Pome.toml
[pome]
name = "example.com/hello"
version = "0.1.0"
emela = "0.29.2"

[dependencies]
"github.com/Nyanziba/emath/linalg" = "v0.1.0"
"github.com/Nyanziba/emath/sparse" = "v0.1.0"

[replace]
"github.com/Nyanziba/emath/linalg" = { path = "../emath/linalg" }
"github.com/Nyanziba/emath/sparse" = { path = "../emath/sparse" }
"github.com/Nyanziba/x/math" = { path = "../emela-x/math" }
```

```emela
# src/main.emel
import Linalg.Mat3
import Linalg.Vec3
import Linalg.Vec3.{Vec3}
import Sparse.Element.{Element}
import Sparse.Elimination
import Sparse.Elimination.{Solved, Undetermined}
import Sparse.Growing
import Sparse.Growing.{Loose}
import Sparse.Structure
import Std.Console.{Console, SystemConsole}

# 隣どうしをつなぐばね。2 行 2 列のタイルの、下三角だけを渡す。
fn spring() -> Element {
  one = Mat3.identity()
  Element(tiles: [one, one.scale(-1.0), one], vectors: [Vec3.zero(), Vec3.zero()])
}

# 1 つの未知数を引く力 1。H x = -g の g なので、-1 を渡す。
fn pull() -> Element {
  Element(tiles: [Mat3.zero()], vectors: [Vec3(x: -1.0, y: 0.0, z: 0.0)])
}

fn shown(x: List[Vec3[Float]]) -> String {
  "#{x.map(|v| Float.round(v.x))}"
}

fn main() {
  with SystemConsole {
    console <- Console
    wall = Element(tiles: [Mat3.identity()], vectors: [Vec3.zero()])
    springs = List.range(1, 12).map(|i| ([i - 1, i], spring()))
    parts = [([0], wall), ([11], pull()), ..springs]
    sizes = List.range(0, 12).map(|_| 1)

    # 全体を 1 回で解く
    (cliques, elements) = parts.unzip()
    structure = Structure.analyze(sizes, cliques)
    structure.fronts.each(|f| {
      console.print_line("場所 #{f.first} から #{f.pivots} 列を消す。下の行 #{f.below.to_list()}")
    })
    Elimination.solve(Elimination.fill(structure, elements), 0.0) match {
      Solved(x)          -> console.print_line(shown(x))
      Undetermined(tile) -> console.print_line("タイル #{tile} が決まらない")
    }

    # 未知数 12 を足して、変わった所だけを解き直す
    {
      before = Growing.empty().with_unknowns(sizes).with_elements(parts).solve(0.0)
      longer = before.with_unknowns([1]).with_elements([([11, 12], spring()), ([12], pull())])
      near = longer.solve(1000.0)
      # 変わったもののうち、値の大きさが -1 を超えるもの。つまり、変わったもの全部
      console.print_line("値が変わった未知数 #{near.moved_over(-1.0)}")
      [near, near.solve(0.0)].each(|s| {
        console.print_line(shown(List.range(0, s.size()).flat_map(|u| s.value(u))))
      })
    } escape {
      Loose(unknown:) -> console.print_line("未知数 #{unknown} が決まらない")
    }
  }
}
```

`emela pome install` のあとに `emela run` を実行すると、こう表示されます。

```text
場所 0 から 1 列を消す。下の行 [1]
場所 1 から 5 列を消す。下の行 [6]
場所 6 から 6 列を消す。下の行 []
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]
値が変わった未知数 [6, 7, 8, 9, 10, 11, 12]
[1, 2, 3, 4, 5, 6, 14, 16, 18, 20, 22, 24, 25]
[2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24, 25]
```

最初の 3 行が、図の「足す前」の木です。この鎖では、場所が未知数の番号と同じになります。

12 を足したあとは、`limit` を 1000 にして解いています。残したフロントの変化はどれも 1000 以下なので伝わらず、値が変わったのは消し直した 6〜12 だけです。0〜5 は前の答えのままなので、全体としてはまだ正しくありません。`limit` を 0 にして解き直すと、全部がそろいます。

## 間違えやすい所

元のコード：`sparse/src/element.emel` の `Element`、`sparse/src/elimination.emel` の `fill`、`sum_of_tiles`、`sum_of_vectors`、`solve`、`solve_for`、`forward`、`back`、`eliminate_front`、`sparse/src/cholesky.emel` の `solve`、`sparse/src/growing.emel` の `solve`

- **右辺の符号が 2 通りあります。** `Element` の `vectors` は `H x = -g` の `g` で、`Elimination.solve` と `Growing.solve` が使います。`Elimination.solve_for` と `Cholesky.solve` は `H x = b` を解き、`vectors` を使いません。
- **`fill` に渡す要素は、`cliques` と同じ順に並べます。** タイルの枚数が合わなければ panic しますが、枚数が同じ要素を入れ替えても気づかれず、違う答えになります。
