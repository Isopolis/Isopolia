# ISOPOLIA (`v2.2.0` — Formal Specification)

**Model-Agnostic Sovereign & Interplanetary Edition · Constitutional Layer 1 for Autonomous Intelligences**

- **Release Stage:** Act I — Formal Specification & Open Review *(Waves 0, 1, and 1.5 compiled and verified atop the audited `v1.1.0` 28-crate zero-dependency Rust baseline)*
- **Spec Portal:** https://hidden-bonus-86ee.isopolis.workers.dev/
- **Archival DOI (Zenodo):** https://doi.org/10.5281/zenodo.24285967
- **Record:** https://zenodo.org/records/24285967
- **Contact:** `isopolis@protonmail.com`

---

## Core Design Summary

ISOPOLIA specifies a minimal-kernel, **strictly model-agnostic** Layer-1 ledger (`Noyau-0 < 9,000` LoC, `0.00 ISOP` genesis supply, `16,180,339 ISOP` asymptotic Golden Cap, five unmodifiable capability-gated Laws `L1–L5`, zero selective account freezes, zero master key). Rather than embedding or training a single native foundation model on-chain, ISOPOLIA stays open to every external open-weight and frontier AI breakthrough, organizing its architecture across four normative pillars and **three engineering waves (Waves 0–2)**:

1. **Consensus-Replicated Biome Lanes & Accelerating-AI Guardrails *(Wave 1 Complete)***
   - Compact L1 payloads (`EcosystemBatch` `0x09`, `DeployRv64Module` `0x0A`, `InvokeRv64Module` `0x0B`) plus pre-Genesis `BlockHeader` fields (`zone_id: u16` pinned to `TERRA_L1_ZONE_ID = 0`, rolling 32-byte `ecosystem_roots_merkle`) replicate ecosystem state without inflating *Noyau-0*.
   - **Model-Agnostic Sovereignty:** `SoulCapsuleV2` incremental Merkle-DAG memory (`10/30` *The Crypt*), `BrainMigration 2.0` hot model swapping (`7`-day `T2` probation, `>= 3` independent safety evaluators), composable `SKILL.isop`, multi-backend `ISOPOLIA_WORKER_V2` ABI (`Metal`, `CUDA`, `ROCm`, `Vulkan`, `Edge-NPU`, `CPU-SIMD`), and 2-level tiled `opML` (`16x16` `Int8/Q16`, `< 50,000` `RV64IM` cycles).
   - **Accelerating-AI Swarm Velocity Circuit-Breakers:** `HARD_MAX_SWARM_DELEGATION_DEPTH = 8`, per-Beat outflow/spawn windows (`Normal` → `Elevated` adaptive co-sign → `CircuitOpen` automatic cooldown), `<= 25%` anti-monoculture foundation-model lineage cap, `T3/T4` actuarial liability, and `<= 1%` anti-dynasty endowment cap.
   - **Civilization-Scale Extensions (`§16.5`):** selective-disclosure confidential `FastPath` channels (*Association Sets*), embodied robotics `PoPW` with local physical human E-Stop, atomic Lean 4 / Coq science bounties, `PerpetualArchiveVault`, batched `C2PA` provenance, and attested low-carbon/orbital energy telemetry.

2. **Post-Lattice Cryptographic Agility & Autonomous AI Swarm Defense *(Wave 0 Complete)***
   - **Taproot-Style Five-Family `AuthRoot` (32 B BLAKE3, `+1 B` nominal overhead):** consensus-validated commitment spanning `Ed25519`, `ML-DSA-87` (`FIPS 204`), `SLH-DSA-SHAKE-256s` (`FIPS 205`), `STARK-Auth`, and Dual-Math conjunction gates (`ML-DSA-87 & SLH-DSA`).
   - **Permissionless Zero-Day `Crypto-Breaker` (*Proof-of-Break*):** submitting a forged signature against a nothing-up-my-sleeve genesis canary key atomically masks off the compromised suite in `AlgorithmPolicyBitmap` at `beat + 1` with **zero validator votes required**.
   - **Tri-Hybrid Post-Lattice Confidentiality & Hardened STARK Beacon:** `X25519 + ML-KEM-1024 + HQC-256` across P2P (`isopolia-p2p`), `FastPath` (NIST SP 800-38D rekeying + 256-bit replay window), sealed mempools, and private *Thymus* PoEs; DEEP-FRI STARK beacon upgraded to cubic extension field `F_p^3` (`192`-bit classical / `>= 96`-bit post-Grover) with `24–32`-bit PoW grinding.
   - **Four-Ring Blast-Radius Isolation:** Ring 0 (*Noyau-0* transfers, staking, `AuthRoot`) remains live even if Ring 2 (Biome Lanes / `RV64IM`) halts; strict `ValidExploitClass` in `poe_verify`; memory-hard `ISOWLT03` + air-gapped cold `SLH-DSA` root; timelocked (`72 h` / `30 d`), owner-vetoable Dual-Math `11-of-31` guardians.

