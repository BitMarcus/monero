# BitMoney (BITM)

**Private Proof-of-Work cryptocurrency** — fork of Monero with fixed emission.

| Parameter        | Value                |
|------------------|----------------------|
| Ticker           | BITM                 |
| Block reward     | **50 BITM**          |
| Max supply       | **33,333,333 BITM**  |
| Premine          | None                 |
| Consensus        | Proof-of-Work (RandomX) |
| Privacy          | Mandatory (Monero-style) |
| Block time       | ~120 seconds         |

> **This repository is the source code.**  
> A blockchain only runs when people run the software on real computers.  
> Publishing code on GitHub does **not** mean a live network is online 24/7.

See [BITMONEY.md](BITMONEY.md) for the exact changes from upstream Monero.

---

## What this is

- Open-source node + wallet software derived from [Monero](https://github.com/monero-project/monero)
- Separate network identity (ports, network ID, address prefixes)
- Fixed 50 BITM reward per block until the hard cap

## What this is not

- Not a hosted or “always-on” service
- Not listed on exchanges
- Not audited as a finished product
- Not something you can buy or spend until a real network is running and someone sells you coins

## Build (Linux example)

```bash
git clone --recursive https://github.com/BitMarcus/monero.git bitmoney
cd bitmoney
mkdir build && cd build
cmake -D CMAKE_BUILD_TYPE=Release ..
make -j$(nproc)
```

Dependencies are the same as Monero (GCC, CMake, Boost, OpenSSL, ZeroMQ, libsodium, etc.).

## Run a private test node (offline)

```bash
./bin/monerod --testnet --offline --fixed-difficulty=1 --data-dir ~/bitmoney-data
```

This starts **your** node. It is not a global always-running network unless you and others keep nodes online.

## License

Same as upstream Monero (BSD-style). See [LICENSE](LICENSE).

## Upstream

Based on the Monero Project codebase. Privacy tech (ring signatures, stealth addresses, RingCT, RandomX) comes from that work. Emission and network identity were changed for BitMoney.

---

**Status:** Experimental source code. Build and run it yourself to use it. No guarantee of a public live network.
