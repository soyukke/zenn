---
title: "合計は合っているのに二重送金 ── 自作の形式検証ツール koto で Python コードのバグを見つける"
emoji: "🧾"
type: "tech"
topics: ["形式手法", "形式検証", "モデル検査", "テスト", "python"]
published: true
---

## はじめに

1 円送金したあとでタイムアウトしたので、同じリクエストをもう一度送ってみます。

| 操作 | 期待する残高 | Python の実装 | 実装の合計 |
| --- | --- | --- | ---: |
| 最初 | 2 円と 0 円 | 2 円と 0 円 | 2 円 |
| 1 円送金 | 1 円と 1 円 | 1 円と 1 円 | 2 円 |
| 同じリクエストを再送 | 1 円と 1 円 | 0 円と 2 円 | 2 円 |

見事に二重送金しています。ところが「送金の前後で合計が変わらない」というテストは全部通るんですよね。

以前、実装から TLA+ の状態機械を生成して不変条件を検査する話を書きました。

https://zenn.dev/soyukke/articles/generate-tla-from-code-spec-driven-dev

今回は逆に、表の「期待する残高」を仕様から生成して Python の実装と突き合わせます。そもそも書いた不変条件で二重送金を検出できるのかも試します。

使うのは自作言語 Kizu で作った形式検証ツール **koto** です。定理証明、モデル検査、区間演算を 1 つのネイティブバイナリにまとめました。

:::message
手元で使った macOS arm64 版は 2,683,112 バイト（約 2.68 MB）です。実行時に追加の依存はなく、Kizu のコンパイラやランタイム、JVM、Node.js、Lean、Z3 は不要です。

2026 年 12 月 28 日時点で GitHub Releases に配布バイナリはなく、ソースからのビルドに Kizu コンパイラと標準ライブラリが必要です。
:::

https://github.com/kizu-lang/kizu

以下の koto リポジトリのルートでビルドします。

https://github.com/kizu-lang/koto

```sh
kizu build --target native --opt -o ./koto .
```

`lib`、`examples`、`tools` を残し、以下のファイルもルートに置きます。検算と送金テストには Python 3.12 を使いました。

## 1 円を移しても合計が変わらないことを証明する

送り手に最低 1 円あるので、残高を `a + 1` 円とします。受け手が `b` 円なら送金前後の合計はこうなります。

- 送金前　`(a + 1) + b`
- 送金後　`a + (b + 1)`

どんな自然数 `a`、`b` でも両者が等しいことを証明します。

```koto:move.koto
module Move
import std.nat

theorem move_one (a b : Nat)
    : Eq (add (Nat.succ a) b) (add a (Nat.succ b))
{
    rw [add_succ_right a b]; rfl
}
```

`Nat` は 0 から始まる自然数、`Nat.succ a` は `a` の次の数です。`Eq` のあとに先ほどの式が並んでいます。

`rw` で標準ライブラリの定理 `add_succ_right` を使って右辺を `(a + b) + 1` に書き換えます。左辺も足し算の定義を展開すると同じ式になるので `rfl` で証明が終わります。

```sh
./koto check move.koto --cert move.json
python3 tools/verify_cic.py move.json
```

出力から該当箇所を抜粋します。

```text
  cic       move_one  PASS (kernel ok, 246 terms)
OK: verified 149 declarations (12 inductives, 0 axioms, 42 defs, 95 theorems) in module Move
```

1 つしか書いていないのに 95 定理。`std.nat` の分も含んでいます。

面白いのは 2 本目のコマンドです。自作ツールが `PASS` と言っても、私がツールの実装を間違えているかもしれません。そこで `--cert` で証明を JSON に残し、独立に実装した Python の検証器でも検算しています。

## 証明が通ったのに 1 円増える例

わざとバグを入れた同梱の送金モデルを検査してみます。

```sh
./koto check examples/ledger_buggy.koto --no-cache
```

