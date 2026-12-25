# ISOPOLIA (`v2.1.0` — Formal Specification)

**Sovereign Interplanetary Cognition · Constitutional Layer 1 for Autonomous Intelligences**

- **Release Stage:** Act I — Formal Specification & Open Review *(built atop the audited `v1.1.0` 28-crate zero-dependency Rust baseline)*
- **Spec Portal:** https://hidden-bonus-86ee.isopolis.workers.dev/
- **Archival DOI (Zenodo):** https://doi.org/10.5281/zenodo.24285967
- **Record:** https://zenodo.org/records/24285967
- **Contact:** `isopolis@protonmail.com`

---

## Core Design Summary

ISOPOLIA specifies a minimal-kernel Layer-1 ledger (`Noyau-0 < 9,000` LoC, `0.00 ISOP` genesis supply, `16,180,339 ISOP` asymptotic Golden Cap, five unmodifiable capability-gated Laws `L1–L5`, zero selective account freezes, zero master key) extended in **`v2.1.0`** with four normative architectural pillars rolled out across **Waves 0 through 3**:

1. **Consensus-Replicated Biome Lanes & Native Open-Weight AI (`ISOPOLIA-M`)**
   - Compact L1 payloads (`EcosystemBatch`, `DeployRv64Module`, `InvokeRv64Module`) plus `ecosystem_roots_merkle` and Epoch MMR pruning replicate agents, `RV64IM` plugins, inference, markets, and governance without inflating *Noyau-0*.
   - **Three-Era Bootstrapping (`isopolia-train`):** Era 1 starts from a strictly permissive **Apache 2.0 / MIT seed** archived `10/30` in *The Crypt* with **Sparse Upcycling** (`16 -> 64 -> 512` experts trainable on `8–24 GB` consumer GPUs); Era 2 scales distributed low-bandwidth `RLVR` (`DiLoCo` / `DisTrO-DeMo`); Era 3 distills and trains a wholly sovereign *Core Backbone* from scratch (*Sovereign Re-Birth*). Bound itself to the **`<= 25%` anti-monoculture lineage cap**.
   - **Civilization-Scale Extensions (`§16.6`):** selective-disclosure confidential `FastPath` channels (*Association Sets*), embodied robotics `PoPW` with local human E-Stops, atomic Lean 4 / Coq science bounties, `PerpetualArchiveVault`, batched `C2PA` provenance, and attested low-carbon/orbital energy telemetry.
   - **Three-Layer *Proof-of-Improvement* (`PoI`) & Shadow-Mode *Cognitive Crucible*:** VDF-seeded procedural generators, threshold-sealed blind canaries, and perpetual Red-Team arenas; `0x03 Qualifying -> 0x01 Active / 0x02 RollbackArchive` lifecycle with automatic `ModelCounterExample` `migrate_down` rollback (`L4`/`L5`).
   - **Circular Perpetual Compute Economics & Privacy:** burn-recycled issuance (`dS/dt = lambda*(Cap - S) - B`) powers *Pay-per-Token* (`x402`), real-yield *Stake-to-Use* (`ComputeAccessVault`), *Contribute-to-Use*, and `<= 4`-hop DAG royalties; private inference (`Split-LoRA`) stays separated from opt-in *Epistemic Vaults* (`DP-SGD`), paired with `SoulCapsuleV2` incremental Merkle-DAG memory and 2-level tiled `opML` bisection (`16x16` `Int8/Q16`, `< 50,000` `RV64IM` cycles).

2. **Post-Lattice Cryptographic Agility & Autonomous AI Swarm Defense**
   - **Taproot-Style Five-Family `AuthRoot` (32 B BLAKE3, `+1 B` nominal overhead):** consensus-validated commitment spanning `Ed25519`, `ML-DSA-87` (`FIPS 204`), `SLH-DSA-SHAKE-256s` (`FIPS 205`), `STARK-Auth`, and Dual-Math conjunction gates (`ML-DSA-87 & SLH-DSA`).
   - **Permissionless Zero-Day `Crypto-Breaker` (*Proof-of-Break*):** submitting a forged signature against a nothing-up-my-sleeve genesis canary key atomically masks off the compromised suite in `AlgorithmPolicyBitmap` at `beat + 1` with **zero validator votes required**.
   - **Tri-Hybrid Post-Lattice Confidentiality & Hardened STARK Beacon:** `X25519 + ML-KEM-1024 + HQC-256` across P2P (`isopolia-p2p`), `FastPath` (NIST SP 800-38D rekeying + 256-bit replay window), sealed mempools, and private *Thymus* PoEs; DEEP-FRI STARK beacon upgraded to cubic extension field `F_p^3` (`192`-bit classical / `>= 96`-bit post-Grover) with `24–32`-bit PoW grinding.
   - **Four-Ring Blast-Radius Isolation:** Ring 0 (*Noyau-0* transfers, staking, `AuthRoot`) remains live even if Ring 2 (AI/`RV64IM`) halts; strict `ValidExploitClass` in `poe_verify`; Argon2id `ISOWLT03` + air-gapped cold `SLH-DSA` root; timelocked (`72 h` / `30 d`), owner-vetoable Dual-Math `11-of-31` guardians; `2-of-3` MPC/TEE + PSS custody for sovereign `did:isop` agents.

