# Writing samples

Technical writing by Antony Vo. These are real pages I wrote for personal and volunteer projects. Nothing here is paid client work, and I have not had a paid technical writing job.

Fishers, Indiana, USA · [github.com/voantony](https://github.com/voantony) · antonyvo@mastercoin.org

## Samples

1. **[Omni Core documentation](samples/omni-core-docs/)**  
   Volunteer documentation written against the Omni Core source in October 2026: a guide to reducing transaction fees, a reference for every `-omnidebug` log category, and a correction to the `redeemaddress` RPC docs. All three documentation PRs were merged into `OmniLayer/omnicore` (`develop`) on 18 December 2026 ([`#1323`](https://github.com/OmniLayer/omnicore/pull/1323), [`#1324`](https://github.com/OmniLayer/omnicore/pull/1324), [`#1337`](https://github.com/OmniLayer/omnicore/pull/1337)). I have since become lead maintainer of Mastercoin Core, the forward implementation of the protocol, where this documentation work continues (see Other published docs).

2. **[Fedimint privacy and trust page (`fedimint.org#80`)](https://github.com/fedimint/fedimint.org/pull/80)**  
   A volunteer docs fix, October 2026. The page said a simple majority of guardians could collude and that guardians can't see your transactions. I checked the fedimint source and rewrote it: a federation needs more than two thirds of guardians to sign, and guardians do see each transaction's amount and timing, they just can't link the notes. Merged into fedimint.org on 7 December 2026 ([`1d8aa77`](https://github.com/fedimint/fedimint.org/commit/1d8aa77b5b54dad2ad35d8561f6caa93c945d4de)).

3. **[Mastercoin Core design documents](samples/mastercoin-core/)**  
   Three documents from the Mastercoin revival, December 2026, written and revised under my direction as lead maintainer: a protocol specification (the bonded-fund peg design, refreshed as of 26 December 2026 after sign-off and audit hardening), an adversarial review (the peg red team), and a research brief (BitVM-bridged BTC as bond collateral). Canonical copies live in the Mastercoin Core repo.

## Other published docs

I also maintain the documentation for [Mastercoin Core](https://github.com/mastercoin-MSC/mastercoin-core), the forward implementation of the Omni protocol: eighty-eight documents under [`doc/mastercoin/`](https://github.com/mastercoin-MSC/mastercoin-core/tree/main/doc/mastercoin) (excluding directory READMEs — 62 top-level specs, guides, evaluations, and runbooks plus 26 design, evidence, release, and review records), including the canonical [Mastercoin v2 protocol specification](https://github.com/mastercoin-MSC/mastercoin-core/blob/main/doc/mastercoin/MASTERCOIN-SPEC.md), the revival roadmap, the bonded-fund peg design and its red-team review, a BitVM bridge research brief, post-quantum specifications (QSB adoption and hash-only crypto resilience), privacy-foundation and shielded-pool specifications, a whitepaper audit, and developer/operator guides (cost model, `electrs` companion indexer, issuer quickstart, and machine-verified feature-gate and operator-config inventories) — written and revised under my direction as lead maintainer. Three of them are included as samples above.

I also maintain [Why Mastercoin Matters](https://github.com/mastercoin-MSC/why-mastercoin-matters), a public, evidence-graded research and briefing record on the Mastercoin protocol, its origins, structural trade-offs, and open research questions.

I also wrote the architecture and reference documentation for [agent-routing](https://github.com/voantony/agent-routing), a public guide and runnable script kit for coordinating AI coding agents across multiple machines (job schema, age-encrypted secret handling, resource playbooks, and a self-testable setup).

I also wrote the user and install documentation for [OpenCourtVision](https://github.com/voantony/opencourtvision-oss) (public archived snapshot; ongoing development moved private), a local audio-and-vision pipeline that finds points in a tennis match, tracks the score, and cuts 4K highlights. The repository README is the best public copy of that writing.

## Notes

- I made only light wording edits here. I did not add features, metrics, or employers.
- Personal projects are personal or volunteer work, not freelance contracts.
