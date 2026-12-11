---
title: "OpenCode開発元Anomalyの新言語Blood（bgrep）の解説と自作言語Kizuとの設計・実測比較"
emoji: "🩸"
type: "tech"
topics: ["blood", "kizu", "自作言語", "ripgrep", "opencode"]
published: true
---

## はじめに

OpenCodeを開発しているAnomalyが新しいシステムプログラミング言語 **Blood** を発表し、コンパイラ本体の公開に先駆けてBlood製のCLIツール5本（`bgrep`・`bfd`・`bdu`・`bjq`・`bawk`）のバイナリを公開しました。

私自身もLLVMやCコンパイラを使わないセルフホスト言語 **Kizu**（現在 `v0.35.0`）を開発しています。どちらも「GCなしのメモリ安全」「自言語だけで書いた実用CLIで実力を実証する」という近い方向を向いており、設計の違いがかなり面白いと感じました。

この記事では次の3点をまとめます。

1. 公開情報と `bgrep 0.1.7` バイナリの観察から見えたBloodの特徴
2. Bloodと自作言語Kizu（`v0.35.0` / `kgrep 0.1.1` / `kcurl 0.1.0` / `kega`）の設計比較
3. Ryzen 7 9700X（WSL2）で測った `kgrep 0.1.1` vs `bgrep 0.1.7` vs `ripgrep 16.0.0` の4軸比較（全18項目・12/12 SHA-256一致）と、計測で見えた壁をKizu側で越えていった経緯

関係する公開ページとリポジトリは以下のとおりです。

