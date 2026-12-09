# BitMoney modifications (from Monero fork)

This repository is a fork of [monero-project/monero](https://github.com/monero-project/monero) intended to become **BitMoney**.

## Intended parameters (as requested)

| Parameter              | Value                          |
|------------------------|--------------------------------|
| Name                   | BitMoney                       |
| Ticker                 | BITM                           |
| Block reward           | **50 BITM** per block          |
| Maximum supply         | **33,333,333 BITM**            |
| Premine                | 0                              |
| Consensus              | Proof-of-Work (RandomX)        |
| Privacy                | Monero-style (mandatory)       |

> Note on the number: “33 333 333 million” was interpreted as a maximum supply of **33,333,333 BITM**. If you meant 33,333,333 million (i.e. 3.333×10¹³), say so and the constant can be adjusted.

## Required code changes (you must still apply these)

Monero does **not** use a simple fixed reward + hard cap. The emission is calculated in:

- `src/cryptonote_basic/cryptonote_basic_impl.cpp` → `get_block_reward(...)`
- Related constants in `src/cryptonote_config.h` (`MONEY_SUPPLY`, `EMISSION_SPEED_FACTOR_PER_MINUTE`, `FINAL_SUBSIDY_PER_MINUTE`, `COIN`, etc.)

To get exactly **50 BITM per block** until the cap is reached you need to replace the smooth-emission logic with something equivalent to:

```text
if (already_generated_coins + 50*COIN > MAX_SUPPLY)
  reward = MAX_SUPPLY - already_generated_coins;  // last block
else
  reward = 50 * COIN;
```

(plus the existing block-size penalty logic if you want to keep it).

### Identity changes that must be made so this is not Monero

Edit `src/cryptonote_config.h`:

1. `CRYPTONOTE_NAME` → `"bitmoney"`
2. New `NETWORK_ID` (new UUID) for mainnet, testnet, stagenet
3. New P2P / RPC / ZMQ ports (e.g. 19080 / 19081 / 19082)
4. New address prefixes (`CRYPTONOTE_PUBLIC_ADDRESS_BASE58_PREFIX` etc.) so addresses look different
5. New genesis transaction + nonce (otherwise you still start from Monero’s genesis)
6. Clear seed nodes / checkpoints

Until those are done, a binary built from this tree is still Monero from the network’s point of view.

## Decimal places

Monero uses 12 decimal places (`COIN = 10^12`).  
50 BITM = `50 * 1000000000000` atomic units.  
Max supply 33,333,333 BITM = `33333333 * 1000000000000` atomic units.

## Status

- This file records the project intent.
- The full emission rewrite and genesis regeneration are **not** automatically applied by this commit; they require careful local edits and testing on a private chain.
- See also the design repository: https://github.com/BitMarcus/BitMoney

**Do not run a mainnet with real value until the consensus changes are complete, tested, and audited.**
