<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="sheer-lockup-dark.svg">
    <img alt="Sheer" src="sheer-lockup.svg" width="420">
  </picture>
</p>

**Sheer** is a verification-first programming language (`v0.0.1`, SemVer `0.x.y`) where specifications, contracts, and implementation stay aligned in a single `.sheer` source, compiling to deterministic native static binaries.

Without separate manual proof files or unstructured prose comments, a single `.sheer` codebase drives semantic contract and effect diffs (`sheer diff`), incremental SMT-LIB2 proof verification and built-in bounded `@exclusive` actor model checking (`sheer verify`), protocol-neutral documentation and `SpecGraph` JSON extraction (`sheer doc`, `sheer spec`), isolated deterministic tests (`sheer test`), and deterministic native static binary builds (`sheer build`).

The name carries three senses: transparent, pure and uncompromising, and sheer as a clean vertical plane. Specifications and executable code overlap directly in one readable source, with runtime safety checks kept enabled in production and verification failing closed on solver unknowns or timeouts.

- [sheerlang/sheer](https://github.com/sheerlang/sheer): Compiler, reference interpreter, code generator, verifier, and CLI
- [sheerlang/sheer-docs](https://github.com/sheerlang/sheer-docs): Authoritative language specification, hierarchical `std.*` design, and architecture roadmap
- [sheerlang/brand](https://github.com/sheerlang/brand): Visual identity, logos, color tokens, favicons, and naming guidelines

---

**Sheer** は、単一のソースコード（`.sheer`）から仕様・契約検証・安全なネイティブバイナリを一気通貫で導出する、静的型付き・検証指向プログラミング言語です（`v0.0.1`、`0.x.y` 系で継続発展）。

別立ての手動証明ファイルや散文コメントを使わず、単一の `.sheer` ソースから仕様差分監査（`sheer diff`）、増分 SMT-LIB2 証明および組み込み有界アクターモデル検査（`sheer verify`）、プロトコル中立な仕様書・`SpecGraph` JSON 抽出（`sheer doc` / `sheer spec`）、隔離テスト（`sheer test`）、決定的なネイティブ静的バイナリ生成（`sheer build`）までを駆動します。

名前には「透明（見通せること）」「純粋で妥協のないこと」「切り立った垂直の明快さ」の 3 つの意味を込めています。本番でも実行時安全チェックを省略せず、検証器は未解決・タイムアウト時に必ず安全側（fail-closed）へ倒れます。

- [sheerlang/sheer](https://github.com/sheerlang/sheer): コンパイラ、参照インタプリタ、コード生成器、検証器、CLI
- [sheerlang/sheer-docs](https://github.com/sheerlang/sheer-docs): 言語仕様正本、階層標準ライブラリ（`std.*`）設計、アーキテクチャとロードマップ
- [sheerlang/brand](https://github.com/sheerlang/brand): ロゴ、カラーパレット、ファビコン、命名と利用ガイドライン
