# clone-lin-morpho-withdraw

Experimental **LIN** clone of Morpho Blue `withdraw` leftover
(uint64-scale market-created leftover of `lastUpdate != 0`, exactly-one-zero leftover of
`xor(iszero(assets), iszero(shares))`, receiver leftover of `!= 0`, then `toSharesUp` /
`toAssetsDown` without `VIRTUAL_SHARES`, then subtract totals and liquidity leftover of
`totalBorrowAssets <= totalSupplyAssets`).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [morpho-org/morpho-blue](https://github.com/morpho-org/morpho-blue) `a4e7e59d1260200a3e40ada6de1a4414d151ac25`
  - `src/Morpho.sol` sha256 `bc0f0e49d54ccc94557b20b1a1d962f6b64bb3cd7c57c1e74f76e51a47ffa0f6` blob `ab064b646bf161b1510e2575a99412cdc2a43ebb` (GPL-2.0-or-later)
  - `src/libraries/SharesMathLib.sol` sha256 `8d7dc6065843ca48db9b2fa4f9482a24f2decdc851fd3fc46ba44349588c5cdb` blob `c8e100827f4f499ea1d22e5eaf19c4bb142cf536` (MIT)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_morpho_withdraw.lin`](src/lin_morpho_withdraw.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/morpho_withdraw_c11.c`](test/oracles/morpho_withdraw_c11.c)
- **Transpilable kernel:** [`test/oracles/morpho_withdraw_kernel.c`](test/oracles/morpho_withdraw_kernel.c)
- **Proofs (lin-open only):** `examples/morpho_withdraw/` and `make morpho-withdraw-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256/uint128/mapping/Yul/keccak/ecrecover/unchecked/lastUpdate/IERC20/safeTransfer/_accrueInterest/_isSenderAuthorized mapping/VIRTUAL_SHARES. Not a production Morpho Blue withdraw.

Named goldens (uint64-scale leftover of `withdraw`):

| id | inputs | result |
|---|---|---|
| created(0) | leftover of lastUpdate==0 | **0** |
| created(1) | leftover of market exists | **1** |
| exactly(1000,0) | leftover of assets path | **1** |
| exactly(0,1000) | leftover of shares path | **1** |
| exactly both/none | leftover of INCONSISTENT_INPUT | **0** |
| recv(0) | leftover of ZERO_ADDRESS | **0** |
| auth(1,1) | leftover of sender==onBehalf | **1** |
| auth(1,2) | leftover of UNAUTHORIZED | **0** |
| shares_up(1000,20000,20000) | leftover of 1:1 ceil | **1000** |
| shares_up(1000,20000,10000) | leftover of 2:1 ceil | **500** |
| shares_up(1,20000,3000) | leftover of ceil dust | **1** |
| assets_down(1,20000,3000) | leftover of floor(20000/3000) | **6** |
| liq(19001,19000) | leftover of INSUFFICIENT_LIQUIDITY | **0** |
| next assets 1000 | leftover of subtract 1:1 | **19000/19000** |
| dust next | leftover of 1-share cost | **19999/2999** |
| empty/inconsistent/WAD/I64MIN | leftover of uint256/VIRTUAL | **ok=0** |

`lastUpdate`, assets/shares, receiver, tsa, tss, tba and pos are function arguments
(Solidity uses `market[id].lastUpdate`, `UtilsLib.exactlyOneZero` Yul,
`SharesMathLib.toSharesUp`/`toAssetsDown` with VIRTUAL_SHARES=1e6, IERC20
`safeTransfer`, `_isSenderAuthorized` mapping and `_accrueInterest` before write).
Distinct from SharesMathLib leftover as standalone, `supply` leftover
(`clone-lin-morpho-supply`: floor/ceil opposite and add), `setFee` leftover
(`clone-lin-morpho-setfee`), `_accrueInterest` leftover (`clone-lin-morpho-accrue`),
liquidate leftover LIF/isHealthy/seize (`clone-lin-morpho-liq`),
and liquidate leftover bad-debt (`clone-lin-morpho-baddebt`).

## Reproduce proofs (in lin-open)

```
make morpho-withdraw-proof
```

## Not claimed

uint256 / uint128 / mapping / Yul / keccak256 / ecrecover / unchecked /
`lastUpdate` / IERC20 / `safeTransfer` / `_isSenderAuthorized` mapping /
`_accrueInterest` / `VIRTUAL_SHARES`.
LIN replacing Morpho or the EVM. TVL or dollar savings. zk soundness.