- Blood公式: [blood-lang.org](https://blood-lang.org/)（[bgrepページ](https://blood-lang.org/bgrep)）
- Kizu本体（`v0.35.0`）: [kizu-lang/kizu](https://github.com/kizu-lang/kizu)
- kgrep（`v0.1.1`）: [kizu-lang/kgrep](https://github.com/kizu-lang/kgrep)
- kcurl（`v0.1.0`）: [kizu-lang/kcurl](https://github.com/kizu-lang/kcurl)
- kega（Kizu製ゲームエンジン）: [soyukke/kega](https://github.com/soyukke/kega)

---

## Bloodとは何か

[Bloodの公式ページ](https://blood-lang.org/)によると、BloodはAnomalyが開発しているGCなしのメモリ安全なシステムプログラミング言語です。公開されている特徴は大きく4つに整理できます。

1. **`unsafe` ゼロ**: 安全でないエスケープハッチを言語に持たない設計
2. **Refinement types**: 値の範囲や条件を型に載せ、境界チェックなどの実行時チェックをコンパイル時に消す仕組み
3. **Typed effects**: I/Oなどの副作用を型とハンドラで表現・管理する仕組み
4. **ハッシュ単位の型付きストア**: プログラムを1定義ごとのハッシュで保持し、1ファイル編集の再チェックを32 msで終えるとする設計

### コンパイラより先に実用CLI 5本を4 OSで出した戦略

コンパイラ本体と言語ドキュメントは来週公開予定とされていますが、それに先立ってBloodだけで書いた（`0 unsafe`・`0 C`）5本のドロップインCLIを4 OSバイナリ（macOS arm64 / Linux x86_64 v3・baseline / Linux arm64 / Windows x86_64）で公開しました。すべて `--self-update` を備え、HomebrewやSHA-256検証付きインストーラで今すぐ手元で動かせます。

| ツール | 置き換え対象 | 公式ページ記載の主な特徴（公開情報） |
|---|---|---|
| `bgrep` (`v0.1.7`) | `ripgrep` | Unicode 16.0・pure-Blood `.gz`/`.zst`・`-P`サブセット内蔵。リポジトリ検索で `rg` 比 1.15–1.99×・`-z` で 3.26× を謳う |
| `bfd` (`v0.1.1`) | `fd` | 並列ファイル探索。373,809ファイルで 2.40×・`-j 1` で 1.52–2.10×・RAM 1/3未満を謳う |
| `bdu` (`v0.1.0`) | `du` / `dust` | 対話TUIとスクリプト両対応のディスク使用量解析。GNU `du` 比 7.16×・`dust` 比 2.50× を謳う |
| `bjq` (`v0.1.0`) | `jq` | ストリーミングJSONクエリとpure-Blood正規表現。NDJSONで `jq` 比 13–30× を謳う |
| `bawk` (`v0.1.0`) | POSIX `awk` | SIMDフィールド走査と内蔵lazy DFA正規表現。18/18 SHA検証項目で最速を謳う |

言語仕様書より先に「毎日使うUNIXコマンドを置き換えて試せるバイナリ」を出すアプローチはとても上手いと感じました。

### `bgrep 0.1.7` の機能とバイナリ観察

[bgrepの公式ページ](https://blood-lang.org/bgrep)を見ると、`bgrep 0.1.7` は単なるプロトタイプではありません。UTF-8・UTF-16・Latin-1/CP1252・Unicode 16.0に対応し、pure-Bloodで `.gz` と `.zst` のインプロセス展開を実装し、PCRE2を使わずに `-P` の先読み・後読み・バックリファレンスまで動かしています（PCRE2の再帰・条件分岐・verb、レガシーCJKコードページ、`.bz2`/`.xz`/`.lz4`、musl/AlpineおよびIntel macOSは現時点で対象外と明記されています）。

公式のLinux x86_64版 `bgrep 0.1.7` バイナリ（stripped、`3,116,040 B` / `2.97 MiB`）を実際に観察すると、いくつか興味深い事実が見えました。

- **`.blood_blame` セクションが存在する**: 通常のELFバイナリにはないBlood固有のセクションが含まれている
- **ハッシュ付きシンボルが見える**: 公式が説明する「1定義ごとのハッシュ単位ストア」と整合する命名構造がバイナリ側にも現れている
- **`ymm` レジスタを使うAVX2命令が29,827命令含まれる**: 検索ループを中心に256-bit SIMDを広範に使っていることがうかがえる
- **15バイトの `data16 cs nopw` パディングが現れる**: 関数やループ境界のアラインメント調整として長大なNOP命令が挿入されている

コンパイラ本体とソースコードは現時点で未公開のため、どのコード生成バックエンドを採用しているかを断定することはできません。上の4点はあくまで公開バイナリから確認できた観察事実として留めておきます。来週コンパイラが公開された際に、生成パイプラインの中身と照らし合わせるのが楽しみです。

---

## 自作言語Kizuとの設計比較

Bloodと自作言語Kizu（`v0.35.0`）を並べてみると、目指す地点はかなり近い一方で、設計の選び方が対照的です。

### 共通している方向性

- **GCなしでメモリ安全を狙う**: ランタイムGCに頼らず静的検査で安全性を確保する
- **値の制約を型に載せる**: 実行時の不正値や境界チェックを型システム側へ寄せる
- **暗黙のグローバル副作用を避ける**: どこでI/Oや環境依存が起きるかをソース上で追えるようにする
- **自言語だけで書いた実用CLIでドッグフーディングする**: ベンチマーク用の小片ではなく、`ripgrep` や `curl` 相当の実用ツールを書き切って言語と標準ライブラリを鍛える

### 設計アプローチの違い

| 観点 | Blood（公開情報より） | Kizu（`v0.35.0`・OSS公開済み） |
|---|---|---|
| 値制約の表現 | Refinement types | 制約付きカスタム型（`type Port = u16 where 1..=65535;`） |
| 副作用の管理 | Typed effects（型とハンドラ） | 明示的な `Io` 引数（capability渡し） |
| メモリモデル | GCなし（詳細はコンパイラ公開待ち） | MVS（読み取り / `var` / `move`）・レキシカル `region`・第二級参照・OSリソース限定の線形型 |
| 形式検証 | 公開待ち | Lean 4（手続き間Region安全性・健全性証明）＋ TLA+（TLC全状態探索とmutant検査） |
| `unsafe` の扱い | 言語レベルで `0 unsafe` | 危険な境界を `unsafe` で明示語化（ただし `kgrep` / `kcurl` などアプリ側は `0 unsafe` を機械強制） |
| コンパイラ基盤 | 来週公開予定（ハッシュ単位型付きストア） | LLVM・Cコンパイラ不使用の自前ネイティブ（x86-64 / ARM64）・Wasm（・実験的Metal / SPIR-V）セルフホスト実装 |
| いま触れる実用ツール | UNIXコアCLI 5本（`bgrep` / `bfd` / `bdu` / `bjq` / `bawk`） | `kgrep 0.1.1` / `kcurl 0.1.0` / ゲームエンジン `kega` |

Kizu側の具体的な設計を3点ピックアップします。

### 1. 制約付きカスタム型（Refinement typesとの対比）

Kizuでは `where` 節に値域や純粋述語を書いて制約付きカスタム型を定義できます。以下は `kizu v0.35.0` の [examples/tour/constraints.kizu](https://github.com/kizu-lang/kizu/blob/v0.35.0/examples/tour/constraints.kizu) からの抜粋です。

```kizu
type Port = u16 where 1..=65535;

fn is_power_of_two(x: usize) -> bool {
    return x > 0 and (x & (x - 1)) == 0;
}

type Alignment = usize where 1..=4096 and is_power_of_two;

fn port_or_default(raw: u16) -> Port {
    let fallback: Port = 443;
    return Port::try_from(raw) orelse fallback;
}
```

リテラルはコンパイル時に検証され、実行時の入力は `try_from` で `?Port`（optional）として受け取ります。`0` が `Port` の値域外であるため、`?Port` は `0` を不在表現に使って2バイトのまま収まります（`mem::size_of<?Port>() == 2`）。

### 2. 明示 `Io` 引数（Typed effectsとの対比）

BloodがTyped effectsとハンドラで副作用を扱うのに対し、KizuはZigの明示Allocatorに近い感覚で `Io` 値そのものを引数に受け渡します。以下は [examples/net_round_trip.kizu](https://github.com/kizu-lang/kizu/blob/v0.35.0/examples/net_round_trip.kizu) の抜粋です。

```kizu
fn exchange(handle: Io, allocator: Allocator) -> Failure!void {
    var listener = try net::tcp_listen(handle, "127.0.0.1:0");
    defer listener.deinit();
    ...
    try client.write_all(handle, "ping");
    ...
}

fn main() -> Failure!void {
    let handle = io::blocking();
    ...
}
```

Kizuは `async fn` / `await` の関数色付けや暗黙のグローバル確保を持たない方針をとっています。エフェクトハンドラの構文を増やす代わりに、`Io` と `Allocator` を引数リストにそのまま見せることで「どの関数がI/Oとメモリ確保を行うか」をローカルに読めるようにしています。

### 3. レキシカル `region`・形式検証・脱LLVMセルフホストと周辺ツール

KizuのメモリモデルはMutable Value Semantics（読み取り・変更 `var`・所有権移転 `move`）、スコープ単位で一括解放するレキシカル `region`、第二級参照、そして `fs::File` や `net::TcpStream` のようなOSリソース限定の線形型（`defer` / `errdefer` で明示解放）の組み合わせです。

このコアモデルの健全性について、コンパイラの借用競合表・リソース遷移表・Region互換表から生成した仕様に対してLean 4（[spec/CoreSafety.lean](https://github.com/kizu-lang/kizu/blob/v0.35.0/spec/CoreSafety.lean)）で手続き間Region安全性や任意深さのmulti-root region・階層field path MVSの性質を証明し、TLA+（[spec/core/kizu_core_v1.tla](https://github.com/kizu-lang/kizu/blob/v0.35.0/spec/core/kizu_core_v1.tla)）でも全状態探索と6つのmutantによる反例検出を回しています（なお、これらは言語基盤と標準ライブラリ仕様に対する検証であり、`kgrep` や `kcurl` のアプリコード全体を形式証明したものではありません）。

またコンパイラ本体はKizu自身で書いたセルフホスト実装で、LLVMもCコンパイラも経由せずx86-64 / ARM64の機械語とWebAssemblyを直接出力します。この上で現在公開している実用ツール群は次の3つです。

- **[kgrep 0.1.1](https://github.com/kizu-lang/kgrep)**: `0 unsafe`・`0 C`・`0 PCRE2`・`0 LLVM` の `ripgrep` 互換検索CLI。Linux amd64 v3 strippedバイナリで `527 KiB`
- **[kcurl 0.1.0](https://github.com/kizu-lang/kcurl)**: `0 OpenSSL`・`0 libcurl`・`0 nghttp2`・`0 ngtcp2`・`0 zlib` で、HTTP/1.1・HTTP/2・HTTP/3（QUIC v1）と既定耐量子TLS 1.3（`X25519MLKEM768`）を純Kizu実装したHTTPクライアント。macOS arm64 strippedバイナリで `1.21 MiB`（`libSystem.B.dylib` のみ動的リンク）
- **[kega](https://github.com/soyukke/kega)**: Web（Wasm + WebGL/Canvas）・macOS（AppKit / Metal）・Windows（Win32 / D3D11）向けのKizu製ヘッドレス決定論ファーストゲームエンジン。すでにブラウザ向けゲーム（[play.soyukke.com](https://play.soyukke.com/)）やSteam配信タイトルの移植先として動いています

---

## `kgrep 0.1.1` vs `bgrep 0.1.7` vs `ripgrep 16.0.0` の4軸実測比較

Bloodの `bgrep 0.1.7` が公開されたのを機に、自作の `kgrep 0.1.1` および本家 `ripgrep 16.0.0` と同じマシン・同じ条件で4軸（検索速度・Peak RSS・バイナリサイズ・ツール全体ビルド時間）を実測比較しました。

![純 Kizu 製 kgrep 0.1.1 vs bgrep 0.1.7 vs ripgrep 16.0.0 の 4 軸比較](/images/blood-lang-bgrep-vs-kizu-kgrep/kizu-kgrep-v011-ja.png)

### 計測環境と検証条件

| 項目 | 条件 |
|---|---|
| CPU | AMD Ryzen 7 9700X（8コア / 16スレッド） |
| OS | Linux 6.6.87（NixOS WSL2）、ウォームページキャッシュ |
| 計測ツール | `hyperfine -N` 中央値（25〜60回。`> /tmp/out` のみ15回平均） |
| `kgrep 0.1.1` | 公式 `linux-amd64-v3` リリース（Kizu `v0.35.0`、動的リンク glibc、stripped、`527 KiB`） |
| `bgrep 0.1.7` | 公式 `linux-x86_64` 非baselineリリース（動的リンク glibc、stripped、`2.97 MiB`） |
| `ripgrep 16.0.0` | 公式リリース（stripped。サイズ主比較は動的リンク `linux-gnu` `4.43 MiB`、速度計測は `linux-musl` static-pie `4.98 MiB`・実行時AVX2ディスパッチ） |
| 出力正当性 | `python/cpython`（5,740ファイル・140 MB）・`kizu-lang/kizu`（3,773ファイル）・54.0 MiB（56.7 MB）単一ファイルの12ワークロードすべてで `kgrep == bgrep == ripgrep` の出力バイトSHA-256完全一致を確認 |

WSL2環境での計測のため、ベアメタルLinuxでは絶対値が異なります。

### 軸1: 検索速度と Peak RSS（全18項目）

`bgrep` が勝つ4項目も含め、計測した全18項目をそのまま掲載します。単位は `hyperfine -N` 中央値 ± 標準偏差（ms）です。

| ワークロード | `kgrep 0.1.1` | `bgrep 0.1.7` | `ripgrep 16.0.0` | vs `rg` | vs `bgrep` | Peak RSS (`k / b / r`) |
|---|---:|---:|---:|---:|---:|---|
| `startup --version` | `0.45 ± 0.06` | `0.59 ± 0.07` | `0.50 ± 0.06` | `1.10×` | `1.32×` | — |
| `cpython [-j8] --files` (5,740 files) | `3.53 ± 0.36` | `2.47 ± 0.61` | `8.06 ± 0.75` | `2.28×` | `0.70×` | `3.5 / 5.6 / 8.5 MiB` |
| `cpython [-j8] -n 'PyObject'` | `8.17 ± 0.44` | `7.85 ± 0.48` | `12.63 ± 0.60` | `1.55×` | `0.96×` | `5.5 / 9.1 / 12.2 MiB` |
| `cpython [-j8] -l 'PyObject'` | `6.81 ± 0.38` | `5.92 ± 0.57` | `12.45 ± 0.83` | `1.83×` | `0.87×` | `5.0 / 7.4 / 10.9 MiB` |
| `cpython [-j8] -c 'PyObject'` | `7.26 ± 0.41` | `7.38 ± 0.63` | `12.80 ± 0.73` | `1.76×` | `1.02×` | `5.0 / 8.5 / 10.9 MiB` |
| `cpython [-j8] -n 3-way` | `8.65 ± 0.52` | `8.61 ± 0.82` | `13.88 ± 0.68` | `1.60×` | `0.99×` | `5.5 / 9.5 / 12.4 MiB` |
| `cpython [-j8] -n 5-way` | `9.43 ± 0.58` | `8.55 ± 0.56` | `14.11 ± 0.60` | `1.50×` | `0.91×` | `5.4 / 9.5 / 12.6 MiB` |
| `cpython [-j8] -n regex 'Py[A-Z][a-z]+_New\('` | `9.82 ± 0.38` | `9.65 ± 0.66` | `12.16 ± 0.62` | `1.24×` | `0.98×` | `5.8 / 8.9 / 11.1 MiB` |
| `cpython [default] -n 'PyObject'` | `8.22 ± 0.49` | `9.29 ± 0.70` | `12.25 ± 0.59` | `1.49×` | `1.13×` | `5.5 / 10.6 / 14.2 MiB` |
| `cpython [-j8] -n 'PyObject' > /tmp/out` (15回平均) | `13.0 ± 1.7` | `10.9 ± 1.3` | `20.4 ± 0.9` | `1.57×` | `0.84×` | `5.2 / 9.1 / 11.9 MiB` |
| `kizu [-j8] --files` (3,773 files) | `2.42 ± 0.23` | `3.01 ± 0.81` | `6.37 ± 0.67` | `2.64×` | `1.24×` | `3.8 / 5.6 / 7.1 MiB` |
| `kizu [-j8] -n 'fn '` | `4.77 ± 0.34` | `5.32 ± 0.80` | `8.36 ± 0.65` | `1.75×` | `1.12×` | `4.5 / 7.6 / 8.0 MiB` |
| `54.0 MiB [-j1] rare 'X25519MLKEM'` | `3.34 ± 0.16` | `3.38 ± 0.16` | `3.90 ± 0.17` | `1.17×` | `1.01×` | `3.4 / 5.0 / 58.0 MiB†` |
| `54.0 MiB [-j1] -n 'fn '` | `8.22 ± 0.39` | `7.69 ± 0.30` | `14.39 ± 0.47` | `1.75×` | `0.94×` | `3.2 / 5.1 / 58.0 MiB†` |
| `54.0 MiB [-j1] 5-way` | `20.92 ± 0.39` | `20.67 ± 0.42` | `32.79 ± 0.54` | `1.57×` | `0.99×` | `3.2 / 5.5 / 58.2 MiB†` |
| `54.0 MiB [-j8] rare 'X25519MLKEM'`\* | `2.12 ± 0.16` | `3.89 ± 0.21` | `3.89 ± 0.19`\* | `1.84×`\* | `1.84×` | `4.3 / 6.6 / 58.0 MiB†` |
| `54.0 MiB [-j8] -n 'fn '`\* | `4.63 ± 0.30` | `18.09 ± 0.99` | `14.47 ± 0.35`\* | `3.12×`\* | `3.90×` | `10.4 / 7.8 / 58.0 MiB†` |
| `54.0 MiB [default] rare 'X25519MLKEM'`\* | `2.13 ± 0.15` | `3.90 ± 0.21` | `3.90 ± 0.18`\* | `1.83×`\* | `1.84×` | `4.2 / 6.8 / 58.0 MiB†` |

この結果から見えてくる住み分けを正直に整理します。

#### `bgrep 0.1.7` が勝つ4項目と両者の住み分け

18項目を `kgrep` 対 `bgrep` で見ると、`kgrep` 明確勝利が7項目、誤差範囲の互角（`0.94×`〜`1.02×`）が7項目、そして **`bgrep` が明確に勝つ項目が4つ** あります。

- `cpython [-j8] --files`: `bgrep 2.47 ms` vs `kgrep 3.53 ms`（`0.70×`）
- `cpython [-j8] -l 'PyObject'`: `bgrep 5.92 ms` vs `kgrep 6.81 ms`（`0.87×`）
- `cpython [-j8] -n 5-way`: `bgrep 8.55 ms` vs `kgrep 9.43 ms`（`0.91×`）
- `cpython [-j8] -n 'PyObject' > /tmp/out`: `bgrep 10.9 ms` vs `kgrep 13.0 ms`（`0.84×`）

`cpython` のような巨大ディレクトリツリーの列挙（`--files`）や最初の1件で打ち切る `-l`、リダイレクト出力時のスループットで `bgrep` は非常に速く、Unicode 16.0やzstdまで積んでいることを踏まえると作り込みの高さが際立ちます。

一方、`kizu` リポジトリ（`--files` `2.42 ms` vs `3.01 ms`、`-n 'fn '` `4.77 ms` vs `5.32 ms`）やデフォルトスレッド数の `cpython`（`8.22 ms` vs `9.29 ms`）、さらに54 MiB単一ファイルの `-j 8` 並列スキャン（`4.63 ms` vs `18.09 ms`）では `kgrep` が上回りました。`bgrep` の54 MiB `-j 8` は `-j 1`（`7.69 ms`）から2.35倍遅くなっており、`rare` でも `3.38 ms` → `3.89 ms` と低下しているため、10万行超（5.41 MiB）の行番号付き出力に伴うスレッド間同期や出力バッファ競合が起きているとみられます。

#### `ripgrep 16.0.0` との比較における設計差（`*` 注記）

`kgrep` は18/18で `ripgrep 16.0.0` を上回りましたが、54 MiB `-j 8` の `3.12×`（`4.63 ms` vs `14.47 ms`）を単純なエンジン速度差と読んでしまうと誤解を招きます。**`ripgrep` は設計上「複数ファイル間」のみを並列化し、単一ファイル内は `-j 8` を指定しても常に1スレッドで走査します。** 純粋な1コア同士の比較は `-j 1` の行（`8.22 ms` vs `14.39 ms` = `1.75×`、`rare` は `3.34 ms` vs `3.90 ms` = `1.17×`）を見るのが正確です。

### 軸2: Peak RSS（`†` 注記）

リポジトリ横断検索（`cpython [-j8] -n 'PyObject'`）のPeak RSSは **`kgrep 5.5 MiB` vs `bgrep 9.1 MiB`（1.7×） vs `ripgrep 12.2 MiB`（2.2×）** でした。

単一54 MiBファイル（`-j 1`）では `kgrep 3.2 MiB`・`bgrep 5.1 MiB` に対して `ripgrep` が `58.0 MiB` になりますが、**`ripgrep` の `58.0 MiB` はヒープ肥大ではありません。** 単一ファイルに対して `mmap` を使うため、Linuxがクリーンなページキャッシュ常駐（`RssFile`）をPeak RSSへ計上する仕組みによる差です。`kgrep` は `260 KiB` の固定バッファで `read` / `pread` ストリーミングを行うためファイル全体をアドレス空間にマップしません（`-j 8` 時に `10.4 MiB` へ増える理由は5.41 MiB分の出力文字列と行オフセット配列をウィンドウ単位で保持するためです）。

なお、`startup --version` のような0.5 ms未満のプロセスでは親プロセスの `ru_maxrss` 継承アーティファクトが混入するため、表では Peak RSS を `—` としています。

### 軸3・軸4: バイナリサイズ・syscall数・ツール全体ビルド時間

| 指標 | `kgrep 0.1.1` | `bgrep 0.1.7` | `ripgrep 16.0.0` |
|---|---:|---:|---:|
| Strippedバイナリサイズ（`linux-x86_64` 動的リンク glibc） | **`527 KiB`** (`539,728 B`) | `2.97 MiB` (`3,116,040 B`, `5.8×`) | `4.43 MiB` (`4,646,440 B`, `8.6×`) / `4.98 MiB` musl static-pie (`9.7×`) |
| `cpython` `-j 1 --files` 総syscall数（`strace -fc`） | **`2,704`** | `3,059` | `6,181` |
| `kizu` `-j 1 --files` 総syscall数（`strace -fc`） | **`1,977`** | `2,318` | `4,466` |
| ツール全体 初回リリースビルド（`hyperfine`） | **`0.54 秒`** (`kizu v0.35.0`, `--opt --cpu x86-64-v3`, 脱LLVM) | コンパイラ未公開 | `11.64 秒` (`rustc 1.99.1`, `--release`, 既定features) |
| ツール全体 1ファイル編集の再ビルド | **`0.31 秒`**（デバッグ `0.16 秒`） | コンパイラ未公開 | `3.65 秒` |
| ツール全体 型・所有権検査（`kizu check` / `cargo check`） | **`88 ms`**（no-op再ビルド `1.7 ms`） | コンパイラ未公開 | `158 ms` |

ここでも2つの前提を明確にしておきます。

#### 仕様スコープの差（バイナリサイズと速度への影響）

`kgrep 0.1.1` は意図的に機能を絞っています。

- **ASCII/byte指向の正規表現エンジン**: Unicodeプロパティテーブル、PCRE2（`-P`）、複数行モード（`-U`）、UTF-16やレガシー文字コード変換を持たない（圧縮展開も純Kizuのgzipのみ）
- **先頭8 KiB NUL判定**: バイナリファイル判定はGitと同じ先頭 `8,192 B` のNULバイト検査であり、`ripgrep` のファイル全量NUL走査と比べてテキスト専用コーパス上の仕事量が少ない

公式 `ripgrep` リリースバイナリには完全なUnicode正規表現・大文字小文字変換テーブル、静的リンクされたPCRE2、`encoding_rs` の文字コード変換テーブルが同梱されています（なお `ripgrep` は `-z` でzstdを扱う際に外部コマンドを呼ぶ方式です）。`bgrep 0.1.7` もUnicode 16.0とpure-Blood zstd・`-P` サブセットを内蔵しています。`527 KiB` というサイズや速度の差を読む際にこの機能スコープの違いを差し引いて見る必要があります。

#### ツール全体ビルド時間の規模差

ビルド時間の行は「1行あたりのコンパイラ処理速度」ではなく、**それぞれのツールリポジトリを丸ごとビルドした待ち時間**です。`kgrep` が `6,619` LOC（うちテスト `493` LOC）・外部依存 0 であるのに対し、`ripgrep 16.0.0` のワークスペースは `regex-automata`・`regex-syntax`・`aho-corasick`・`encoding_rs`・`serde`・`ignore` など約50個の依存クレート（合計25万LOC超）をLLVM `-O3` でコンパイルしています。またBloodはコンパイラ未公開のため、公式ページにある「1ファイル再チェック32 ms」との直接比較は行っていません。

---

## 計測で見えた壁と `kgrep 0.1.1` が追いつくまでの経緯

`bgrep 0.1.7` と並べて測った一番の収穫として、`kgrep` とKizuコンパイラ自身のボトルネックがくっきり露出しました。最初の `kgrep 0.1.0`（Kizu `v0.34.0` ビルド）から `v0.1.1`（Kizu `v0.35.0` ビルド）へ至るまでに越えた壁は3つあります。

### 壁1: `python/cpython` の225ルール `.gitignore` 線形走査とロック競合

`kgrep 0.1.0` は3,773ファイルの `kizu` リポジトリではすでに軽快でしたが、225ルールの `.gitignore` を持つ `python/cpython` に当てると、ルール走査とスレッド間の `RwLock` 取得が一気に重くなりました。

ここで実施したのが次の改修です（[kgrep PR #2](https://github.com/kizu-lang/kgrep/pull/2) / [PR #3](https://github.com/kizu-lang/kgrep/pull/3)）。

- **8バケットの $O(1)$ `.gitignore` インデックス**: 各ignore層を1回だけコンパイルし、完全一致ファイル名（`exact_name`）、単一ドット拡張子（`ext_map`）、アンカー付きパス（`anchored`）、5種類の文字クラスbitset付きフォールバックglobバケットへ振り分けました。すべてのバケット横断でルール定義順 `seq` の最大値を比較することで、同一 `.gitignore` 内の後勝ち優先順位と隠しディレクトリ否定（`.idea` 等）のセマンティクスを100%保ったまま高速化しています（5,000ファイル・225ルールの合成リポジトリでignoreオーバーヘッドが `+4.54 ms` → `+1.00 ms` へ短縮）
- **ロックフリー `root_ig`**: 親祖先・グローバル・ルート直下のignore層をスレッド起動前に不変の `root_ig` へ事前ロードし、サブディレクトリ側に追加の `.gitignore` / `.ignore` / `.rgignore` / `.git` がない限り `RwLock` を一度も取らない構成にしました
- **大ディレクトリの動的ファイルバッチ stealing と DFA キャッシュフラッシュ**: `Lib/test/` のような巨大ディレクトリ内で空きワーカーへファイルバッチを動的に逃がし、Lazy DFAの256状態キャッシュ飽和時も永久フォールバックせずフラッシュ再利用（スラッシング検知付き）へ改めました

### 壁2: 128-bit `u8x16` の天井を256-bit `u8x32`＋ハードウェア `vpshufb` Teddyで突破

`kgrep 0.1.0` 時点のKizu（`v0.34.0`）は128-bit `std::simd::u8x16` までしか持っていなかったため、単一巨大ファイルの生スキャンでは `bgrep` のAVX2実装に明確に負けていました（56.6 MiB `-j 1` の `rare` で `kgrep 0.1.0` `4.52 ms` vs `bgrep 0.1.6` `3.37 ms`、3-way で `14.39 ms` vs `9.94 ms`）。

そこでKizuコンパイラ側（[v0.35.0 PR #2373](https://github.com/kizu-lang/kizu/pull/2373)）に次の4機能を実装しました。

1. 256-bit `std::simd::u8x32` のネイティブコード生成
2. `lookup_nibble_u8x32`（AVX2 `vpshufb` / NEON `tbl`）と `shr4_u8x32`
3. SIMDスライス読み込みに対する境界チェック除去（BCE）
4. スレッド安全な不変 `std::fs::File.read_at`（`pread`）

これを受けて `kgrep 0.1.1` のホットループを128バイト・アンロール（4×32 B、内側ループの境界チェック・スタック退避ゼロ）の `u8x32` スキャンと、2〜64リテラル対応のハードウェア256-bit Teddy（共有プレフィックス向けの `eq1+vpshufb` 等、`verify_teddy_at` でleftmost-first優先順位を厳密保持）へ刷新しました。その結果、54 MiB `-j 1` の `rare` は `3.34 ms`（約 `17.0 GB/s`、vs `bgrep 3.38 ms`）、5-way も `20.92 ms`（vs `bgrep 20.67 ms`）まで並びました。

### 壁3: 単一巨大ファイルの並列スキャン（ロックフリー行番号合成）

もう1つ、`File.read_at` を活かして2 MiB以上の単一通常ファイル（`jobs > 1` 時）を並列走査するパス（`src/parallel_file.kizu`）を追加しました。

- `workers * 8 MiB` のスライディングウィンドウを前方 `'\n'` 探索で行境界に揃えて分割するため、超長大行があっても重複・欠落が起きない
- ワーカー0は行番号をそのまま書き出し、ワーカー1..7はスキャン中にロックを取らず `u8x32` POPCNT でローカル行オフセットと本文だけをスレッドローカルに蓄積する
- ウィンドウ完了後にメインスレッドが先頭からの累積行番号を単一パスで合成して64 KiBチャンクで出力する

この仕組みにより、54 MiB `-j 8` の `-n 'fn '` は `-j 1` の `8.22 ms` から `4.63 ms` まで短縮し、12/12のSHA-256バイト完全一致を維持したまま全16ファイル `0 unsafe`・`0 C`・`0 LLVM`（`scripts/source-policy.py` で機械検査）に収めています。

---

## まとめ

OpenCode開発元Anomalyの新言語Bloodについて、コンパイラ公開前に5本の実用CLIバイナリを4 OSで出してくる展開と、`bgrep 0.1.7` のUnicode 16.0・pure-Blood zstd内蔵かつ高速な作り込みが非常に印象的でした。

同じ土俵で並べて測ったことで、自作言語Kizu側も256-bit SIMD・ハードウェア `vpshufb` Teddy・`File.read_at` 並列スキャン・ロックフリーignoreまで一気に鍛えられ、仕様スコープの違いや `bgrep` が勝つ領域を含めてトレードオフがはっきり見えました。

来週Bloodのコンパイラ本体と言語ドキュメントが公開されたら、メモリ管理モデルの仕組みや、同じコード・同じ環境でのコンパイル速度・生成コードも改めて比較してみたいと思います。どちらもHomebrewからすぐ試せるので、手元のリポジトリで動かして比べてみてください。

```sh
# Kizu製CLI（kgrep / kcurl）
brew install kizu-lang/tap/kgrep kizu-lang/tap/kcurl

# Blood製CLI（bgrep）
brew install anomalyco/tap/bgrep
```