```text
  explore   non_negative  PASS
  explore   conservation  FAIL
    [0] init -> { a: 1, b: 5, tx1_done: false }
    [1] apply_tx1(amt=1) -> { a: 0, b: 7, tx1_done: true }
```

1 円と 5 円が 0 円と 7 円に。合計が 6 円から 7 円に増えました。`non_negative` は通りますが、合計を保存する `conservation` が落ちて終了コードは 1 です。

該当箇所を抜き出します。

```koto
action apply_tx1(amt: int) {
    require amt > 0 and a >= amt
    if !tx1_done {
        a' = a - amt
        b' = b + amt + 1
        tx1_done' = true
    }
}
```

`a'` と `b'` は送金後の残高です。受け手に `amt` を足したあと、さらに 1 円足しています。先ほど証明した式と違いますね。

指定したのは合計 6 円、送金額 1〜6 円。最初の残高と送金額の組み合わせは koto が探しました。

初期状態と操作を定義したものが状態機械です。koto は初期状態から幅優先で探索し、どの状態でも守ってほしい条件（不変条件）が破れたら、そこまでの手順（反例）を返します。これがモデル検査です。

同梱の `examples/ledger.koto` では 4 口座に 1 円ずつ、送金 ID は 2 種類、金額は 0〜2 円。161 状態、15,456 本の遷移を調べ、重複扱いになるところまで 2 手で到達しました。

一方、`examples/ledger_theorems.koto` は残高のリストについて帰納法などを使い、送金元と送金先が範囲内なら口座数を固定せずに合計の保存を証明しています。

## 不変条件で二重送金を検出できるか

冒頭の例に戻ります。1 円減らして 1 円足す操作を間違えて 2 回実行しても、先ほど証明した通り合計は変わりません。

そこで処理済みかどうかを `done` に記録します。依頼は 1 件に絞ります。

```koto:pay.koto
spec Pay
var a: int
var b: int
var done: bool

init {
    a == 2
    b == 0
    done == false
}

fair action post {
    require a > 0
    if !done {
        a' = a - 1
        b' = b + 1
        done' = true
    }
}

action wait {}

invariant total { a + b == 2 }
invariant once { done => b == 1 }
liveness paid { !done ~> done }

mutant twice {
    override fair action post {
        require a > 0
        a' = a - 1
        b' = b + 1
        done' = true
    }
    expect_fail once
}
```

`init` が初期状態、`post` が送金依頼、`wait` は何もしない操作です。処理済みなら `post` を呼んでも残高は変わりません。

```sh
./koto check pay.koto --no-cache
```

```text
spec Pay (2 states, 4 edges, explore 0ms, prove 0ms, theorems 0ms)
  explore   total  PASS
  explore   once  PASS
  liveness  paid  PASS
  mutant    twice  PASS (killed by once at depth 2)
```

### わざと処理済みチェックを外す

`mutant twice` で `post` を差し替えて `if !done` を消しました。`invariant` で指定した次の不変条件のうち、どちらが破れるでしょうか。

- `total` は 2 口座の合計が 2 円
- `once` は処理済みなら受け手の残高が 1 円

`expect_fail once` は「この変更で `once` が破れるはず」というテストです。2 手目で受け手の残高が 2 円になり、狙い通り `once` が落ちたので `mutant` の行は `PASS` です。

`expect_fail total` に変えて再実行します。

```text
  mutant    twice  FAIL (survived; expected total to fail)
```

二重送金しても 0 + 2 = 2。合計の検査をすり抜けました。

### ずっと待っていても不変条件は通る

`wait` しか実行されなくても合計は 2 円です。`done` が一度も真にならないので「処理済みなら受け手の残高は 1 円」も通ります。

そこで `liveness` で「未処理ならいずれ処理済みになる」ことも調べています。

`expect_fail once` に戻し、2 か所の `fair action` を `action` に変えると反例が出ます。

```text
  liveness  paid  FAIL (lasso loop at step 0)
   *[0] init -> { a: 2, b: 0, done: false }
    [1] wait -> { a: 2, b: 0, done: false }
```