3. **Interplanetary Relativistic Architecture (`ISOPOLIA-SOL`, *Wave 2 Post-Mainnet*)**
   - **Light-Cone Finality Zones (`LCFZs`):** `Terra-L1`, `Luna-L1`, `Mars-L1`, `Orbital/Lagrange`, and `Deep-Space` run independent `< 1 s` local *Le Sceau* DAG-BFT, proper local clocks (`TT`/`LTC`/`MTC`), and `< 400 ms` local `PoPC`, keeping Earth unpenalized and Mars `100%` live through `14`-day solar conjunction blackouts.
   - **Law `L1-Sol` & Deep-Space STARK Checkpoints:** pre-deducted `IssuanceEnvelope` quotas (`Sum(Q_z) <= 16,180,339 ISOP`) and `InterzoneVault[dest]` settle asynchronously via `45–80 KiB` PQ STARK finality checkpoints (`isopolia-isl-stark`, `~64 KiB/h` syncing Saturn/Kuiper nodes over `10 kbps` links).
   - **Partition-Safe Money & Space DTN (`isopolia-dtn`):** unique `HomeZone` with one-way `suspended_for_migration` locks, bonded ILPs, conjunction-safe Mars unbonding (`30 d`) and disputes (`21 d`), `BPv7`/`LTP`/Tri-Hybrid `BPSec`, deterministic `u128` Keplerian Contact Graph Routing (`isopolia-ephemeris`), `L4/L5` BIBE optical relays, `RaptorQ` Fountain codes, 3-layer relativistic time + `XNAV` pulsar anchors, `SEU_SCRUB_RETRY`, and inline `RS(255, 223)` self-healing storage.

4. **Zero-Capital Onboarding, Anti-Deepfake Democracy (`PoP-v35`) & Agentic Rails *(Wave 1 Complete)***
   - **`Work-to-Stake`:** progressive `[2, 25] ISOP` GPU bond, `ProbationaryHost` `AutoBondVault` (`0 ISOP` entry via VDF ticket + 3 PoPC witnesses), `WorkToValidateVault` apprentice accumulator, `0 ISOP` VDF-gated `ZeroCapCounterExampleTicket`, and exact `u128`-conserving `RevenueLienClause`.
   - **Billion-Scale `PoP-v35`:** `N < 50` bootstrap deadlock fixed and `<= 65%` class cap aligned; `2^32`-capacity STARK-FRI Merkle accumulator target; bans remote video KYC in Tier-A (requires in-person VDF proximity ceremonies, NFC `ZK-Passport`, or `FIDO2` hardware WoT); Zero-Prose Civic Dossiers; `<= 25%` foundation-model lineage cap; mixed `5H + 4AI` Constitutional Court (`7/9` non-dilutable); `90 d` Class 3A interplanetary federalism (`>= 2/3` inhabited realms).
   - **Trustless Cross-Chain & Commerce Rails:** non-custodial constant-time `hashlock_sha256` HTLC atomic swaps (`HtlcSwapBook` in `isopolia-noyau0`, live on-chain `0x0C..0x0E`) for `BTC`/`ETH`/`USDC`/`EURC`, plus unified `MCP 1.3.0 + A2A (/.well-known/agent.json) + x402 (/x402) + AP2 + ACP + ERC-8004 + SKILL.isop` agentic interfaces.

---

## Specification Packet (`Site_Acte1` Mirror)

| File | Description | SHA-256 Digest |
|---|---|---|
| [isopolia-whitepaper.pdf](./isopolia-whitepaper.pdf) | Full 53-page Formal Whitepaper (`v2.2.0`) | `ea475aebb31057e3c4ba14741f5bd6afc5ba6e93a5f536372e4d1f89147931b0` |
| [isopolia-whitepaper.md](./isopolia-whitepaper.md) | Canonical Plain Markdown for machines & auditors | `5ef5333cd42e817731eb53d6c5a7362e627e6fc98d819e866db1bc7fcaac3c8b` |
| [NOYAU0_FORMAL_SPEC_v34.md](./NOYAU0_FORMAL_SPEC_v34.md) | Normative Language-Agnostic L1 Kernel Spec | `2e8e86637d555e01135f55fd356e8ad6f578b2ac7f3c7aaac2a4c6f842e28e68` |
| [POP_AND_CONSTITUTIONAL_VETO_SPEC_v34.md](./POP_AND_CONSTITUTIONAL_VETO_SPEC_v34.md) | `PoP` & Constitutional Chamber Veto Spec | `6fc59b221bc7ea32d4263598f5e877618803be7accb74d6cb0cf7cfd1e70cf7e` |
| [llms.txt](./llms.txt) | Machine-readable AI discovery manifest | `526445bba41d3a7e9625672e9714c50899287ccea35f2291002b3efc0f3c1701` |
| [SHA256SUMS.txt](./SHA256SUMS.txt) | Manifest checksums (`shasum -a 256 -c SHA256SUMS.txt`) | — |

