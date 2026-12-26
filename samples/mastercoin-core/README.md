# Mastercoin Core design documents

Three documents from the Mastercoin revival, December 2026, written and
revised under my direction as lead maintainer of
[Mastercoin Core](https://github.com/mastercoin-MSC/mastercoin-core).
They are included as samples of three kinds of technical writing:
specification, adversarial review, and research synthesis.

Canonical copies live in the repo under
[`doc/mastercoin/`](https://github.com/mastercoin-MSC/mastercoin-core/tree/main/doc/mastercoin);
these are snapshots as of 26 December 2026 (`PEG-DESIGN.md` incorporates
the 12 December sign-off decisions and follow-up red-team and cross-model
audit mitigations; `BITVM-BRIDGE.md` reflects the cross-reference and
status refresh in [PR #837](https://github.com/mastercoin-MSC/mastercoin-core/pull/837);
`PEG-REDTEAM.md` is unchanged from 12 December 2026).

1. **[PEG-DESIGN.md](PEG-DESIGN.md)** — *Specification.* The design for
   protocol-level pegged currencies: a bonded redemption fund, batched
   redemption epochs, an oracle heartbeat, and a failure rule (freeze
   issuance, then pay pro rata) written into the spec in advance.
   Design discussion: [issue #38](https://github.com/mastercoin-MSC/mastercoin-core/issues/38);
   C++ implementation merged in [PR #79](https://github.com/mastercoin-MSC/mastercoin-core/pull/79)
   (parked at `NEVER_ACTIVATED_BLOCK` on mainnet).

2. **[PEG-REDTEAM.md](PEG-REDTEAM.md)** — *Adversarial review.* The red-team
   pass over the peg design: three iterations of attack, hardening, and
   re-attack, including four critical findings the design had to answer
   before it could be taken seriously.

3. **[BITVM-BRIDGE.md](BITVM-BRIDGE.md)** — *Research brief.* How
   Mastercoin could get BTC-backed collateral with the least trust anyone
   currently knows how to achieve: the state of BitVM bridges, a
   wrapped-BTC property profile, its eligibility as the peg's bond asset,
   and the trust statement that would ship in user-facing material —
   trust-minimized under a 1-of-n honest-watcher assumption, never
   "trustless."