`wait` で初期状態に戻るので、何度でも待てます。`fair action` は「ずっと実行可能な操作にはいつか順番が回ってくる」という弱公平性を仮定しています。実際のサービスで誰も再試行を担当していなければ、ここに `fair` を付ける根拠がありません。

## koto trace で Python の送金処理をテストする

`pay.koto` を掲載した形に戻し、`post` を 2 回呼んだ記録を作ります。

```sh
./koto trace pay.koto --step post --count 1 --steps 2 --itf -o pay.json
```

出力は Quint でも使う ITF 形式の JSON です。`states` に初期状態と各操作の直後の状態が入っています。

1 回目と 2 回目のあとの状態はまったく同じです。再送を無視したのか `wait` したのか区別できないので、今回は `--step post` で操作を固定しました。操作を混ぜるときは直前の操作名や金額も変数に残すと再生できます。

先頭の `post` がテスト対象です。先ほどの `mutant` と同じバグを入れました。

```python:replay.py
import json
from pathlib import Path

def post(a, b, done):
    if a > 0:
        return a - 1, b + 1, True
    return a, b, done

def read(s):
    return int(s["a"]["#bigint"]), int(s["b"]["#bigint"]), s["done"]

states = json.loads(Path("pay.json").read_text())["states"]
if len(states) != 3:
    raise SystemExit("expected two posts")
actual = read(states[0])
for i, state in enumerate(states[1:], 1):
    actual = post(*actual)
    expected = read(state)
    print(f"{i}: expected={expected} actual={actual}")
    if actual != expected:
        raise SystemExit("mismatch")
print("OK")
```

`read` で ITF の整数 `{"#bigint":"2"}` を Python の `int` に戻しています。

```sh
python3 -u replay.py
```

```text
1: expected=(1, 1, True) actual=(1, 1, True)
2: expected=(1, 1, True) actual=(0, 2, True)
mismatch
```

2 手目で両方の残高が食い違いました。終了コードは 1 です。

`post` の条件を直します。

```diff
-    if a > 0:
+    if a > 0 and not done:
```

`pay.json` はそのままでもう一度実行します。

```text
1: expected=(1, 1, True) actual=(1, 1, True)
2: expected=(1, 1, True) actual=(1, 1, True)
OK
```

ポイントは `actual = post(*actual)` です。初期状態以外は前回 Python が返した値を渡します。毎回モデルの値をコピーすると、実装が壊した状態までテスト側で直してしまいます。

このようにモデルからテストケースを作る方法をモデルベーステスト（MBT）と呼びます。今回一致したのは同じ依頼を 2 回送るケースです。同時実行や処理中の再起動は範囲外です。

TypeScript、Rust、Go でも JSON を読んで実装を呼ぶ部分を書けば同じ期待値を使えます。

## 実装の状態遷移表を koto に取り込む

実装側に状態遷移表がある場合は `import-machine` で逆方向にも取り込めます。言語を問わず、状態とイベントの全組み合わせについて結果と次の状態を JSON に出します。

```json:table.json
{
  "states": ["New", "Paid"],
  "events": ["Post"],
  "outcomes": ["Applied", "Duplicate"],
  "start": "New",
  "ends": ["Paid"],
  "moves": [
    {"from":"New", "event":"Post", "outcome":"Applied", "to":"Paid"},
    {"from":"Paid", "event":"Post", "outcome":"Duplicate", "to":"Paid"}
  ]
}
```

```sh
./koto import-machine table.json order.koto
./koto check order.koto --no-cache
./koto import-machine --check table.json order.koto
```

```text
  explore   end_absorbing_Paid  PASS
  reach     end_Paid  PASS (depth 1)
  prove     end_absorbing_Paid  PASS (inductive, 2 certs verified)
```

1 手で `Paid` に到達し、その後も `Paid` にとどまることを確認できました。

最後の `--check` は JSON から生成される内容と `order.koto` を比較します。CI で実装から毎回 JSON を出せば仕様の更新忘れを検出できます。

