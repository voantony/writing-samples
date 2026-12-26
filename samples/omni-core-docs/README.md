# Omni Core documentation (volunteer)

These pages are documentation I wrote against the Omni Core source in October 2026, as unpaid volunteer work. All three documentation PRs were merged into `OmniLayer/omnicore` (`develop`) on 18 December 2026.

Omni Core is an open-source Bitcoin client with Omni Layer support. I was a founding board member of the Mastercoin Foundation (later Omni) from 2013 to 2016. The writing here is recent documentation work, not paid employment.

- [Reducing transaction fees](reducing-transaction-fees.md) — a user guide I added, with estimated sizes by address type, what works on mainnet today, and a warning not to use `bc1…` addresses for Omni tokens until those types are activated. Merged in [`OmniLayer/omnicore#1337`](https://github.com/OmniLayer/omnicore/pull/1337) ([`041e95f`](https://github.com/OmniLayer/omnicore/commit/041e95f182636c7bb6f482ca4b2c565bf8822f20)).
- [Debug log categories](debug-log-categories.md) — a reference I added by reading `InitDebugLogLevels()` and the `msc_debug_*` flags in the source. It lists every `-omnidebug` category, the default, what it actually logs, and which names are accepted but unused. Merged in [`OmniLayer/omnicore#1324`](https://github.com/OmniLayer/omnicore/pull/1324) ([`fe04c15`](https://github.com/OmniLayer/omnicore/commit/fe04c1549a5fa00e3f86c950e4f4d8ac6384ceab)).
- [`redeemaddress` applies only to Class B](redeemaddress.md) — a correction to the RPC docs. The old text said `redeemaddress` was the address that could spend the transaction dust. It is only used for Class B (bare multisig) data outputs; for the default Class C encoding it is validated but has no effect. Merged in [`OmniLayer/omnicore#1323`](https://github.com/OmniLayer/omnicore/pull/1323) ([`f14a090`](https://github.com/OmniLayer/omnicore/commit/f14a09016b38cb7343a05363ef3a7745fe737c4a)).

I also proposed related build, bug-fix, and test PRs in the same stretch of work (twelve of which were also merged into `OmniLayer/omnicore` on 18 December 2026, for fifteen merged PRs total). Those are code changes, not included here.
