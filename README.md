# Writing samples

Technical writing by Antony Vo. These are real pages I wrote for personal and volunteer projects. Nothing here is paid client work, and I have not had a paid technical writing job.

Fishers, Indiana, USA · [github.com/voantony](https://github.com/voantony) · antonyvo@mastercoin.org

## Samples

1. **[Omni Core documentation](samples/omni-core-docs/)**  
   Volunteer documentation written against the Omni Core source in October 2026: a guide to reducing transaction fees, a reference for every `-omnidebug` log category, and a correction to the `redeemaddress` RPC docs. These pages are not official Omni Layer documentation and had not been merged when this portfolio was published. I have since become lead maintainer of Mastercoin Core, the forward implementation of the protocol, where this documentation work continues (see Other published docs).

2. **[Fedimint privacy and trust page (`fedimint.org#80`)](https://github.com/fedimint/fedimint.org/pull/80)**  
   A volunteer docs fix, October 2026. The page said a simple majority of guardians could collude and that guardians can't see your transactions. I checked the fedimint source and rewrote it: a federation needs more than two thirds of guardians to sign, and guardians do see each transaction's amount and timing, they just can't link the notes. Merged into fedimint.org on 7 December 2026 ([`1d8aa77`](https://github.com/fedimint/fedimint.org/commit/1d8aa77b5b54dad2ad35d8561f6caa93c945d4de)).

3. **[Mastercoin Core design documents](samples/mastercoin-core/)**  
   Three documents from the Mastercoin revival, December 2026, written and revised under my direction as lead maintainer: a protocol specification (the bonded-fund peg design), an adversarial review (the peg red team), and a research brief (BitVM-bridged BTC as bond collateral). Canonical copies live in the Mastercoin Core repo.

## Other published docs

I also maintain the user and install documentation for [OpenCourtVision](https://github.com/voantony/opencourtvision-oss), a local audio-and-vision pipeline that finds points in a tennis match, tracks the score, and cuts 4K highlights. The live README is the best copy of that writing.

I also maintain the documentation for [Mastercoin Core](https://github.com/mastercoin-MSC/mastercoin-core), the forward implementation of the Omni protocol: twenty-three documents under [`doc/mastercoin/`](https://github.com/mastercoin-MSC/mastercoin-core/tree/maintained/doc/mastercoin), including the revival roadmap, the bonded-fund peg design and its red-team review, a BitVM bridge research brief, the QSB adoption analysis, a whitepaper audit, and feature-gate and privacy-foundation specifications — written and revised under my direction as lead maintainer. Three of them are included as samples above.

## Notes

- I made only light wording edits here. I did not add features, metrics, or employers.
- Personal projects are personal or volunteer work, not freelance contracts.