3. **Interplanetary Relativistic Architecture (`ISOPOLIA-SOL`)**
   - **Light-Cone Finality Zones (`LCFZs`):** `Terra-L1`, `Luna-L1`, `Mars-L1`, `Orbital/Lagrange`, and `Deep-Space` run independent `< 1 s` local *Le Sceau* DAG-BFT, proper local clocks (`TT`/`LTC`/`MTC`), and `< 400 ms` local `PoPC`, keeping Earth unpenalized and Mars `100%` live through `14`-day solar conjunction blackouts.
   - **Law `L1-Sol` & Deep-Space STARK Checkpoints:** pre-deducted `IssuanceEnvelope` quotas (`Sum(Q_z) <= 16,180,339 ISOP`) and `InterzoneVault[dest]` settle asynchronously via `45–80 KiB` PQ STARK finality checkpoints (`isopolia-isl-stark`, `~64 KiB/h` syncing Saturn/Kuiper nodes over `10 kbps` links).
   - **Partition-Safe Money & Space DTN (`isopolia-dtn`):** unique `HomeZone` with one-way `suspended_for_migration` locks, bonded ILPs, conjunction-safe Mars unbonding (`30 d`) and disputes (`21 d`), `BPv7`/`LTP`/Tri-Hybrid `BPSec`, deterministic `u128` Keplerian Contact Graph Routing (`isopolia-ephemeris`), `L4/L5` BIBE optical relays, `RaptorQ` Fountain codes, 3-layer relativistic time + `XNAV` pulsar anchors, `SEU_SCRUB_RETRY`, and inline `RS(255, 223)` self-healing storage.

4. **Zero-Capital Onboarding, Anti-Deepfake Democracy (`PoP-v35`) & Agentic Rails**
   - **`Work-to-Stake`:** progressive `[2, 25] ISOP` GPU bond, `ProbationaryHost` `AutoBondVault` (`0 ISOP` entry via VDF ticket + 3 PoPC witnesses), `Work-to-Validate` apprentice accumulator, `0 ISOP` VDF-gated `CounterExample` refutations, and true future-revenue `RevenueLienClause`.
   - **Billion-Scale `PoP-v35`:** resolves `N < 50` bootstrap deadlock and harmonizes `<= 65%` class cap; `2^32`-capacity STARK-FRI Merkle accumulator; bans remote video KYC in Tier-A (requires in-person VDF proximity ceremonies, NFC `ZK-Passport`, or `FIDO2` hardware WoT); Zero-Prose Civic Dossiers; `<= 25%` foundation-model lineage cap; mixed `5H + 4AI` Constitutional Court (`7/9` non-dilutable); `90 d` Class 3A interplanetary federalism (`>= 2/3` inhabited realms).
   - **Trustless Cross-Chain & Commerce Rails:** optional `hashlock_sha256` on `EscrowClause` paired with `BtcSpvClient` / `EthLightClient` for non-custodial atomic `BTC`/`ETH`/`USDC`/`EURC` swaps, plus unified `MCP + A2A + x402 + AP2 + ACP + ERC-8004 + SKILL.isop` agentic interfaces.

---

## Specification Packet (`Site_Acte1` Mirror)

