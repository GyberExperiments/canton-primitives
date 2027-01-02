# Changelog

## 1.0.0, 2 January 2027

First tagged version. The contracts target DAML SDK 2.9.3. They are not audited and need a port for Canton 3.

- `OtcOffer`, `Escrow`, `Collateral` and `Settlement`, with shared types in `OtcTypes`.
- Escrow, settlement and collateral can be closed. Before 24 December 2026 their closing choices always failed.
- 17 named tests pass.
- The documentation lists the known limits of every contract.
