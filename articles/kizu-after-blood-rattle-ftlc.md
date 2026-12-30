---
title: "Blood・Rattle・FTLC 登場後の 20 日間で自作言語 Kizu はどう変わったか ── 性能・検証・開発体験の日次実測ログ"
emoji: "📈"
type: "tech"
topics: ["kizu", "自作言語", "コンパイラ", "形式検証", "最適化"]
published: true
---

## はじめに

2026 年 12 月中旬から月末にかけて、システムプログラミング言語とコンパイラの界隈で興味深いプロジェクトが立て続けに現れました。

- **Blood**（Anomaly）：`0 unsafe`・Refinement types・Typed effects・ハッシュ単位ストアを掲げ、実用 CLI 5 本（`bgrep` 等）を先行公開
- **Rattle**（Anthropic）：AI エージェント時代のソフトウェア信頼性を見据え、依存型証明（AnTT）と機械語レベルまでの形式検証を組み合わせた研究プレビュー言語
- **FTLC**（rysana-os）：25.8 万行のフルスクラッチ脱 LLVM C23/C++23 自己ホスティング・コンパイラ。埋込標準ライブラリイメージ・ランタイム機械語メモ・Pre-Opt ICF・SLP ベクトル化などで高速ビルドと高速実行を実演

私自身も、LLVM や C コンパイラに依存しないセルフホスト言語 **[Kizu](https://github.com/kizu-lang/kizu)** を開発しています。12 月 10 日（`v0.31`〜`v0.32`）から 12 月 29 日（`v0.48.0` 以降の `origin/main`、`8cbb23a95`）までの **20 日間・計 164 本のマージ PR**（UTC マージ日基準）で、これら 3 つの刺激から何を学び、何を取り込み、逆に Kizu の設計原則を守るために何を**取り込まなかったか**を、実測値と PR の記録に沿ってまとめます。

まずは、Blood 登場前（12 月 10 日頃・および Direct 最適化基準の `v0.46.0`）と現在（12 月 29 日時点）で Kizu がどう変わったかを 4 つの軸（実行性能・ビルド速度とメモリ・検証網羅・機能と開発体験）に分けて一覧します。条件の異なるベンチマークを同じ軸に混ぜないよう、パネルごとに測定環境と比較基準を分離しています。

![自作言語 Kizu の 20 日間（2026/12/10 → 12/29）：Blood・Rattle・FTLC 登場前後の実測比較](/images/kizu-after-blood-rattle-ftlc/before-after-overview.png)

前回の Blood（`bgrep`）との実測比較記事、および純 Kizu 製の形式検証ツール `koto` の紹介記事はこちらです。

https://zenn.dev/soyukke/articles/blood-lang-bgrep-vs-kizu-kgrep

https://zenn.dev/soyukke/articles/koto-formal-verification

---

## 3 つの刺激から「取り込んだこと」と「取り込まなかったこと」

新しい言語やコンパイラを見たとき、そのまま真似をすると言語の軸がぶれます。Kizu には以前から以下の 4 つの設計原則があります。

1. **LLVM・Clang に依存しないセルフホスト実装**（外部 C 前処理は明示オプション時のみ）
2. **新構文や関数色付けを増やさない**（既存の型・ライブラリ表現で解決できるなら構文を足さない）
3. **副作用は明示的な `Io`・`Allocator` 渡しで表現する**
4. **コンパイラ最適化もキャッシュも `stage2 == stage3` と `warm == cold` のバイト一致・静的検証で担保する**

この原則に照らし、Blood・Rattle・FTLC からそれぞれ何を取り込み、何を見送ったかを整理すると次のようになります。

| 対象 | 取り込んだこと（Kizu での着地） | 取り込まなかったこと（設計原則上の理由） |
|---|---|---|
| **Blood**（Anomaly） | ・256/512-bit SIMD・`vpshufb`/`tbl`・AVX-512 VNNI<br>・透過的な増分 check / 選択的純粋 test キャッシュ<br>・決定論的テストを支える 1 ワードの `VirtualIo`（仮想時計 + `MemFs`） | ・Typed effects とエフェクトハンドラ構文（明示 `Io` 渡しを維持し新構文を増やさない）<br>・言語からの `unsafe` 全廃（危険境界を `unsafe` で明示し、アプリ側で `0 unsafe` を機械強制する方針を維持）<br>・常駐デーモン前提のビルドモデル |
| **Rattle**（Anthropic） | ・SSA 最適化（`tv-ssa`）とレジスタ割当後 MIR・実機械語オブジェクト（`tv-direct`）の Z3 翻訳検証<br>・全 165 op の `O(1)` IR 形状検査と Direct MIR ベリファイア<br>・`std::crypto::secret` の静的定数時間検証<br>・形式仕様の純 Kizu 単一ツール `koto` への統一 | ・関数契約（`requires`/`ensures`）や依存型証明構文を言語本体へ埋め込んで通常ビルドの前提にすること（実行時チェック除去は既存 `where` 制約型の範囲伝播で行い、高度な定理証明・モデル検査は `koto` とコンパイラ内部検証へ分離） |
| **FTLC**（rysana-os） | ・最適化前同一関数重複排除（Pre-Opt ICF）<br>・`std` インターフェース・モジュール別 IR・ランタイム・コア CgCache シードのコンパイラ本体内蔵化（`libimage` / `rtmemo` 思想）<br>・ループ不変実行時除算の逆数乗算ホイスト<br>・直線コード SLP ベクトル化 | ・既存 `.o`/`.a`/`.so` リンク廃止や非 PIE・`.eh_frame` 廃止によるエコシステム互換性の切り捨て<br>・関数ポインタの実コードアドレス廃止（整数テーブル ID 化）<br>・デフォルト Haswell（AVX2）固定前提（baseline 互換を保ちつつ `@target_cpu` で段階対応）<br>・ベンチマーク特化の線形探索→LUT 書き換えパス |

---

## 20 日間の日次推移（2026/12/10 〜 12/29）

20 日間のマージ PR 164 本を日ごとに並べると、大きく **4 つの波** に分かれます。上段に日別マージ数とフェーズ推移、下段に第 3 波（Direct 最適化）と第 4 波（FTLC 由来最適化）の主要実測値をまとめました。

![2026 年 12 月の日次推移（計 164 マージ PR）と主要最適化の実測インパクト](/images/kizu-after-blood-rattle-ftlc/daily-timeline-and-wave4.png)

### 基準点（12/10：`v0.31`〜`v0.32`）── Blood 登場前の Kizu

12 月 10 日時点の Kizu は、手続き間 Region 安全性とメモリ安全性修正（Wave A〜D）、純 Kizu の HTTP/2・HTTP/3（QUIC）基盤が揃った段階でした。一方、今から振り返ると次の制約が残っていました。

- SIMD は 128-bit（`u8x16`）止まりで、256-bit AVX2 や 512-bit SIMD が未実装
- セルフホストビルドの Peak RSS が `3.84 GB` あり、ビルドは単一スレッドかつキャッシュも限定的
- 最適化の正しさはテストと Wasm 差動テスト中心で、Z3 による SSA・機械語の翻訳検証は未導入
- 形式仕様は Lean 4・TLA+（TLC）・Quint の外部 3 ツールに分散
- テスト時の時間やファイル I/O は実 OS に直接依存

---

### 第 1 波（12/11〜17）：Blood 登場直後 ── SIMD・GPU 3 系統・標準ライブラリ拡充

Blood が `bgrep` などの実用 CLI 5 本を先行公開した直後、まず手元の `kgrep` を同じマシン・同じ条件で突き合わせたことで、Kizu 側の最初の壁が明確になりました。

#### 12/11〜13（`v0.35.0`〜`v0.38.0`）：256-bit / 512-bit SIMD と標準ライブラリの穴埋め

- **12/11（[PR #2373](https://github.com/kizu-lang/kizu/pull/2373)、`v0.35.0`）**：256-bit `std::simd::u8x32`、ハードウェア `vpshufb`/`tbl`（`lookup_nibble_u8x32`）、SIMD スライス境界チェック除去（BCE）、スレッド安全な `File.read_at`（`pread`）を実装。これにより純 Kizu 製 `kgrep 0.1.1` は 54 MiB 単一ファイル検索で `bgrep 0.1.7` と並ぶスループットへ到達しました（詳細は前回の比較記事を参照）。
- **12/13（[PR #2395](https://github.com/kizu-lang/kizu/pull/2395)・[#2396](https://github.com/kizu-lang/kizu/pull/2396)・[#2397](https://github.com/kizu-lang/kizu/pull/2397)・[#2402](https://github.com/kizu-lang/kizu/pull/2402)）**：純 Kizu の `std::compress::zstd`・WebSocket・256-bit 浮動小数 FMA・AVX-512（`x86-64-v4`）ネイティブコード生成を追加。

#### 12/14〜17（`v0.39.0`〜`v0.43.2`）：`@target_cpu`・GPU 3 系統・ブラウザ完結コンパイラ

12 月 14 日は 20 日間で最多の **24 PR** をマージした日です。

- **`@target_cpu` と AVX-512 VNNI（[PR #2413](https://github.com/kizu-lang/kizu/pull/2413)）**：実行時 CPU 機能判定と関数マルチバージョニングを導入。FTLC のようにデフォルトを Haswell（AVX2）固定にせず、baseline バイナリのポータビリティを保ったまま上位 ISA を使い分ける土台を先に固めました。
- **ネイティブ Windows ARM64（[PR #2417](https://github.com/kizu-lang/kizu/pull/2417)）・`--opt=size`（[PR #2411](https://github.com/kizu-lang/kizu/pull/2411)）・`std` 暗号/HTTP 拡充（[PR #2414](https://github.com/kizu-lang/kizu/pull/2414)）**：Ed25519、ストリーミング SHA-2/HMAC、HTTP keep-alive/リダイレクト/SSE などを追加。
- **`std::gpu` 3 バックエンド立ち上げ（[PR #2412](https://github.com/kizu-lang/kizu/pull/2412)・[#2421](https://github.com/kizu-lang/kizu/pull/2421)–[#2428](https://github.com/kizu-lang/kizu/pull/2428)・[#2432](https://github.com/kizu-lang/kizu/pull/2432)）**：12/14〜16 にかけて macOS Metal、Linux/Windows Vulkan 1.3（lavapipe CI 含む）、NVIDIA CUDA ドライバ（PTX `sm_80`/`sm_89`/`sm_120a`・`ldmatrix`・`cp.async`・MMA）を同一言語・共通メタデータ（`kizu-gpu-v1`）上に揃えました。
- **12/17（[PR #2443](https://github.com/kizu-lang/kizu/pull/2443)）**：Kizu コンパイラ自身をメモリ内完結の `wasm32-browser` モジュールとしてビルド可能にしました。

---

### 第 2 波（12/19〜22）：Rattle 周辺の形式検証強化 ── 省メモリ・並列化・キャッシュ・Z3 TV・定数時間

機能が一気に増えたことで、コンパイラ自身のビルド速度・メモリ消費と、最適化バックエンドの正しさを機械的に保証する仕組みが次のボトルネックになりました。Anthropic の Rattle が「AI が書くコードと最適化を機械語まで検証する」方向性を打ち出した時期とも重なり、12 月 19 日〜22 日はコンパイラ基盤の体質改善と検証網羅へ集中しました。

#### 12/19：コンパイラ基盤の 4 大ボトルネックを一挙解消

12 月 19 日の 1 日だけで、メモリ・並列化・型不変条件伝播・増分キャッシュの 4 領域を入れました。

| PR | 施策 | 実測環境・条件 | Before → After（効果） |
|---|---|---|---:|
| [#2451](https://github.com/kizu-lang/kizu/pull/2451) | フェーズ境界レキシカル `Region` とバッファ再利用 | macOS arm64、セルフホストビルド Peak RSS | `3.84 GB → 1.24 GB`（**-67.6%**） |
| [#2452](https://github.com/kizu-lang/kizu/pull/2452) + [#2453](https://github.com/kizu-lang/kizu/pull/2453) | `0 unsafe` 並列 IR 最適化・命令選択・コード生成・字句解析 | Apple Silicon、セルフホスト `compiler --opt`（`1T → 8T`） | `12.66 s → 5.00 s`（**2.53×**、1T==8T SHA-256 一致） |
| [#2454](https://github.com/kizu-lang/kizu/pull/2454) | 制約付き型（`where`）の区間・非ゼロ・非 `-1` 範囲伝播 | SSA IR / Direct / Wasm | SMT 不使用・O(1) 予算で BCE・除算チェック・死分岐を除去 |
| [#2457](https://github.com/kizu-lang/kizu/pull/2457) | 透過的単発 CLI 増分キャッシュ（`StdInterface` / `Mod` / `Cg` / `Opt`） | Apple Silicon、28,045 LOC（40 モジュール）1 関数編集（7 回中央値） | `check` `23.2 → 8.9 ms`（RSS `-73%`）<br>`build --opt` `188.5 → 85.1 ms`（27/27 状態 `warm == cold` 一致） |

いずれもユーザー向けの新しい CLI フラグやビルドデーモンを追加せず、`KIZU_JOBS=1` と `8` の出力や `warm` と `cold` の出力がバイト単位で完全一致する機械ゲートを CI に組み込んでいます。

#### 12/19〜21：SSA から実機械語まで Z3 で証明する翻訳検証（`tv-ssa` / `tv-direct`）

Rattle のように言語構文へ依存型証明を埋め込む代わりに、Kizu は「コンパイラ自身の最適化とコード生成が意味を壊していないか」を Z3 で毎回証明する翻訳検証（Translation Validation）を CI に入れました。

- **`tv-ssa`（[PR #2450](https://github.com/kizu-lang/kizu/pull/2450) → [#2461](https://github.com/kizu-lang/kizu/pull/2461)）**：最適化前後の SSA IR を SMT-LIB2 に変換し、返り値・メモリ書込み・トラップ（ゼロ除算や境界違反）・停止性の一致を Z3 で証明。PR #2461 時点で **532 証明**（反例 0・不明 0、誤最適化を注入する self-test 8/8 検出、手元 2.1 s）に到達。
- **`tv-direct`（[PR #2464](https://github.com/kizu-lang/kizu/pull/2464) → [#2465](https://github.com/kizu-lang/kizu/pull/2465)）**：Direct バックエンドのレジスタ割当後 MIR だけでなく、`--emit unit-obj` が出力した **実際の ELF / Mach-O / COFF 機械語オブジェクト** を Python 標準ライブラリだけで自前デコード・記号実行し、最適化後 SSA との等価性（呼び出し規約の callee-saved と SP 保存、`vzeroupper` 欠落検出を含む）を Z3 で証明します。
  - x86-64（Linux/Windows）・ARM64（Linux/macOS）の 4 triple、SSE2/AVX2/AVX-512/VNNI/NEON/dotprod の各 CPU ティア、ループのカットポイント帰納証明、さらに壊れたパスを自動特定する `bisect` まで整備しました。
  - この検証自体が、実装直後に `tv-direct` リフタやバックエンドの潜在バグを複数炙り出しています（[PR #2474](https://github.com/kizu-lang/kizu/pull/2474) の誤コンパイル 5 件修正を含む）。

#### 12/22：新構文ゼロの定数時間暗号検証（`ct_verify`）

[PR #2473](https://github.com/kizu-lang/kizu/pull/2473) と [#2475](https://github.com/kizu-lang/kizu/pull/2475) では、`std::crypto::secret` と `declassify` の 2 関数（実体は恒等関数）をコンパイラが SSA 段階でフックし、秘密値が分岐・メモリアドレス・除算/剰余・可変シフト・浮動小数・`clz`/`ctz`・間接呼び出し・`extern "c"` 引数に流れる経路をコンパイルエラーとして拒否する静的テイント検証器 `ct_verify` を導入しました。

新構文もキーワードも増やさず、`std::crypto` の全暗号プリミティブ（AES/GCM、ChaCha20-Poly1305、HMAC/HKDF、X25519、Ed25519、ECDSA P-256/P-384、RSA CRT、ML-KEM、ML-DSA、SLH-DSA）へ適用したところ、公開出力など 49 箇所の `declassify` 境界が明確になり、ML-DSA の秘密依存シフト量などの実リークもコード側で修正できました。同日、[PR #2479](https://github.com/kizu-lang/kizu/pull/2479) で小固定配列 SROA と同型浮動小数構造体の内部レジスタ ABI も入っています。

---

### 第 3 波（12/23〜26）：Direct バックエンド最適化（Clang `-O2` 比 1.015×）と `koto` 統一

#### 12/23〜24（`v0.46.0` + コンパイラハードニング群）

2 日間で 37 PR をマージし、標準ライブラリの暗号（BLAKE2b/BLAKE3/Argon2id/XChaCha20）・16 バイト固定小数 `std::decimal::Decimal`・並行プリミティブ（`Select`・静的非巡回線形 `Shared<T>`・`Barrier`・ロック順序 lint 強化）を拡充するとともに、最適化に耐える足回りとして次の防御線を張りました。

- **全 165 IR op の `O(1)` 形状検査と Direct MIR 構造ベリファイア（[PR #2508](https://github.com/kizu-lang/kizu/pull/2508)）**：変更があった関数だけ中間検証する `ChangedOnly` モードを導入し、`slotread` が SROA 昇格直後の値を消していた実バグをその場で検出・修正。
- **網羅的 AST ウォーカー強制と Region / Allocator 由来検査（[PR #2512](https://github.com/kizu-lang/kizu/pull/2512)・[#2513](https://github.com/kizu-lang/kizu/pull/2513)・[#2519](https://github.com/kizu-lang/kizu/pull/2519)）**。

#### 12/25（[PR #2522](https://github.com/kizu-lang/kizu/pull/2522)）：Direct バックエンド汎用最適化で Clang `-O2` 比 `1.107× → 1.015×`

PR #2522 では、Wave 1 健全性修正 40 件・増分 zstd check/test キャッシュ・LSP Phase 1 に加え、ベンチマーク特化を避けた汎用最適化 6 系統（If-Conversion のコストモデルと投機健全性、大型構造体のゼロコピー `with`/借用除去/NRVO-RVO、SIMD `CondFail` BCE と予算付き展開・ARM64 `ldp/stp q`、暗号ループ向け `EorShift`/BE load+bswap 融合/レジスタ圧スケジューリング、非 void `try` 末尾簡約・リーフ `switch` shrink-wrap、2 冪剰余/厳密除算のビット演算化）を投入しました。

測定環境：**Apple M4 Max（macOS 27.0 arm64）**、`taskpolicy -b` / `nice -n 15`、1 回ウォームアップ＋5 回交互計測中央値、21 ベンチマーク × 7 ツールチェーン全 147 出力の SHA-256 一致を確認。比較基準は `kizu v0.46.0`（`ba44fa0d4526`、12/23）対 `kizu main`（`9d7fcfcc6`、12/25）、対照は Apple Clang 17.0.0・rustc 1.91.1・Zig 0.17.1・Go 1.27.4 です。

| ツールチェーン / バージョン | 全 21 ベンチ幾何平均（vs Clang `-O2`） | vs Clang `-O3` | 対 `-O2` 勝利数 | 中央ビルド時間 |
|---|---:|---:|---:|---:|
| Clang `-O3` | `0.9883×` | `1.0000×` | 12 / 21 | `214.0 ms` |
| Clang `-O2`（基準） | `1.0000×` | `1.0118×` | — | `212.3 ms` |
| Zig 0.17.1 (`ReleaseFast`) | `1.0017×` | `1.0136×` | 11 / 21 | `16,148.8 ms` |
| Rust 1.91.1 (`--release`) | `1.0032×` | `1.0151×` | 6 / 21 | `572.0 ms` |
| **Kizu 後（12/25 PR #2522）** | **`1.0147×`** | **`1.0267×`** | **8 / 21** | **`274.6 ms`** |
| Kizu 前（12/23 `v0.46.0`） | `1.1071×` | `1.1201×` | 7 / 21 | `231.0 ms` |
| Go 1.27.4 | `1.4812×` | `1.4988×` | 1 / 21 | `313.6 ms` |

特に遅かった上位のワークロードが大幅に縮まり、全 21 ベンチマークすべてが Clang `-O2` 比 `1.20×` 以内（最大 `csv_agg` `1.1968×`、19/21 が `1.15×` 以内、15/21 が `1.10×` 以内）に収まりました。

| 個別ベンチマーク | `v0.46.0`（vs `-O2`） | PR #2522 後（vs `-O2`） | 対 `v0.46.0` 高速化 | 主な要因 |
|---|---:|---:|---:|---|
| `quicksort_bsearch` | `2.1255×` | `1.0864×` | **1.96×** | 分岐なし `csel`/`csinc` コストモデル改善 |
| `gemm_blocked` | `1.9141×` | `1.0365×` | **1.85×** | SIMD BCE・NEON レジスタ累積・`ldp/stp q` |
| `expr_eval` | `1.3653×` | `1.0645×` | **1.28×** | 非 void `try` 末尾簡約・リーフ `switch` shrink-wrap |
| `sha256_stream` | `1.2929×` | `1.1173×` | **1.16×** | `EorShift`・BE load+rev 融合・4×展開・圧スケジューラ |
| `logagg` | `1.0710×` | `0.9287×` | **1.15×** | SCC リーフ優先インライン連鎖（`-O2` を逆転） |
| `sha3_keccak` | `1.2886×` | `1.1843×` | **1.09×** | 暗号ホットループ向けコード生成改善 |

さらに、特定ベンチへの過学習ではないことを確かめるため、最適化後に設計した**未知 7 ワークロード（OOD）**でも計測しました。幾何平均で対 `v0.46.0` **1.9636×** 高速化（対 `Clang -O2` `1.0824×`、内訳は `f32x8` GEMM `3.04×`、`f64x8` 非定数開始 GEMM `2.77×`、分岐なし `u32 upper_bound` `2.38×`、構造体スライス GEMM `2.21×`、1D 畳み込み `2.05×`、6-Arm AST 再帰 `1.07×`・`1.16×`）を確認しています。2.23 MB 構造体の生成・参照テストでも、スタックフレーム `4,480,064 B`（`2× memcpy`）から **コピー `0 B`・フレーム `48 B`（Wasm シャドウスタックも `0 B`）** になりました。

#### 12/25〜26（[PR #2521](https://github.com/kizu-lang/kizu/pull/2521)・[#2523](https://github.com/kizu-lang/kizu/pull/2523)）：実バグ 8 件修正と全 24 形式仕様の `koto` 移行

自作の純 Kizu 形式検証ツール `koto` を使って標準ライブラリを点検した結果、HTTP/2 キャンセル時の接続フロー制御デッドロック、QUIC 再送時のパケット番号拡張による詰まり、`std::math` 6 関数の精度・オーバーフロー不具合の計 **8 件** を見つけて修正しました（PR #2521）。そのうえで PR #2523 にて、JVM（TLC）・Node/Rust（Quint）・elan（Lean 4）の外部 3 ツールに分散していた全 24 形式仕様（レガシー 89 ファイル）を `koto` へ完全移行しました。

- 状態機械仕様 14 件：**95 / 95 検査通過**
- Quint 由来コンパイラモデル 6 件：**83 / 83 テスト通過・全 13 mutant 検出**
- Lean 4 由来定理仕様 4 件：**87 / 87 定理証明（0 axioms / 0 sorry）**

---

### 第 4 波（12/27〜29）：FTLC 解析由来 Wave 4 実装 ＋ `cimport`・Virtual Io・GPU 実用化

12 月 26〜27 日にかけて話題になった **FTLC**（`0.4.24` / commit `2233c557`）のソースコード 25.8 万行を読み解き、「本物の技術的強み」と「互換性切り捨て・条件差による優位」を分解しました。そのうえで Kizu に未実装かつ互換性を損なわず効く施策だけを抽出し、Wave 4 として 12 月 27〜28 日に連続実装しました。

#### 12/27：プロファイル駆動のビルド高速化と Pre-Opt ICF・静的定数配列

- **`ct_verify` 高速化とインライン後 DCE 前倒し（[PR #2525](https://github.com/kizu-lang/kizu/pull/2525)）**：`compiler --opt`（`KIZU_JOBS=4`・3 回交互中央値）の全体計測で、`ct_verify` に秘密到達性枝刈り（`32,684 ms → 187 ms`、約 175 倍）を入れ、インライン後に到達不能となった約半数の関数を最適化・検証前に削ることで、Cold **`224.0 s → 98.5 s`（-56.0%）**・Warm **`156.0 s → 34.3 s`（-78.0%）** まで短縮しました。検証や定数時間チェックの緩和は一切行っていません。
- **Pre-Opt ICF（[PR #2526](https://github.com/kizu-lang/kizu/pull/2526)）**：FTLC の `identical_functions` から着想を得て、ジェネリクス単相化で生まれる ABI 同型関数を最適化・コード生成前に畳み込むパスを追加。44 型ジェネリクススイートで **`1,100 / 1,357` 関数（81.1%）** を統合し、非 `--opt` の `__text` セクション **-49.9%**、Cold ビルド **-12.4%**、Warm **-16.7%** を記録しました。`ct_verify` の秘密到達性や `-g` デバッグビルドも損ないません。
- **定数配列の読み取り専用静的データ化（[PR #2528](https://github.com/kizu-lang/kizu/pull/2528)）**：定数配列を毎回スタック構築せず `.rodata` / `__TEXT,__const` / `.rdata` / Wasm data segment へ配置。Apple Silicon 100 万回参照（5 回中央値）で要素数 100 が `32.51 → 7.06 ms`（**4.6×**）、要素数 1,000 が `273.81 → 6.84 ms`（**40.0×**、$O(1)$）になりました。

#### 12/28（Wave 4 4 本一挙マージ）：内蔵キャッシュ・除算ホイスト・直線コード SLP

1. **検証済み `std` パック・ランタイム・コア CgCache の本体内蔵（[PR #2535](https://github.com/kizu-lang/kizu/pull/2535) + [#2537](https://github.com/kizu-lang/kizu/pull/2537)）**
   - FTLC の `libimage`（事前字句化埋込標準ライブラリ）と `rtmemo`（事前コンパイル済みランタイム機械語メモ）の思想を取り込みつつ、Kizu 流に **ディスクキャッシュの読み取り専用内蔵フォールバック** として設計しました。
   - stage1 が `KZESPK01`（strip 済み `std` インターフェース 299 KiB）・`KZIRPK01`（モジュール別 IR 508 KiB）・`KZRT0001`（ホストランタイム `.o` 78 KiB）・`KZCGPK01`（コア `std` CgCache シード 110 KiB）を決定論的に生成して stage2 へ埋め込みます（合計バイナリ増分は約 `+1.07 MiB`、`13.69 MB → 14.78 MB`）。
   - 実行時はライブ `std` ツリー全 221 ファイルの BLAKE3 ハッシュを照合し、1 バイトでも変更があれば即座にソース読み込みへフォールバックします。さらに `stage2 == stage3` 固定点テスト自体が「ソースビルド（stage1→stage2）と内蔵キャッシュフルヒット（stage2→stage3）のバイト完全一致ゲート」を兼ねます。
   - コールド実測（Darwin arm64、`taskpolicy -b`、`KIZU_JOBS=2`、毎回空キャッシュで交互計測）：
     - PR #2535（`6efcc2725 → A-1`、12 ペア）：`hello check` **`310.9 → 157.4 ms`（-49.4%）**、`tour/basics check` **`315.8 → 157.5 ms`（-50.1%）**、`hello build` **`1,096.0 → 730.4 ms`（-33.4%）**、`tests/behavior build --emit obj` **`1,094.3 → 683.9 ms`（-37.5%）**。
     - PR #2537（`A-1 35a2a60 → A-2 bf26c1722`、16 ペア）：A-1 の上からさらに `hello build` **`780.6 → 634.8 ms`（-18.7%）**、`hello build --opt` **`950.7 → 633.1 ms`（-33.4%）**、`tour/basics build --opt` **`874.5 → 648.6 ms`（-25.8%）**。なお 400 ファイル規模の `compiler` 本体ビルドでは比率はほぼ中立（`-1.1%`〜`+0.9%`）であり、小〜中規模ビルドや CI の単発起動・テストハーネスで特に効く結果でした。

2. **ループ不変実行時除算の逆数乗算ホイスト（[PR #2536](https://github.com/kizu-lang/kizu/pull/2536)）**
   - ハッシュテーブルのバケット数による `% cap` や 2D グリッド幅による `/ w`・`% w` のように、実行時に決まるループ不変除数の逆数乗数をループ前ヘッダへホイストし、内側ループの除算命令を 0 にします（ゼロ除算や `MIN / -1`、境界チェックとのトラップ順序も厳密保持、秘密値モジュールは対象外）。
   - 62 ペア AB/BA 交互計測（中央値 ns/item）と 128-bit 独立オラクル 676,440 比較での結果：

| CPU / ターゲット | ワークロード | Before (ns/item) | After (ns/item) | 高速化倍率 |
|---|---|---:|---:|---:|
| Apple M4 Max (arm64) | Grid（`/` と `%` 併用） | `16.713` | `3.651` | **4.58×** |
| Apple M4 Max (arm64) | Hash Lookup（`% cap`） | `38.834` | `18.068` | **2.15×** |
| Ryzen 7 9700X (`x86-64-v3`) | Grid | `2.239` | `0.635` | **3.53×** |
| Ryzen 7 9700X (`x86-64-v3`) | Hash Lookup | `3.918` | `2.190` | **1.79×** |
| Ryzen 7 9700X (`baseline`) | Grid / Hash Lookup | `2.240` / `3.933` | `0.654` / `3.904` | **3.42×** / `1.01×` |

   `x86-64 baseline` の `Lookup` だけは `1.01×` とほぼ横ばいでしたが、BMI2/CMOV 世代の `v3`/`v4` および ARM64 では両ワークロードとも大きく効いています。

3. **直線コード SLP ベクトル化（[PR #2538](https://github.com/kizu-lang/kizu/pull/2538)）**
   - ループではない直線コードの連続 4 ストア・同型構造体構築・整数リダクションを 128-bit ベクトル命令へ束ねる SSA パスを追加（浮動小数評価順序と明示 FMA、境界チェック、エイリアス安全性、秘密値除外を厳守）。
   - 16,384 要素 × 1,024 反復、30 ペア AB/BA 交互計測（中央値 ns / 4 要素）：

| CPU / ターゲット | `Mat4 × Vec4` | `RGBA blend` | `Vec4 integration` |
|---|---:|---:|---:|
| Apple M4 Max (arm64) | `11.947 → 5.546`（**2.15×**） | `6.595 → 3.115`（**2.12×**） | `6.381 → 2.325`（**2.74×**） |
| Ryzen 7 9700X（WSL2 `baseline`） | `2.043 → 0.780`（**2.62×**） | `1.296 → 0.399`（**3.25×**） | `1.276 → 0.375`（**3.40×**） |
| Ryzen 7 9700X（WSL2 `x86-64-v3`） | `2.037 → 0.781`（**2.61×**） | `1.323 → 0.383`（**3.46×**） | `1.286 → 0.268`（**4.81×**） |

   この PR 時点で、Z3 5.4.1 による翻訳検証は **`tv-ssa` 552 証明（self-test 8/8）・`tv-direct` CI 既定 1,363 証明（self-test 19/19）・全 CPU ティア 3,139 証明（2,979 厳密 + 160 有界、反例 0・不明 0）** に到達しました。

#### 12/29：開発体験と実用基盤の仕上げ（`cimport` 3 PR・Virtual Io 2 PR・GPU Compute 2 PR）

最終日の 12 月 29 日は、実プロジェクトから直接効く 3 領域を 7 PR で仕上げました。

1. **C ヘッダ取り込み `cimport` の実用化（[PR #2539](https://github.com/kizu-lang/kizu/pull/2539)・[#2541](https://github.com/kizu-lang/kizu/pull/2541)・[#2544](https://github.com/kizu-lang/kizu/pull/2544)）**
   - 未対応宣言が混在する現実の C ヘッダから健全な宣言だけを抽出し、スキップ箇所と依存経路を JSON で報告する部分成功（終了コード 3）を実装（#2539）。
   - LP64（Darwin/Linux）・LLP64（Windows）・ILP32（Wasm32）のターゲット別 ABI、opaque 型、双方向コールバック、固定長配列に対応し、macOS arm64 / Linux x86-64 / Windows x86-64 の 3 環境すべてで C `offsetof` 往復テスト 3/3 に合格（#2541）。
   - `--preprocess` を明示したときだけ Clang を呼び出す設計（通常ビルドの Clang 非依存を維持）と、`--include` による必要型再帰抽出・`--public`・`--out` 原子的保存を追加し、`koto` 37 仕様と MBT 1,358 件で不一致 0、SQLite と CoreFoundation の実リンク実行まで確認しました（#2544）。

2. **Blood のテスト体験から着想した Virtual Io（[PR #2540](https://github.com/kizu-lang/kizu/pull/2540)・[#2542](https://github.com/kizu-lang/kizu/pull/2542)）**
   - Blood の Typed effects の魅力の一つは「本番コードを書き換えずにテストで時計や I/O を差し替えられること」です。Kizu はすでに `Io` を明示引数で受け渡す設計だったため、新しい構文やエフェクトハンドラを足さず、既存の **1 ワード `Io` 値の下位 2 bit タグ**（`00` evented / `01` blocking / `10` failing / `11` virtual）だけで実現しました。

```kizu
let allocator = mem::page_allocator();
var state = try testing::virtual_io_new(allocator, time::instant(1000), time::unix(0));
defer state.deinit(allocator);
let handle = testing::virtual_io(var state);

let deadline = time::after(handle, time::seconds(5));
try testing::advance(handle, time::millis(4999));
time::sleep(handle, time::millis(1));
let now = time::now(handle);
testing::expect(now.equals(deadline));
```

   - PR #2540 で決定論的仮想時計 `VirtualClock`、PR #2542 でアロケータ所有のインメモリファイルシステム `MemFs`（inode 寿命分離・原子的リネーム・所有権チェッカによる `Io` 借用エスケープ拒否付き）を実装しました。
   - 本番のブロッキング経路は vtable も TLS もロックも増やしておらず、Linux x86-64 での 32 B 読み書き追加コストは `+0.52 ns` / `+0.61 ns`、stage2 バイナリ増分も `+0.39%`（Linux）〜`+0.47%`（macOS）に収まっています。

3. **GPU Compute の実用拡張（[PR #2543](https://github.com/kizu-lang/kizu/pull/2543)・[#2545](https://github.com/kizu-lang/kizu/pull/2545)）**
   - サブグループ幾何情報と排他的プレフィックス和（`simd_prefix_exclusive_sum_u32`）を Metal / SPIR-V / PTX へ出力しつつ、`--gpu-unchecked` 指定時でも分岐・ループ出口の収束安全性を SSA で検査（84 モジュール検証、#2543）。
   - CPU と同じ `std::sync::AtomicI32`/`AtomicU32` 型を GPU スライスとワークグループ共有メモリへ再利用し、パイプライン生成時にサイズ指定できる動的共有メモリ `group_scratch<T>()` を追加（Apple Silicon Metal・NVIDIA CUDA・Vulkan/lavapipe 実機検証、#2545）。

---

## 執筆時点で進行中・次段の取り組み（未マージ）

ここまでに挙げた数値と機能はすべて 2026 年 12 月 29 日までに `origin/main` へマージ・検証済みの内容です。一方、FTLC 解析と Virtual Io 設計から切り出した残りの項目は、執筆時点で未マージ・次段の作業として進めています。

| 項目 | 状態 | 狙い |
|---|---|---|
| **Wave 5 PR 1：32B 内部呼び出し規約の一般化** | 進行中（未マージ） | 現行の同型浮動小数構造体（#2479）に限定せず、非 export・非アドレス取得の内部関数で整数・混在 32B 構造体やエラーユニオンをレジスタ分割渡し・返しする（`direct/internal_abi.kizu`） |
| **Wave 5 PR 2：最適化事実 JSON（`--facts`）** | 次段（未マージ） | FTLC の `facts.cpp` に着想を得て、インライン化・ベクトル化・SLP・BCE の成否と拒否理由を機械可読 JSON で出力し、CI リグレッション監視や性能調査に活用 |
| **Virtual Io PR 3：障害注入・決定論テストキャッシュ検証** | 次段（未マージ） | 部分書込や異常終了の障害注入と、選択的純粋テストキャッシュとの整合性検証 |

---

## おわりに

Blood・Rattle・FTLC という方向性の異なる 3 つのプロジェクトをきっかけに、20 日間で 164 本の PR を積み上げたことで、Kizu は「脱 LLVM の自作セルフホスト言語」という実験段階から、

- Apple M4 Max・21 ベンチマーク幾何平均で **Clang `-O2` 比 `1.015×`**（全 21 種が `1.20×` 以内）
- Z3 翻訳検証 **3,139 証明（反例 0）**＋定数時間暗号検査＋純 Kizu 形式検証ツール `koto` への **24 仕様統一**
- 増分キャッシュと 4 種内蔵パックによるコールド／ウォーム双方のビルド短縮
- 新構文ゼロのまま 1 ワードで動く `VirtualIo`、`cimport`、3 バックエンド GPU Compute

まで一気に引き上がりました。

外部の話題作に触れたとき、表に出ているベンチマーク倍率やキャッチコピーだけを追うのではなく、実装と計測条件を分解して「自分の設計原則と両立する本物の技術」だけを検証ゲート付きで取り込む進め方は、結果として一番遠回りが少ないと感じています。次は進行中の 32B 内部呼び出し規約と `--facts` 最適化レポートを仕上げていく予定です。

https://github.com/kizu-lang/kizu