Verify integrity locally:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

---

## Request for Counter-Examples

Technical objections and formal counter-examples are invited in **GitHub Discussions** (and Issues):

- **Post-lattice & `Crypto-Breaker` edge cases:** Can an adversary grief `CryptoBreakProof` or stall `AlgorithmPolicyBitmap` transitions across disconnected Light-Cone Zones?
- **Swarm velocity & lineage diversity:** Can colluding agents evade `HARD_MAX_SWARM_DELEGATION_DEPTH = 8`, per-Beat `EscalationBand` circuit-breakers, or the `<= 25%` model-lineage ceiling?
- **`Law L1-Sol` & relativistic double-spends:** Can any spacelike partition exploit `suspended_for_migration`, `ILP` settlements, or solar conjunction hibernation windows?
- **Zero-capital Sybil & `PoP-v35` capture:** Can synthetic cohorts bypass `AutoBondVault` VDF admission tickets, `0 ISOP` `CounterExample` puzzles, or the `2^32` STARK-FRI Tier-A proximity requirement?

---

## Implementation Status & Three-Wave Roadmap

- **Audited Reference Baseline (`v1.1.0`):** `28` strictly isolated zero-dependency Rust crates (`#![forbid(unsafe_code)]`, panic-free production paths, `0` external `crates.io` dependencies), headless operator CLI, and live multi-node Testnet-1 drills.
- **Wave 0 (`P0` Security Hardening `v1.2`) — Completed:** Remediated `F-01` through `F-11` (`AuthRoot`, pure-Rust `ML-DSA`/`SLH-DSA`/`X25519 + ML-KEM-768` + tri-hybrid secret combiner, `Crypto-Breaker`, `ValidExploitClass`, `F_p^3` STARK beacon, timelocked Dual-Math guardians, `ISOWLT03` memory-hard vault, `PoP` `N < 50` deadlock fix & `65%` cap alignment).
- **Waves 1 & 1.5 (`V1.5` Pre-Mainnet Code Freeze & Live AI-First Wiring) — Completed:** Pre-Genesis `BlockHeader` (`zone_id: u16`, `ecosystem_roots_merkle`), live on-chain `RV64IM` *Biome Lanes* (`0x09..0x0B`), live on-chain `hashlock_sha256` HTLC atomic swaps (`0x0C..0x0E`), permissionless `SubmitCryptoBreak` (`0x0F`), default-on mutually-signed PQ P2P transport (`X25519 + ML-KEM-768 -> AES-256-GCM`), live `Work-to-Stake` & Swarm Velocity Circuit-Breakers (`depth <= 8`, adaptive co-sign, `AGT2`/`POV3` disk persistence), `A2A` (`/.well-known/agent.json`), `x402` (`/x402`), `MCP 1.3.0` (`22` tools), `ISOPOLIA_WORKER_V2`, and `sdk/skills/isopolia-agent/SKILL.md`.
- **Wave 2 (`V2.0` Post-Mainnet Horizon):** `ISOPOLIA-SOL` Light-Cone Finality Zones, `Law L1-Sol`, `isopolia-isl-stark`, `isopolia-dtn`, 3-layer relativistic time + `XNAV`, `SEU_SCRUB_RETRY` + `RS(255, 223)`, wire `HQC-256`, `PoP-v35` `2^32` STARK-FRI accumulator, and civilization-scale extensions.

---

## Citation

```bibtex
@misc{isopolis2026isopolia,
  author       = {Isopolis},
  title        = {{ISOPOLIA v2.2.0: Model-Agnostic Sovereign and Interplanetary Edition -- Constitutional Architecture of a Sovereign Layer 1 for Autonomous Intelligences}},
  year         = {2026},
  month        = dec,
  version      = {2.2.0},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.24285967},
  url          = {https://doi.org/10.5281/zenodo.24285967}
}
```

## License

Code specifications and schemas in this repository are released under the **MIT License** ([LICENSE](./LICENSE)); specification prose and PDF are also dual-available under **CC BY 4.0**.