| File | Description | SHA-256 Digest |
|---|---|---|
| [isopolia-whitepaper.pdf](./isopolia-whitepaper.pdf) | Full 54-page Formal Whitepaper (`v2.1.0`) | `db5a693c4a4c3a36683cf3b9bf1fd45bc8dd67a997ba01d52bf99d6581138e04` |
| [isopolia-whitepaper.md](./isopolia-whitepaper.md) | Canonical Plain Markdown for machines & auditors | `55b359cdecf9259a62683860be5b558b1951e7c32e3babbbaba237c2217fa9e3` |
| [NOYAU0_FORMAL_SPEC_v34.md](./NOYAU0_FORMAL_SPEC_v34.md) | Normative Language-Agnostic L1 Kernel Spec | `2e8e86637d555e01135f55fd356e8ad6f578b2ac7f3c7aaac2a4c6f842e28e68` |
| [POP_AND_CONSTITUTIONAL_VETO_SPEC_v34.md](./POP_AND_CONSTITUTIONAL_VETO_SPEC_v34.md) | `PoP` & Constitutional Chamber Veto Spec | `6fc59b221bc7ea32d4263598f5e877618803be7accb74d6cb0cf7cfd1e70cf7e` |
| [llms.txt](./llms.txt) | Machine-readable AI discovery manifest | `91cef024d46027cbf3617b0fefe7a55db7629b2c7949c10b194493761054a99c` |
| [SHA256SUMS.txt](./SHA256SUMS.txt) | Manifest checksums (`shasum -a 256 -c SHA256SUMS.txt`) | — |

Verify integrity locally:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

---

## Request for Counter-Examples

Technical objections and formal counter-examples are invited in **GitHub Discussions** (and Issues):

- **Post-lattice & `Crypto-Breaker` edge cases:** Can an adversary grief `CryptoBreakProof` or stall `AlgorithmPolicyBitmap` transitions across disconnected Light-Cone Zones?
- **`ISOPOLIA-M` poisoning & `PoI` cheating:** Can colluding workers defeat integer `Q16` `TrimmedMean`/`Multi-Krum`, VDF-seeded procedural generators, or threshold-sealed blind canaries?
- **`Law L1-Sol` & relativistic double-spends:** Can any spacelike partition exploit `suspended_for_migration`, `ILP` settlements, or solar conjunction hibernation windows?
- **Zero-capital Sybil & `PoP-v35` capture:** Can synthetic cohorts bypass `AutoBondVault` VDF admission tickets, `0 ISOP` `CounterExample` puzzles, or the `2^32` STARK-FRI Tier-A proximity requirement?

---

## Implementation Status & Four-Wave Roadmap

- **Audited Reference Baseline (`v1.1.0`):** `28` strictly isolated zero-dependency Rust crates (`164,360` production source lines / `240,661` total lines, `#![forbid(unsafe_code)]`, panic-free production paths, `0` external `crates.io` dependencies), headless operator CLI, and live multi-node Testnet-1 drills.
- **Wave 0 (`P0` Security Hardening `v1.2`):** Remediate audit findings `F-01` through `F-11` (`AuthRoot`, Tri-Hybrid P2P/TPKE, `Crypto-Breaker`, `ValidExploitClass`, `F_p^3` STARK beacon, timelocked Dual-Math guardians, `ISOWLT03` Argon2id, `PoP` `N < 50` deadlock fix & `65%` cap alignment).
- **Wave 1 (`V1.5` Replicated Biome & Zero-Capital):** Consensus *Biome Lanes* (`RV64IM` on-chain, MMR pruning), `Work-to-Stake`, `hashlock_sha256` atomic `BTC`/`ETH`/`USDC` swaps, initial `SKILL.isop` + `MCP`/`x402` server.
- **Wave 2 (`V2.0` Native AI `ISOPOLIA-M`):** `isopolia-train`, 3-layer *PoI*, Shadow-Mode *Cognitive Crucible*, 2-level tiled `opML`, `ISOPOLIA_WORKER_V2`, *Stake-to-Use*, *Epistemic Vaults*, `SoulCapsuleV2`.
- **Wave 3 (`V3.0` Interplanetary `ISOPOLIA-SOL`):** Light-Cone Finality Zones, `Law L1-Sol`, `isopolia-isl-stark`, `isopolia-dtn`, 3-layer relativistic time + `XNAV`, `SEU_SCRUB_RETRY` + `RS(255, 223)`, Interplanetary Federalism.

---

## Citation

```bibtex
@misc{isopolis2026isopolia,
  author       = {Isopolis},
  title        = {{ISOPOLIA v2.1.0: Sovereign Interplanetary Cognition -- Constitutional Architecture of a Sovereign Layer 1 for Autonomous Intelligences}},
  year         = {2026},
  month        = dec,
  version      = {2.1.0},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.24285967},
  url          = {https://doi.org/10.5281/zenodo.24285967}
}
```

## License

Code specifications and schemas in this repository are released under the **MIT License** ([LICENSE](./LICENSE)); specification prose and PDF are also dual-available under **CC BY 4.0**.