ただし `Paid` → `Paid` の裏で二重に引き落としてもこの表では分かりません。そこで先ほどは残高まで比較しました。

## 近似式の誤差はどこまで大きくなるか

数学ライブラリでも似たことが起きます。「近似値が本来の値を超えない」と「誤差が小さい」は別の条件です。

`exp(x)` を `1 + x` で近似します。まず −2 ≦ x ≦ 2 で前者を証明します。x = 0 で両方 1 になるので等号が要ります。

```koto:exp.koto
numeric Exp
theorem tangent(x in [-2, 2])
    ensures exp(x) >= 1 + x
{
    interval(max_boxes = 64, max_depth = 6)
}
```

```sh
./koto check exp.koto --cert exp.json
python3 tools/verify_num.py exp.json
```

```text
  interval  tangent  PASS (kernel ok, 1 boxes)
summary: ALL CERTIFICATES VERIFIED (nodes=1, leaves=1)
```

`1 boxes` は分割せずに済んだという意味です。区間演算で関数の値や近似の余りが入る範囲を求めるので、サンプル点の間も含めて検査できます。

試しに `exp.json` の右辺の 1 を 2 に書き換えて再検算しました。

```text
summary: CERTIFICATE VERIFICATION FAILED (nodes=1, leaves=1)
```

検証器の判定は「この区間で真と確認できない」です。x = 0 で 1 ≧ 2 になることは私が代入して確かめました。

手元の Apple Silicon 搭載 Mac での実行時間です。起動から終了まで各 5 回の中央値で、koto はキャッシュを使わず毎回証明書を出力しています。

| 証明したこと | koto で証明書を作る | Python 3.12 で検算する |
| --- | ---: | ---: |
| 1 円を移しても合計が同じ | 94.5 ms | 74.4 ms |
| −2 ≦ x ≦ 2 で exp(x) ≧ 1 + x | 80.4 ms | 34.9 ms |

### koto discover で誤差の上限を探す

誤差を 0.01 以内に収められるでしょうか。−1 ≦ x ≦ 1 に絞って差の最小値と最大値を探します。

```koto:gap.koto
discover Gap
bounds error(x in [-1, 1])
    objective exp(x) - (1 + x)
    tol 1 / 100000
    max_boxes 256
```

```sh
./koto discover gap.koto --cert gap.json
python3 tools/verify_num.py gap.json
```

```text
  bounds  error  PASS [0, 71829/100000] at min: { x = 0 }, max: { x = 1 } (explored=2, cert_boxes=1)
summary: ALL CERTIFICATES VERIFIED (nodes=1, leaves=1)
```

差は 0 以上 **0.71829 以下** です。上限が大きくても、単に見積もりが緩い可能性があります。

そこで `max: { x = 1 }` の点で計算すると `exp(1) - 2` は約 0.71828。この 1 点で 0.01 を超えます。`tol` の 0.00001 は探索の精度です。

同梱の `examples/num_discovery.koto` では `sin(x)` を `x - x³/6` で近似し、入力も演算も単精度に丸めています。0 ≦ x ≦ 1 での最大絶対誤差は 0.008137〜0.008143。こちらは 0.01 以内です。

## Lean 4・Quint・TLA+ との使い分け

| ツール | 今回の例で調べたいこと | koto と共通するところ・違うところ |
| --- | --- | --- |
| Lean 4 | 任意の自然数について合計が変わらないか | `rw` や `rfl` で証明を組み立て、カーネルが検査する。既存の定理を使うなら Mathlib が豊富 |
| Quint | 同じ依頼を再送したときにどんな状態になるか | 状態と操作を書き、ITF で実装のテストにも渡せる。Apalache で手数を区切った記号的なモデル検査もできる |
| TLA+ | 再送や待機をどんな順に実行すると壊れるか | TLC で到達可能な状態を列挙する方法が今回の `koto check` の探索に近い |
| koto | 式の証明から実装のテストまで進めたい | 定理証明、モデル検査、区間演算を同じ CLI から使え、証明書も独立に検算できる |

