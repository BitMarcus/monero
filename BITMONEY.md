# BitMoney (Monero fork)

## Emission (applied in code)

| Parameter        | Value                |
|------------------|----------------------|
| Block reward     | **50 BITM** per block |
| Maximum supply   | **33,333,333 BITM**  |
| Premine          | 0                    |
| Decimals         | 12                   |

The function `get_block_reward` in `src/cryptonote_basic/cryptonote_basic_impl.cpp` has been replaced with a fixed 50 BITM reward that stops at the hard cap.

## Still required before this is a separate working chain

1. **Network identity** (`src/cryptonote_config.h`):
   - New `NETWORK_ID` (UUID)
   - New P2P / RPC / ZMQ ports
   - New address prefixes
   - `CRYPTONOTE_NAME` → `"bitmoney"`

2. **New genesis block** (otherwise it still starts from Monero’s genesis).

3. Clear or replace seed nodes and checkpoints.

4. Build and run a **private testnet** to verify rewards and that the chain does not talk to Monero.

Until the identity changes are done, a binary built from this tree can still be confused with Monero.

## How to test (after identity changes)

```bash
git clone --recursive https://github.com/BitMarcus/monero.git
cd monero
# apply remaining config changes, then:
mkdir build && cd build
cmake ..
make -j$(nproc)
# run with --testnet or a custom data directory offline
```

**This is experimental. Do not use with real value until thoroughly tested and audited.**
