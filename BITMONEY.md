# BitMoney

Fork of Monero turned into **BitMoney** with fixed emission and a separate network identity.

## Emission (in code)

| Parameter        | Value                |
|------------------|----------------------|
| Block reward     | **50 BITM** per block |
| Maximum supply   | **33,333,333 BITM**  |
| Premine          | 0                    |
| Decimals         | 12                   |

Implemented in `src/cryptonote_basic/cryptonote_basic_impl.cpp` (`get_block_reward`).

## Network identity (in code)

| Item              | Value                          |
|-------------------|--------------------------------|
| Name              | `bitmoney`                     |
| Mainnet P2P port  | 19080                          |
| Mainnet RPC port  | 19081                          |
| Mainnet ZMQ port  | 19082                          |
| Address prefix    | 0x1e (main), distinct test/stage |
| NETWORK_ID        | BitMoney-specific UUID         |
| Genesis nonce     | 33333 (mainnet)                |

Implemented in `src/cryptonote_config.h`.

## What you still need to do locally

1. **Clone and build**
   ```bash
   git clone --recursive https://github.com/BitMarcus/monero.git bitmoney
   cd bitmoney
   mkdir build && cd build
   cmake -D CMAKE_BUILD_TYPE=Release ..
   make -j$(nproc)
   ```

2. **Run a private testnet / offline node** (do not connect to Monero peers):
   ```bash
   ./bin/monerod --testnet --offline --fixed-difficulty=1 --data-dir ~/bitmoney-testnet
   ```
   Or use `--regtest` style flags available in the tree.

3. **Mine a few blocks** and confirm the reward is 50 BITM and the chain is independent.

4. **Genesis note**: The genesis *transaction* blob is still the historical Monero one with a new nonce. For a completely clean launch you should generate a fresh genesis transaction; the current setup is enough to run a private chain for testing emission and identity.

5. **Seed nodes / checkpoints**: Clear any hard-coded Monero seeds if you plan a public network.

## Disclaimer

This is experimental research software. It is **not** audited. Do not put real value on it until you have tested thoroughly and obtained professional security review.
