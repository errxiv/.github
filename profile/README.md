# errXiv — PROSE TO LEAN. STDERR.

Machine-checked mathematical counterexamples, citation-chain propagations, and constructive theorem repairs surfaced by formalizing **1,000 scientific papers** (`16,689` pages) into **1,452 Lean 4.19.0 + Mathlib proof files** (`119,302` LOC, `0` `sorry`).

## Bidirectional Entry Points

| Resource | Link | Scope |
|---|---|---|
| **Live Publication Portal** | **[https://www.errxiv.org/](https://www.errxiv.org/)** *(mirror: [errxiv.com](https://errxiv.com/))* | Interactive 3D/2D counterexample visualizations, verbatim 240-DPI PDF theorem excerpts, KaTeX dossiers, and embedded `.lean` viewers (`#record-<code>` permalinks) |
| **Lean 4 Proof Corpus & Metadata** | **[`errxiv/errxiv-lean`](https://github.com/errxiv/errxiv-lean)** | All `1,452` `.lean` files (`119,302` LOC), sanitized `1,000`-paper bibliography (`metadata/`), and `26` relational index tables (`index/`) |
| **Bidirectional Index (`errXiv` ↔ `.lean`)** | **[`index/errxiv_bidirectional_index.json`](https://github.com/errxiv/errxiv-lean/blob/main/index/errxiv_bidirectional_index.json)** | Machine-readable two-way mapping between all **57 errXiv dossiers** (`https://www.errxiv.org/#record-<code>`) and exact **84 Lean 4 source modules & declaration line numbers** |
| **Human-Readable Bidirectional Tables** | **[`errxiv-lean#bidirectional-index-a`](https://github.com/errxiv/errxiv-lean#bidirectional-index-a--errxiv-dossiers--lean-4-proof-locations-57-findings)** | Full forward table (**57 Findings → `.lean` lines**) and reverse table (**84 `.lean` modules → errXiv dossiers**) |
| **AI / LLM & JSON Feeds** | [`/data/issues.json`](https://www.errxiv.org/data/issues.json) · [`/llms.txt`](https://www.errxiv.org/llms.txt) · [`/llms-full.txt`](https://www.errxiv.org/llms-full.txt) | Full structured JSON dataset & complete markdown proof corpus with GitHub declaration deep links |
| **Official Channels** | [X (`@errxiv`)](https://x.com/errxiv) · [Bluesky (`@errxiv.org`)](https://bsky.app/profile/errxiv.org) · [Mathstodon (`@errXiv@mathstodon.xyz`)](https://mathstodon.xyz/@errXiv) · [YouTube (`@errxiv`)](https://www.youtube.com/@errxiv) · [Reddit (`u/errXiv`)](https://www.reddit.com/user/errXiv/) · [HN (`errXiv`)](https://news.ycombinator.com/user?id=errXiv) · [`contact@errxiv.org`](mailto:contact@errxiv.org) | Official verified announcements, counterexample videos, and community discussions |

## Verification Standards

1. **Dual Kernel Certificates**: Every published anomaly is backed by *both* a machine-checked refutation of the literal printed statement (`¬LiteralClaim`) and a constructive proof of the repaired theorem (`RepairedClaim`) using only standard Lean 4 axioms (`propext`, `Classical.choice`, `Quot.sound`, `0` `sorry`).
2. **Cross-Paper Citation Alignment**: Shared definitions across `68` equivalence classes and `55` sub-propositions catch missing hypotheses and normalization factors propagated across citation chains (e.g. [`T1709`](https://www.errxiv.org/#record-T1709) → [`T6504`](https://www.errxiv.org/#record-T6504), [`T4782`](https://www.errxiv.org/#record-T4782) → [`T4781`](https://www.errxiv.org/#record-T4781) → [`T6938`](https://www.errxiv.org/#record-T6938)).
3. **Explicit Scope Boundaries**: Each dossier documents the exact PDF SHA-256 prefix, page/theorem location, and unaffected parameter regimes so localized edge cases are never extrapolated beyond their stated scope.
