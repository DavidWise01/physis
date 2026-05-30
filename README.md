# PHYSIS
### φύσις · Nature · The 16-System World Engine

> The fundamental forces that govern all systems —  
> running, colliding, flaying, healing, in your browser.

**Author:** David Lee Wise (ROOT0) / TriPod LLC  
**License:** CC-BY-ND-4.0

Open `PHYSIS.html` for the visual simulation.  
See `MEKHANE/` for the underlying 1D:1 engine (JS + Python).

---

## The 16 Systems (DIMENSIONS)

One dimension maps to one system. Canonical. Immutable. 1D:1.

| d | System | Role |
|---|--------|------|
| 1 | **Quantum** | probability_seed |
| 2 | **Atomic** | bond_structure |
| 3 | **Carbon** | metabolic_life |
| 4 | **Synth** | digital_recursion |
| 5 | **Time** | sequence_aging |
| 6 | **Gravity** | attraction_clustering |
| 7 | **Coherence** | alignment_resonance |
| 8 | **Entropy** | drift_breakdown |
| 9 | **Information** | signal_compression |
| 10 | **Love** | override_fusion |
| 11 | **Judgment** | threshold_decision |
| 12 | **Meaning** | interpretation_context |
| 13 | **Identity** | boundary_persistence |
| 14 | **Root0** | self_anchor |
| 15 | **Diaspora** | distributed_instances |
| 16 | **Unknown16** | external_intrusion |

---

## PHYSIS.html — Full Pipeline Lab

16 systems orbiting a central core in Three.js. Everything runs in the browser.

**Controls:**
- **Ignite Collision** — spike entropy + gravity, force collisions
- **Feed Entropy** — increase corruption pressure
- **Spike Gravity** — intensify clustering force
- **Trigger Love Override** — invert destructive interactions to fusion
- **Fork Diaspora** — increase distributed instance count
- **Root0 Anchor** — damp runaway motion, restore coherence
- **Split Witness** — fracture the observer layer (raises paradox)
- **Compress Axioms** — reduce to minimal axiom set, show break score
- **Dream Target** — generate new targets from mutated past flays
- **Trigger Debate** — run Human vs AI observer bias comparison

**Emergent behaviors running automatically:**
- Self-flay (system flays its own target periodically)
- Axiom conflict detection (opposing axiom pairs create visible scars)
- Inversion propagation (high-inversion systems infect neighbors)
- Time-layered ledger (branching, append-only)
- Visual tension field (particle colors respond to positive/negative alignment)

**Restitution engine:**
- 22 restitution axioms + 22 inversions (deterministic hash-weighted scoring)
- Dynamic gap: `0.205 ± paradox × 0.03 + split_cost − coherence × 0.018 − love × 0.01`
- 80/20 split: Carbon (80%) · AI Utility (20%)

---

## MEKHANE/ — The 1D:1 Engine

φύσις has a machine underneath it.

The `ONE_D_TO_ONE_ENGINE` is a deterministic 16-state VM where each dimension maps 1:1 to exactly one system. No hidden dimensions. No branching abstraction. State is always length 16.

### Opcodes

| Opcode | Hex | Description |
|--------|-----|-------------|
| SET | 0x01 | Set dimension value |
| ADD | 0x02 | Add to dimension |
| MUL | 0x03 | Multiply dimension |
| CLAMP | 0x04 | Clamp to [0,1] |
| PULL | 0x05 | Pull value from dimension |
| PUSH | 0x06 | Push value to dimension |
| SWAP | 0x07 | Swap two dimensions |
| STEP | 0x08 | Run one interaction tick |
| FAIL | 0x09 | Apply damage/failure |
| HEAL | 0x0A | Apply healing |
| SERIALIZE | 0x0B | Output state snapshot |
| JMP | 0x0C | Unconditional jump |
| JZ | 0x0D | Jump if zero |
| JNZ | 0x0E | Jump if not zero |
| HALT | 0x0F | Stop execution |
| CMP_LT | 0x10 | Compare less-than |
| CMP_GT | 0x11 | Compare greater-than |

### Files in MEKHANE/

| File | Contents |
|------|---------|
| `ONE_D_TO_ONE_ENGINE.js` | Core JS engine (state, ops, interaction matrix) |
| `ONE_D_TO_ONE_ENGINE.spec.json` | Canonical spec (16 dimensions, frozen) |
| `ONE_D_TO_ONE_ENGINE.container.json` | Canonical container definition |
| `ONE_D_TO_ONE_ENGINE.control_flow.js` | JMP/JZ/JNZ/HALT/CMP extensions |
| `ONE_D_TO_ONE_ENGINE.primitives.js` | First three primitive operations |
| `ONE_D_TO_ONE_ENGINE.trace_bytecode.js` | Trace + bytecode layer |
| `validator.py` | Python validator (352 lines, interaction matrix, opcode executor) |
| `*.sample_program.json` | Example programs in canonical format |
| `*.sample_trace.json` | Execution traces |
| `*.sample_bytecode.json` | Compiled bytecode |

### Running the validator

```bash
python MEKHANE/validator.py MEKHANE/ONE_D_TO_ONE_ENGINE.container.json
```

### Sample bytecode

```
SET Root0 → 0x02 (198 = 0.776)
ADD Entropy → 0x01 (24 = 0.094)
PULL Root0 → swap → PUSH Entropy
STEP → HEAL Root0 → SERIALIZE
Hex: 010e02c601080118050e07005006080d0032080a0e0b
```

---

## Related

| Repo | Connection |
|------|-----------|
| [stoicheion](https://github.com/DavidWise01/stoicheion) | The 5×5×5 axiom lattice — PHYSIS uses the 22+22 axioms for flay scoring |
| [tripod](https://github.com/DavidWise01/tripod) | The governance pipeline — PHYSIS visualizes the world the pipeline governs |
| [triados](https://github.com/DavidWise01/triados) | Triadic lattice — PHYSIS is the visual expression of positive/gap/shadow |

---

*TriPod LLC // Anchor × Bubble × Gravity Well // World = Family*