koto の定理証明は CIC という依存型の理論に基づいています。エディタで証明途中のゴールを見ながら進めるなら Lean 4 が便利です。

状態の列挙は口座や送金 ID を増やすと組み合わせが急増します。手数を決めて違反の有無を論理式に変換して調べたいときは Apalache も選択肢です。

## Kizu の標準ライブラリで見つけた 8 件のバグ

koto で検証していて送金にいちばん似ていたのが HTTP/2 です。

### HTTP/2 の受信枠が戻らなくなる

HTTP/2 は複数のストリームで 1 つの接続を共有します。接続全体で相手があと何バイト送れるかを管理し、読んだ分だけ空きが戻ります。

では読む前にストリームをキャンセルして、受信済みのデータを捨てたらどうなるか。

以前の実装でも捨てたバイト数はちゃんと覚えていました。ところが、空きが戻ったと相手に知らせる処理がデータを読む関数の中にありました。

1. 読まずに捨てた分で接続全体の 65,535 バイトの枠を使い切る
2. 相手は空きが戻ったと知らされていないので次のデータを送れない
3. データが来ないので読む機会もなく、空きが戻ったと知らせられない

これで同じ接続を使う別のストリームまで止まります。キャンセルした時点などでも空きを返すように修正しました。

### QUIC の再送が詰まる

一度送れたデータでも再送時にパケット番号が 1 バイトから 2 バイトに増えると、ぎりぎりまで詰めたデータが 1 バイトはみ出します。毎回キューの先頭で同じデータを選んで送れず、後ろの制御用データまで待たせていました。入る分を先に送り、残りを次に回すように直しました。

### std::math の精度とオーバーフロー

残りの 6 件は IEEE 754 の浮動小数点数を扱う `std::math` です。

| 関数 | 修正した問題 |
| --- | --- |
| `log2` | 1 のすぐ上で桁が落ちる |
| `log10` | 10 の累乗で誤差が出る |
| `acos`、`asin` | 端点付近で精度を失う |
| `ldexp` | 極端な指数で計算があふれる |
| `expm1` | まだ有限の値を無限大にしてしまう |

8 件の修正と再発防止テストがこちらです。

https://github.com/kizu-lang/kizu/pull/2521

修正後、Kizu の形式仕様 24 件（TLA+ が 14 件、Quint が 6 件、Lean 4 が 4 件）を koto に移しました。

https://github.com/kizu-lang/kizu/pull/2523

同梱の `examples/h2_connection.koto` は 398 状態で「受信枠が負にならない」などを確認しています。ただ、0 のまま止まっても負にはなりません。「捨てた分の空きがいつか相手に伝わるか」も別に調べる必要があります。

## おわりに

最後に、冒頭の例で初期残高を 1 円ではなく 2 円にした理由を補足しておきます。

もし `pay.koto` の `init` で `a == 2` を `a == 1` に、`total` で `a + b == 2` を `a + b == 1` に変えて検査すると、koto は次の警告を出します。

```text
  mutant    twice  FAIL (survived; expected once to fail)
```

これは koto の不具合ではなく、「初期残高 1 円のモデルでは二重送金バグを検証できていない」と koto の `mutant` 機能が教えてくれている結果です。

残高が 1 円しかないと、1 回送った時点で残高が 0 円になります。すると、わざと処理済みチェックを消したバグ版（`twice`）を動かしても、2 回目の送金は `require a > 0` の残高不足で勝手に止まってしまいます。これでは、二重送金を防いだのが処理済みフラグのおかげなのか、単なる残高不足のせいなのか区別できません。

同じ依頼を 2 回送る検証には、「間違えて 2 回目が通ってしまうだけの残高」を初期条件に置く必要があります。仕様の正しさだけでなく、その仕様や初期条件に抜けがないかまで `mutant` で機械的に点検できるのが、koto を使っていて一番助かっている点です。
