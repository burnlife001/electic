# Intent-Driven PCB Automation Design System — Product Requirements Document (PRD)

| Field | Content |
| --- | --- |
| Document Version | v1.5 (freeze candidate — schemas/CLI/file formats split into a versioned spec, see §8 M0) |
| Target Platform | KiCad ecosystem (open format, scriptable, Freerouting as fallback router) |
| Target Users | Hardware engineers / Independent developers |
| Delivery Standard | **0 errors / 0 warnings against declared constraints, within the declared verification scope — or no delivery at all** |

---

## 0. Motivation

A PCB carries far more design intent than its netlist can express: which capacitor decouples which pin, where the connector must sit for the enclosure, how small the buck converter's hot loop must be, which regions are keepouts, how much current each rail draws and how much drop it tolerates. Almost none of this survives netlist export — what reaches layout tools is connectivity plus geometry. Any AI acting on a netlist alone therefore starts blind: it can only guess, and guessing at geometry is exactly where current AI EDA agents stall, burn token budgets, and produce boards no human can audit.

Observed on a 4-layer MCU board with an existing AI EDA agent (e.g., JLCPCB's easyeda-agent), failures fall into distinct intent categories:

- **Service intent** — decoupling caps land centimeters from the power pins they serve; the netlist contains no "this cap serves this pin" information, so the agent cannot know better;
- **Topology intent** — a buck converter's switch-node loop is laid out large and loose; DRC passes, but the layout violates the datasheet's reference geometry the engineer was following by hand;
- **Electrical intent** — routing passes DRC on some nets while violating obvious current-loop rules on others; no check relates trace geometry to the rail's current and drop budget;
- **Spatial/mechanical intent** — connectors end up anywhere; keepout and height constraints exist only in the engineer's head;
- **Auditability** — there is no machine-checkable statement of what was optimized or verified; the only acceptance test is a human eyeballing the result.

The approach specified here: placement and routing are solved deterministically by the EDA engine against explicitly declared intent; the external AI does only **rule translation** and **fine-tuning support**, never geometry.

## 1. Background and Problem Definition

Existing AI routing tools (Quilter, Flux Auto-Layout, etc.) only receive the netlist + board outline, while the design intent (which part is the decoupling cap, which is the impedance-matching resistor, how the power loop should be routed) is already lost by the time the netlist is exported. They can only "guess" at the geometric level.

The core thesis of this system:

- **Design intent is explicitly declared as structured properties at the schematic stage** and carried through the netlist to the PCB side;
- **The AI's responsibility is to help humans translate intent into engine-executable rules and constraints** (the compiler frontend);
- **The PCB engine's responsibility is deterministic solving**: covering all rules and constraints, and outputting a deliverable (the compiler backend);
- AI output can be wrong, but errors must surface at the **machine-checkable layer** (properties/constraints) — never hidden inside geometric results.

One-sentence axiom:

> **The AI is the compiler frontend, the engine is the backend, and intent.json is the instruction set.**

---

## 2. Design Principles

| # | Principle | Description |
| --- | --- | --- |
| P1 | Intent Forward | All PCB-related intent (belonging, distance, anchoring, power draw, voltage drop limits) is declared in schematic properties |
| P2 | No Silent Warnings | All checks (ERC/DRC/PDN/property completeness) are strictly pass/fail. The only escape is a **signed waiver** (§4.6): declared, scoped to an allowlisted rule, bound to the violation's fingerprint, and recorded in the certificate. Without waivers users disable checks; with them every exception is auditable |
| P3 | Zero-Guess Engine | Engine inputs are limited to board outline + stackup + intent.json + rule library (incl. fab capability rules) + trust.lock; no "intelligent" guessing |
| P4 | Reproducible | Same input must yield the same output; solver randomness is locked via a fixed seed; output files contain deterministic UUIDs and no wall-clock timestamps (§9); cost data in patches uses pinned price snapshots (§4.2) |
| P5 | Authorized Degradation | On conflict, degrade along the predeclared chain. The chain must end in a **preflight-qualified terminal action** (footprint swap / layer increase / template variant): preflight checks the sound bounds it can prove (escape, area under the new footprint, fab limits) before the chain is accepted — bounds are not sufficiency proofs, so exit 2 remains possible even at the tail. Schematic-affecting actions require human approval via a two-phase patch flow with back-annotation (§4.2). Authorization boundaries are predefined by the designer; the engine never exceeds them |
| P6 | File-Level Verification | Before delivery, **re-parse the output files** and run full verification — never trust in-memory state. Verification code is independent of solver code (§7.5) |
| P7 | Machine-Readable | All commands emit JSON to stdout only; diagnostics go to stderr; directly drivable by agents (e.g., Claude Code) |
| P8 | No Self-Asserted Trust | Review status, waiver signatures, and patch approvals are anchored in **trust.lock**, which is **detached-signed by a human key whose private half is protected against the agent's OS-user access** (hardware token / passphrase / CI-held, §4.7). An agent that can edit project files and user config still cannot produce a signature without the human's participation |

---

## 3. System Architecture

```text
datasheet ──┐
human req ──┼─→ [AI Translation Layer] → intent.json + patterns/*.yaml ──→ [PCB Engine] ──→ 0/0 PCB delivery
schematic ─┘         ↑                                            │
                      └────── infeasibility.json + suggested_patch ←──┘
```

### 3.1 AI Translation Layer Responsibilities (Uncertainty Container)

- Read datasheet layout guidelines (text + images) → formalize into pattern templates; **every template carries provenance (datasheet reference, reviewer, version) and is not trusted by the engine until its content hash is entered into trust.lock by a human** (§4.3, §4.7);
- Parse schematic structure → infer component roles (e.g., small-value cap connected between a power pin and GND → `decoupling`) → pre-fill properties, **human only confirms, does not fill in**. Role-inference precision/recall is measured on labeled schematics (§9), and declared roles are cross-checked against network topology at ERC (§4.1) so rubber-stamping is caught;
- Natural-language requirements → structured constraints ("button near the right edge for thumb access" → `anchor: edge:right,40mm`);
- Receive infeasibility.json → explain the blocker to humans along with the machine-applicable `suggested_patch` and its cost (BOM / layers / area).

Constraint: there must be a "human confirmation" gate between AI and humans, and a schema-validation gate between AI and the engine. The AI **does not participate in any geometric decisions**.

### 3.2 Engine Layer Responsibilities (Deterministic Container)

- Input: board outline + stackup/keepout/height inputs + intent.json + rule library (patterns/*.yaml design-pattern templates + rules/*.yaml board-type rule packs + rules/fab_*.yaml fab capability rules; see 4.3.1/4.3.2) + trust.lock (§4.7);
- Output: a complete 0/0 PCB, or a non-delivery exit (§5: infeasible, awaiting approval, or tool failure; an explicitly-marked debug artifact may be emitted, §5.1);
- Independently auditable and testable: build a quantitative quality bar from a known-answer test set (hand-placed boards → reverse-engineer constraints → verify the engine can reproduce them) without depending on any AI behavior.

---

## 4. Data Specification

### 4.1 Schematic Property Conventions (KiCad symbol custom fields, `pcb.` prefix)

Properties split into two classes. **Declared** properties must be present (ERC errors if missing). **Defaulted** properties may be omitted; the engine fills them from the role template and records the applied default in the certificate.

| Field | Example | Class | Description |
| --- | --- | --- | --- |
| `pcb.role` | `decoupling` | Declared (all components) | Role: decoupling / bulk / termination / filter / connector / anchor / inductor / generic. AI pre-fills; human confirms |
| `pcb.belongs_to` | `U1.VDD[*]` | Declared for slaves; N/A for host/anchor | Owner expression (§4.2 owner types): owner pin, pin group, or net |
| `pcb.host` | `true` | Defaulted (`false`) | Host marker: auto-flagged when placing MCU/LDO/DC-DC/connector (preset in library symbols or inferred by category) |
| `pcb.max_dist` | `2mm` | Defaulted from role template | Max distance to the owner; defaults: decoupling 2mm, generic 3mm |
| `pcb.side` | `top` | Defaulted (`either`) | top / bottom / either |
| `pcb.pattern` | `buck_v2` | Declared when used | Referenced design-pattern template; set via right-click on a selection (written back only after validation passes) |
| `pcb.anchor` | `edge:left,12mm` | Declared for anchors | Board edge + offset; for connectors/buttons/mounting holes |
| `pcb.current_draw` | `{max: "120mA", typ: "60mA"}` | Declared for power-drawing pins | PDN current sink. `max` = worst-case sustained current, used for the IR-drop pass/fail check; `typ` = average, used for current-density/thermal estimates. Both are explicit; no ambiguity |
| `pcb.max_drop` | `50mV` | Declared for power nets | Max allowable voltage drop for that net |

**Sidecar alternative**: because bulk-editing custom symbol fields in KiCad is painful, all `pcb.*` properties may alternatively live in a sidecar file `<project>.pcbprops.yaml` keyed by symbol UUID + sheet path (§4.2 identity). **A property present in both the symbol fields and the sidecar with different values is an ERC error** (P2: no silent resolution); identical values are fine. The certificate records which source supplied each property.

**ERC-mandated items**: missing declared property → error; target of `belongs_to` does not exist → error; no degrade chain declared → error; `pcb.pattern` references a nonexistent template → error; pattern instance members do not satisfy the template's member conditions (role/network topology) → error; **declared role contradicts network topology** (e.g., a cap declared `decoupling` that is not wired between a power net and GND) → error; **member-level geometry actions declared on a rigid-pattern member** → error (§4.3).

**No network-consistency ERC for `belongs_to`**: `belongs_to` expresses a **physical service relationship** (distance constraint to the target), not an electrical one (see axiom in 4.1.1). Network matching only serves as a helper check during the **input interaction** step and is not part of ERC. After editing wires in the schematic, re-run the belonging-validation tool to avoid stale references.

**Property Input Interaction**:

- **Batch assign by selection**: drag-select an area → right-click "Set Belonging" → specify host → tool checks network match per component (mismatches listed for human adjudication) → batch write back `belongs_to`;
- **Assign design pattern by selection**: drag-select an area → right-click "Set as Design Pattern" → choose a template → tool verifies the selected set satisfies the template's member conditions (role composition, network topology); **only if validation passes is `pcb.pattern` written back** — otherwise missing/extra components are listed and the write is refused.

### 4.1.1 Host Components and Auto-Belonging

**Host**: the target of a belonging relationship. Library symbols preset `pcb.host: true` (or it is inferred by component category); the flag takes effect automatically when placing MCU/LDO/DC-DC/connector — no manual tagging needed.

**Core axiom: electrical connection ≠ physical service relationship.** `belongs_to` expresses a physical service relationship (must be close to function), not electrical connectivity.

**Auto-belonging trigger rules** (decided by pin electrical type when wiring in the schematic; the type is taken from symbol definitions, no manual annotation needed):

| Wiring Scenario | Auto-Belonging | Rationale |
| --- | --- | --- |
| Passive between host power pin (power_in/out) and GND/power rail | ✅ Belong to that host pin group (role=decoupling/bulk) | Serves the transient current loop; physical distance is performance |
| Passive on host signal pin (input/output/bidir) | ❌ role=generic | Electrical connection carries no physical constraint |
| Series element in a power path (ferrite bead, sense resistor, π-filter stage) | ✅ Belong to the downstream powered host (role=filter/bulk as applicable) | The element serves the rail it feeds; placement follows the power flow |
| Voltage-divider midpoint → MCU ADC | ❌ No placement owner (generic) | See ruling below |
| Pull-up / termination resistor | Semi-auto: AI suggests belonging at the receiver, human confirms | Only the receiver side is meaningful, but a human must sign off |

**Voltage-divider ruling**: a divider midpoint connected to an MCU ADC has **no placement owner by inference** — it serves the measured node, not the MCU. This is a placement-ownership ruling only, **not** a claim that the node is layout-insensitive: high-impedance nodes pick up coupled noise, and ADC dividers carry source-impedance limits. Where layout matters, a template or explicit property imposes keepout / short-trace rules on the node (e.g., a buck converter's FB divider, which must sit at the FB pin — declared by the buck template, never inferred).

**Exception channel**: crystals, reset circuits, and other "signal pin but must be close" cases bypass inference and are declared explicitly by an MCU pattern template — **attached** to the external MCU's pins via `attach` (§4.3), so the MCU itself is not a pattern member and the board does not become rigid. Inference rules stay sharp and simple; exceptions are the template's job.

### 4.2 intent.json (Core Intermediate Format — produced by `emit`; consumed by `place`, `pdn`)

```json
{
  "version": "0.4",
  "identity_note": "components are keyed by KiCad symbol UUID + hierarchical sheet path; refdes is display-only and may change on re-annotation",
  "anchors": [
    {"uuid": "a1b2-…", "sheet": "/power", "ref": "J1", "type": "connector",
     "position": {"edge": "left", "offset": "12mm", "rotation": 90},
     "locked": true}
  ],
  "mechanical": [
    {"pcb_uuid": "mh1-…", "kind": "mounting_hole"},
    {"pcb_uuid": "fid1-…", "kind": "fiducial"}
  ],
  "groups": [
    {
      "owner": {"uuid": "u1-…", "ref": "U1", "pins": ["VDD"], "net": "VDD",
                "coverage": "per_pin"},
      "members": [
        {"uuid": "c12-…", "ref": "C12", "role": "decoupling", "fp": "C_0402",
         "constraints": {"max_dist": "2mm", "side": "top", "same_layer": true},
         "degrade": ["relax_dist:4mm", "flip_side", "merge_caps"]}
      ]
    },
    {
      "owner": {"net": "VDD"},
      "members": [
        {"uuid": "c20-…", "ref": "C20", "role": "bulk",
         "constraints": {"region": "near:power_entry"}}
      ]
    }
  ],
  "patterns": [
    {"name": "buck_v2", "template_version": "1.3.0",
     "members": ["u2-…", "l1-…", "c3-…"], "rigid": true},
    {"name": "mcu_xtal", "template_version": "1.0.0",
     "attach": {"owner": "u1-…", "pins": ["XTAL_IN", "XTAL_OUT"]},
     "members": ["y1-…", "c30-…", "c31-…"], "rigid": true}
  ],
  "pdn": {
    "nets": [
      {"name": "VDD", "source": {"uuid": "u2-…", "pin": "3"},
       "max_drop": "50mV",
       "sinks": [{"uuid": "u1-…", "pin": "3", "current": {"max": "120mA", "typ": "60mA"}}]}
    ]
  },
  "escalation": {
    "allowed": [
      {"action": "relax_dist", "step": "+1mm", "max": "8mm"},
      "flip_side", "merge_caps",
      {"action": "widen_trace", "step": "+0.1mm", "max": "1.0mm"},
      {"action": "via_parallel", "max_count": 4},
      "local_pour",
      {"action": "footprint_swap", "from": "C_0402", "to": "C_0201"},
      {"action": "add_layers", "from": 2, "to": 4}
    ],
    "forbidden": ["board_resize", "anchor_move"]
  }
}
```

**Identity and addressing**:

- Components are keyed by **symbol UUID + hierarchical sheet path** (stable across re-annotation and repeated sheets); `ref` (C12, U1) is carried as a display field only;
- On the PCB side, each KiCad footprint stores its schematic **`path` field (sheetpath + symbol UUID)** — intent↔footprint matching uses that field, never the refdes. This is also what makes `pcbflow verify` work on hand-edited boards (§7.5);
- **Footprints without a schematic path** (mounting holes, fiducials, logos — typically added directly on the PCB) must be declared in the intent's `mechanical` list, keyed by their on-PCB UUID. An unmatched footprint in either direction is a verification **error**, never silently skipped (§7.5); keepout, height, and DRC checks apply to them like everything else;
- **Owner types**: `{"uuid", "pin"}` a single owner pin; `{"uuid", "pins": ["VDD"], "coverage": …}` a pin group — all pins of that name on the component; `{"net"}` a net-level owner — bulk caps serve a rail, not a pin;
- **Pin-group coverage**: `per_pin` (default for decoupling) — *every* pin of the group must be served by ≥1 member within `max_dist` (an MCU with VDD pins on several sides cannot have all caps cluster at one pin while others go unserved); `shared` — members attach to the nearest pin of the group.

**Unified action vocabulary** (one namespace, used by both per-component `degrade` and global `escalation`):

| Action | Scope | Effect | Parameters |
| --- | --- | --- | --- |
| `relax_dist` | placement | Increase a member's `max_dist` | `step`, `max` (e.g., +1mm up to 8mm) |
| `flip_side` | placement | Move a member to the opposite side | — (forbidden on rigid-pattern members) |
| `merge_caps` | placement | Merge slave caps per template merge rules | — (forbidden on rigid-pattern members) |
| `footprint_swap` | placement, **schematic-affecting** | Swap footprint; changes BOM/assembly cost | `from`, `to` (forbidden on rigid members — use template variant, §4.3) |
| `add_layers` | placement, **schematic-affecting** | Change stackup; changes fab cost; swaps the fab pack (§4.3.2) | `from`, `to` |
| `template_variant` | placement, **schematic-affecting** if footprints change | Swap a rigid instance to another reviewed variant of the same template | `to` (e.g., `buck_v2@0201`) |
| `widen_trace` | routing | Step up trace width on the bottleneck segment | `step`, `max` |
| `via_parallel` | routing | Parallel the bottleneck vias | `max_count` |
| `local_pour` | routing | Local copper pour for current sharing | — |

Degradation and authorization semantics:

- `degrade`: per-component concession order, expressed in the same action vocabulary; parameters are explicit (`relax_dist:4mm`), so there is no overlap ambiguity. **Every degradation is recorded in the report** (never silent);
- **Precedence**: on conflict, the member's own `degrade` chain is walked first; when exhausted, placement-level `escalation.allowed` actions are consumed in order; routing-level actions are consumed by post-route repair (§7.4). Explicit per-component declarations override template defaults, which override role defaults — the same precedence direction as routing rules (§4.3.1);
- **Terminal action**: every chain must end in a terminal action (`footprint_swap` / `add_layers` / `template_variant`). The terminal action is **preflight-qualified**: preflight checks the sound bounds it can prove (space for the new footprint at the degraded distances; routing escape at the new layer count under the new fab pack) and rejects unqualified chains — bounds are not sufficiency proofs, so **exit 2 remains possible even at the tail** (§7.1);
- **Schematic-affecting actions — two-phase patch flow**:
  1. The engine emits a machine-applicable `patch.json` (as `suggested_patch` in infeasibility.json, `kind: approval_pending`) and exits 4;
  2. A human reviews and approves: `pcbflow build --approve patch.json`;
  3. Approval applies the patch — footprint/property changes are **back-annotated into the schematic** (the schematic stays the single source of truth for components); stackup changes are applied to `stackup.yaml` + board setup (the stackup does not live in the schematic, and is never back-annotated there);
  4. Because back-annotation changes the schematic hash, `emit` **re-runs automatically** before the build resumes;
- **Patch binding**: `patch.json` records the `input_hashes` it was generated against; `--approve` **refuses a stale patch** whose hashes no longer match the current inputs (re-run `build` to regenerate);
- **Patch validation** for `footprint_swap`: electrical equivalence (rated voltage, DC-bias derating, tolerance) and assembly-tier compatibility (e.g., at JLCPCB, 0402 is the largest package on the economic assembly tier; 0201 requires the standard tier). Cost figures in a patch come from a **pinned price snapshot** (`price_snapshot: {source, date}`) recorded in the patch — `build` stays reproducible;
- **Applied patches are recorded** in the certificate (`patches_applied`: patch hash, approver, signature ref) — anchored like waivers (§4.6);
- Routing-level actions only re-route affected nets and never disturb existing placement.

### 4.3 Template Library — patterns/*.yaml

```yaml
name: decoupling_0402
version: "1.0.0"
provenance:
  source: "datasheet:MCU-X §7.2 layout guidelines"
  reviewer: "yg"
  reviewed: "2026-10-01"
match: {role: decoupling}
rules:
  - {type: max_dist, value: "2mm"}
  - {type: same_layer_as_owner, value: true}
  - {type: via_to_gnd, value: "within 1mm"}
```

**Rigid pattern layout**: a `rigid: true` template additionally carries a **reference layout** — the most valuable part of the library. Layout semantics are fully determined:

- **Origin — two forms**:
  - **Internal host**: the template's own `role: host` member's footprint origin (exactly one per such template) — for self-contained blocks like a buck converter;
  - **Attach-to-pin**: `attach: {owner, pins}` — the pattern anchors to the **pin-group centroid of an external component** (e.g., the MCU's XTAL pins for a crystal template). The external owner is **not** a pattern member, so attaching a crystal/reset pattern to an MCU does not make the whole board rigid;
- **Coordinates**: member positions relative to the origin; rotations relative to the anchor's rotation, CCW-positive viewed from the top;
- **Layer and flip**: each member's `layer` is `same` or `opposite` **relative to the anchor member's layer** (never an absolute layer name). Placing the rigid body on the opposite side **mirrors all coordinates across the anchor's local Y axis** (matching KiCad's Flip behavior) and negates rotation signs accordingly;
- **Member matching**: `match` selects a member by `role` (the same role enum as §4.1 — no separate selector vocabulary).

```yaml
name: buck_v2
version: "1.3.0"
provenance: {source: "datasheet:TPSxxx §11", reviewer: "yg", reviewed: "2026-09-12"}
rigid: true
variants: [buck_v2@0402, buck_v2@0201]   # reviewed variants, degradable via template_variant
layout:                       # relative to the host member's origin; layers relative to the host's layer
  - {match: {role: host},      rel: [0, 0],           rot: 0,  layer: same}
  - {match: {role: inductor},  rel: [3.2mm, 0],       rot: 90, layer: same}
  - {match: {role: decoupling}, rel: [-2.1mm, 1.1mm], rot: 0,  layer: same}
rules:
  - {type: sw_node_copper, value: minimize}
  - {type: fb_trace, value: "short, kelvin to FB pin"}
```

**Rigid members and degradation**: a rigid body's internal geometry and footprints are fixed by the template, so member-level geometry actions (`flip_side`, `merge_caps`, `footprint_swap`) are **forbidden on rigid-pattern members** — ERC errors if declared there (§4.1). Degradation of a rigid instance happens at template granularity: `template_variant` swaps the whole instance to another **reviewed** variant (e.g., a 0201 layout), schematic-affecting if footprints change.

**Trust**: datasheet-derived templates come from AI-read, untrusted input. The engine only trusts a template whose **content hash is present in a validly-signed trust.lock** (§4.7) with a matching name + version; intent.json pins `template_version`, and `emit` verifies the hash at ingestion. A `reviewed` string inside the YAML is documentary only — never the trust anchor.

Templates can inherit (e.g., `buck_v2` inherits `decoupling_0402` and appends SW-node copper minimization and feedback trace rules). Template rules also serve as the **source of defaults**: properties not explicitly declared on a component take the role-template's default; explicit declarations override template defaults.

### 4.3.1 Design Rule Sources (for Routing / DRC)

The design rules used by the router and DRC come from explicit inputs; the engine does not guess:

1. **KiCad project default rules**: netclass clearance / trace width / via specs, used as the global baseline;
2. **Board-type rule packs** (`rules/*.yaml` — a core asset accumulated by the project): rule sets codified by product form factor — power boards, motor boards, audio boards, wireless-charging boards, etc. They can apply to the **whole board or a specified circuit module** (pattern instance);
3. **Fab capability rules** (`rules/fab_*.yaml`, §4.3.2): hard manufacturability limits of the target fab.

Rule-pack fragment example:

```yaml
name: power_board
apply_to: {scope: board}            # board-wide, or {scope: pattern, name: buck_v2} module-level
rules:
  - {type: min_width, nets: "VBAT,VDD", value: "0.5mm"}
  - {type: min_clearance, nets: "SW", value: "0.3mm"}
  - {type: pour_required, nets: "VBAT", value: true}
```

Precedence (high overrides low): **per-component explicit declaration** (e.g., min trace width reverse-derived from `max_drop`) > **module-level rule pack** > **board-level rule pack** > **KiCad default**. The same precedence direction applies to **placement defaults** (explicit property > role template > role default). All rule arbitration is recorded in the certificate.

### 4.3.2 Fabrication Capability Rules and Board Physical Inputs

**Fab capability rules** (`rules/fab_*.yaml`) codify the target manufacturer's hard limits. Published minimums vary with stackup class, layer (inner vs. outer), and copper weight, so each pack carries provenance, is **bound to a stackup class**, and expresses per-layer-class values.

Every limit is stored as a **`published` / `applied` pair**: `published` is the fab's official figure (with source URL and retrieval date); `applied` is what the engine enforces. The margin rule is explicit (`margin: conservative` → `applied = published + 0.02mm`, or a stated percentage; `margin: nominal` → `applied = published`), and the pack validator rejects any pack where `applied < published`:

```yaml
name: fab_jlcpcb_2layer
provenance:
  source_url: "https://jlcpcb.com/capabilities/pcb-capabilities"
  retrieved: "2026-10-15"
  margin: conservative          # applied = published + 0.02mm (fab DFM has rejected boards
                                # for spacing at the published minimum)
stackup_class: "1-2 layer"
layers:
  outer:
    copper_weight: "1oz"
    min_trace_width: {published: "0.127mm", applied: "0.15mm"}   # 5 mil for 1–2 layer;
    min_clearance:   {published: "0.127mm", applied: "0.15mm"}   # 3.5 mil → 4/6-layer only
  inner: null                        # no inner layers in this stackup class
rules:
  - {type: min_via_drill,      published: "0.3mm",   applied: "0.3mm"}   # 0.2mm multilayer
  - {type: min_via_diameter,   published: "0.5mm",   applied: "0.55mm"}  # 0.45mm multilayer
  - {type: min_via_to_via,     published: "0.254mm", applied: "0.28mm"}
  - {type: min_via_to_track,   published: "0.254mm", applied: "0.28mm"}
  - {type: min_hole_to_hole,   published: "0.5mm",   applied: "0.55mm"}
  - {type: min_trace_to_outline, published: "0.2mm", applied: "0.3mm"}
  - {type: max_board_thickness, published: "1.6mm",  applied: "1.6mm"}
```

Consistency rule: `min_via_diameter` must be ≥ `min_via_drill` + 2 × minimum annular ring — the pack validator rejects self-inconsistent packs at load time.

**`add_layers` swaps the fab pack**: `add_layers:2→4` re-binds the design from `fab_*_2layer` to `fab_*_4layer` as part of the patch, and preflight re-qualifies the whole design against the new pack (tighter minimums may invalidate existing rule-pack settings; looser via rules may not).

**Board physical inputs** (explicit engine inputs alongside the outline):

- **Stackup** (`stackup.yaml`): layer count, copper weight per layer, dielectric thicknesses, plane assignments (which layers carry which power/GND nets). PDN resistivity uses the declared copper weights and includes a temperature-derating factor for copper resistivity; via and current-density limits cite their source (fabricator datasheet / IPC-2152);
- **Keepouts**: named no-place/no-route regions with scope (components, copper, or both);
- **Height limits**: per-region max component height (enclosure constraints), checked against footprint 3D metadata where available.

### 4.4 infeasibility.json (Engine → AI → Human)

```json
{"kind": "approval_pending",
 "infeasible": "U1.VDD[*] decoupling group",
 "escalation_exhausted": ["relax_dist:4mm", "flip_side", "merge_caps"],
 "next_unlock": "footprint_swap:C_0402→C_0201",
 "suggested_patch": {
   "action": "footprint_swap",
   "targets": ["c12-…", "c14-…"],
   "from": "C_0402", "to": "C_0201",
   "equivalence_check": {"rated_voltage": "16V≥16V", "dc_bias_derating": "ok", "tolerance": "ok"},
   "assembly_tier": {"from": "economic", "to": "standard"},
   "cost": {"bom_delta": "+$0.02/pc", "layers_delta": 0, "area_freed": "3.1mm²",
            "price_snapshot": {"source": "jlcpcb-parts-2026-10", "date": "2026-10-01"}},
   "input_hashes": {"schematic": "sha256:…", "intent": "sha256:…"},
   "machine_applicable": true
 }}
```

`kind` distinguishes `approval_pending` (a patch awaits a human decision; exit 4) from `infeasible` (authorization genuinely exhausted; exit 2) — an agent can tell them apart without parsing prose. `suggested_patch` is structured and machine-applicable (with its cost and equivalence checks), so the AI-to-human loop does not depend on free-text explanation; approval runs through the two-phase flow (§4.2): `pcbflow build --approve patch.json`.

### 4.5 Verification Certificate — certificate.json (produced alongside the deliverable)

```json
{"artifact": "routed.kicad_pcb", "artifact_sha256": "sha256:…", "seed": 42,
 "tool_versions": {"kicad": "9.0.x", "freerouting": "2.x", "pcbflow": "0.4.0"},
 "input_hashes": {"schematic": "sha256:…", "intent": "sha256:…",
                  "patterns": "sha256:…", "rulepacks": "sha256:…",
                  "stackup": "sha256:…", "trust_lock": "sha256:…"},
 "verified": {
   "erc": {"errors": 0, "warnings": 0},
   "drc": {"errors": 0, "warnings": 0},
   "pdn": {"violations": 0, "max_drop_measured": "43mV", "limit": "50mV"},
   "constraints": "all satisfied (independent checker, §7.5)"
 },
 "reported": {
   "quality": {"total_wirelength_mm": 812.4, "via_count": 37,
               "decoupling_loop_area_mm2_max": 2.8, "congestion_peak": 0.61},
   "quality_measured": "post_route_on_final_artifact",
   "degraded": [{"ref": "C14", "action": "flip_side"}],
   "escalation_used": ["flip_side"]
 },
 "patches_applied": [{"patch_sha256": "sha256:…", "action": "footprint_swap",
                      "approver": "yg", "signature_ref": "trust.lock#approvals[0]"}],
 "waivers_applied": [{"id": "W-003", "rule": "silkscreen_overlap", "scope": "refs:J1,J2",
                      "trust_lock_entry": "sha256:…"}],
 "verification": "file_reparsed",
 "verification_scope": "dc_ir_and_rules_only"}
```

The certificate is split deliberately: **`verified`** holds pass/fail results; **`reported`** holds metrics and actions taken. Quality numbers are *reported*, never *verified* — nobody should read a small loop area as a proven electrical result (see the boundary statement below). `artifact_sha256` hashes the delivered file itself, so the tamper test (§9) detects any modification, not just modifications that also break DRC.

**What the certificate signature attests**: the tool-signed certificate attests *"this tool version ran on these input hashes and produced this output hash"* — integrity and provenance, **not** human approval. Human decisions are attested separately and individually: each entry in `patches_applied` and `waivers_applied` carries a human signature anchored in trust.lock (§4.7).

**Verification boundary statement**: the certificate proves that — placement satisfies every constraint in the intent, DRC is clean (0/0 modulo signed waivers), and the DC-level supply voltage drop meets spec. **The electrical purpose of decoupling/loop-style constraints (high-frequency transients, AC impedance) is outside the verification scope**; their effectiveness relies on the engineer-verified empirical rules in the template library, and counts as "trust the template" rather than "verified result" (AC verification is a long-term goal — see §10 Non-Goals). The `verification_scope` field in the certificate hard-codes this boundary.

### 4.6 Waiver Mechanism

The only sanctioned exception to warnings-as-errors:

- A waiver is a **declared, scoped, signed** entry in `waivers.yaml`: `{id, rule, scope (net/ref/region), justification, signed_by, date, fingerprint}`;
- **Allowlist**: only waivable rules may be waived. Initial allowlist: `silkscreen_overlap`, `silkscreen_clearance`, plus any rule-pack entry explicitly marked `waivable: true`. **`courtyard_overlap` is deliberately excluded** — an overlap can be a real physical collision. ERC property-completeness errors, PDN hard failures, clearance/width violations, and everything not on the list **cannot be waived**;
- **Binding — violation fingerprint**: each waiver binds to the **fingerprint of the specific violation** (rule + refs + geometry hash), not to a whole-input hash. Unrelated edits elsewhere do not invalidate it (so humans don't drift to weaker expiry dates); the moment the waived geometry changes, the fingerprint breaks and the stale waiver is a verification error. An optional `expires` date may be added on top, never instead;
- **Signature**: `signed_by` is anchored in trust.lock (§4.7), not self-asserted;
- Waivers are consumed at verification time: a waived violation does not block delivery, but every applied waiver is **recorded in the certificate** (`waivers_applied`);
- Test case: KiCad DRC silkscreen-overlap warnings — waive per-ref with justification instead of disabling the check.

### 4.7 trust.lock (Single Trust Anchor, Externally Signed)

One mechanism anchors all trust claims in the system (template review status, waiver signatures, patch approvals, certificate key identity): a **human-maintained hash lockfile** at the project root — **plus a detached signature over it**.

```yaml
templates:
  - {name: buck_v2, version: "1.3.0", sha256: "…", reviewer: "yg", reviewed: "2026-09-12"}
waivers:
  - {id: W-003, sha256: "…", signed_by: "yg"}
approvals:
  - {patch_sha256: "…", approver: "yg", date: "2026-10-18"}
signing:
  certificate_key: "ssh-ed25519 AAAA… (tool key, integrity only)"
```

**Threat model (stated explicitly)**: the assumed attacker is an agent (e.g., Claude Code) with **write access to the project directory and to the OS user's config files** — because such agents typically run as the OS user, an external public-key file like `~/.config/pcbflow/trusted_keys` is *reachable but not sufficient on its own*: the agent could append its own public key and re-sign the lockfile. The trust root therefore rests on the **human's private signing key being unusable without the human's participation**. Accepted arrangements, in descending order of strength:

1. **Hardware token** (e.g., FIDO2/PIV-backed key): signing requires physical touch — the agent cannot sign at all;
2. **Passphrase- or confirmation-gated key agent**: signing prompts the human;
3. **CI-held trust**: trust.lock is signed in CI on merge; the local copy is verified read-only against the CI public key, and local agents never hold a signing-capable key.

**Key rotation and revocation**: rotating the human key means adding the new public key to the verifier's trusted set and re-signing trust.lock; a compromised key is revoked with a dated revocation entry, and any lockfile or approval signed by it after the revocation date is invalid and must be re-signed under the new key. Revocation history lives next to the trusted-key set (outside the project).

Mechanics:

- The engine verifies the detached signature (`trust.lock.sig`) against the trusted-key set before reading anything in the file and refuses an unsigned or badly-signed lockfile;
- The AI may draft templates, waivers, and patches, but a draft's hash is not in a signed trust.lock until a human signs it — **self-assertion is impossible**;
- `emit` refuses templates whose (name, version, hash) triple is absent; verification refuses waivers likewise; `--approve` records the approval into `trust.lock` (requiring re-signature by the human key — the approval command is interactive for that reason);
- The certificate is signed with the tool key named in trust.lock, attesting integrity only (§4.5); the certificate records `input_hashes.trust_lock` so the exact trust state is part of the reproducible input set;
- Maintaining trust.lock via signed commits in version control is recommended (history + authorship for free), but the detached signature is the mechanism the engine checks.

---

## 5. CLI Specification

```text
pcbflow erc    demo.kicad_sch                                # property validation
pcbflow emit   demo.kicad_sch -o intent.json                 # extract design intent (incl. preflight feasibility check)
pcbflow place  demo.kicad_pcb --intent intent.json --patterns patterns/ -o placed.kicad_pcb
pcbflow route  placed.kicad_pcb --engine freerouting --rulepacks rules/ -o routed.kicad_pcb
pcbflow pdn    routed.kicad_pcb --intent intent.json --report pdn.json
pcbflow verify routed.kicad_pcb --intent intent.json         # standalone checker (works on human-edited boards)
pcbflow build  demo.kicad_pro --escalation escalation.yaml   # full auto closed-loop delivery
pcbflow build  --approve patch.json                          # phase 2: sign approval, apply patch, resume
```

**Output contract**: all commands emit JSON only to stdout; diagnostics go to stderr.

**Exit codes**:

| Code | Meaning |
| --- | --- |
| 0 | Pass (build scenario: a 0/0 deliverable + certificate has been produced) |
| 1 | Validation failure (ERC / preflight / DRC / PDN not passed) |
| 2 | Constraint infeasible (authorization chain exhausted or closed loop did not converge; infeasibility.json with `kind: infeasible`, no deliverable produced) |
| 3 | Tool / I/O failure (crash, unparseable input, external-tool failure) — lets agents distinguish "infeasible" from "crashed" |
| 4 | Awaiting patch approval (a schematic-affecting action is required; infeasibility.json with `kind: approval_pending` + machine-applicable patch) |

### 5.1 build Delivery Contract

The delivery guarantee has exactly one deliverable state; non-delivery exits carry distinct, machine-distinguishable meanings:

- **exit 0** → `deliver/` directory: `routed.kicad_pcb` + `certificate.json`. The certificate is based on re-parse verification of the output files;
- **exit 2** → `infeasibility.json` (`kind: infeasible`): blocker, exhausted authorizations. The human goes back to the schematic to edit properties or expand authorizations;
- **exit 4** → `infeasibility.json` (`kind: approval_pending`) + `patch.json`: a schematic-affecting action awaits a human decision. Approve via `build --approve` (re-signs trust.lock, applies the patch with back-annotation, resumes) or reject and edit the schematic instead;
- On any non-zero exit the engine **may** emit `debug/partial.kicad_pcb` — the furthest state reached — explicitly marked `_DEBUG_NOT_A_DELIVERABLE` in its metadata, written only under `debug/`, never under `deliver/`, and never certificate-signed. The guarantee stands: nothing partial ever lands in `deliver/`.

### 5.2 Closed-Loop Logic (Internal to `build`)

```text
erc → emit(+preflight) → place → route → pdn → full verification (re-parse files)
       ↑ infeasible → reject          │
       └────── violation → repair / degrade / consume authorization → local re-place + re-route ←┘
                              (constrained by termination conditions, see below)
```

**Route-failure → placement feedback**: when `route` fails on a region (unroutable nets, congestion above threshold), the failure is reported back to `place` as a congestion constraint on that region — placement may rearrange non-locked components there — before any routing-level authorization is consumed. Routing failures are not payable purely in authorizations. The feedback is **deterministic** (same routing failure → same congestion constraint), and **each feedback round counts as one loop iteration** toward the N/K convergence guard below — otherwise placement↔routing oscillation would escape the termination proof.

**Locked-component preservation**: across repair/replace iterations, components marked `locked` (anchors, and any component the human hand-placed and locked — including boards edited manually and re-run through the loop) are never moved.

**Termination conditions (exit the loop on any one of the following):**

1. Full verification 0/0 (modulo signed waivers) → exit 0, sign certificate;
2. Authorization chain exhausted, or the next action falls in `forbidden` → exit 2, output `infeasibility.json` (`kind: infeasible`);
3. The next action is schematic-affecting → exit 4, output `infeasibility.json` (`kind: approval_pending`) + `patch.json`;
4. **Convergence criterion**: a single stage has a max of N iterations (default 20, configurable, route→place feedback rounds included); K consecutive iterations (default 3) without any drop in total violations → declare non-convergence, exit 2, and the blocker in `infeasibility.json` is the remaining violations.

Every round of action (weight adjustment / degradation / routing-level repair / authorization consumption) is recorded in the certificate so the closed loop is fully auditable.

---

## 6. Python API (CLI Is a Thin Wrapper)

```python
from pcbflow import Schematic, Board, Intent, Placer, PdnAnalyzer

sch = Schematic("demo.kicad_sch")
erc = sch.check_pcb_attrs()          # ERC: returns violations; reject if not ok
assert erc.ok, erc.report()

intent = sch.emit_intent()           # → Intent; includes preflight feasibility check
board = Board("demo.kicad_pcb")

result = Placer(intent, patterns="patterns/").solve(board)
# PlacementResult(placed, degraded=[...], failed=[], quality={...})
board.save("placed.kicad_pcb")

pdn = PdnAnalyzer(board, intent).run()
# pdn.drops / pdn.violations / pdn.suggest()
```

File parsing uses an existing, maintained KiCad-format library where one covers the target KiCad version (rather than a hand-written parser); DRC/ERC use `kicad-cli` as the checker (§7.3). Format/API differences are pinned to a declared KiCad version, recorded in the certificate.

---

## 7. Engine Internal Design Highlights

### 7.1 Preflight (`emit` Stage — Static Feasibility Check)

Preflight rejects carry one of three `kind` labels, and only the first claims soundness:

**`kind: proven` — sound rejects (provably infeasible; no false rejects by construction):**

- **Escape feasibility**: whether BGA/QFN pins have an escape path under the current layer count + trace-width rules. The check uses an **optimistic relaxation** of the real problem (ignores other components' congestion, assumes ideal via placement) — failing the *optimistic* relaxation proves no escape exists, which is what makes the reject sound;
- **PDN worst case**: estimate along the theoretical shortest path; if even the theoretical optimum exceeds `max_drop`, reject directly;
- **Fab capability check**: every net's required width/clearance/via specs are within the bound `rules/fab_*.yaml` `applied` limits;
- **Authorization chain qualification**: every degrade chain must terminate in a **preflight-qualified terminal action** — checked against the sound bounds above (space for the swapped footprint at the degraded distances; routing escape at the increased layer count under the new fab pack). A chain whose tail fails qualification is rejected here, not discovered at runtime. Qualification is a bound check, not a sufficiency proof — exit 2 remains possible even at the tail.

**`kind: policy` — deterministic policy rejects (neither provable infeasibility nor heuristic; the design is outside what this system accepts):**

- **Scope-envelope enforcement**: part count, layer count, minimum pitch outside the §12 envelope;
- **Rule coverage check**: nets not covered by the rule packs + KiCad defaults (requires added rules or a signed waiver per §4.6).

Policy rejects are exact (no false-reject rate to track), but they say "out of scope," not "infeasible" — the reason string says which.

**`kind: heuristic` — tunable heuristics (may false-reject — tracked and tuned):**

- **Area budget**: Σ (component footprint + min spacing + group slave area) ≤ usable board area × 0.7;
- **Congestion estimates** (when available).

The **false-reject rate** (feasible boards turned away, e.g., by the 0.7 factor) is tracked as a first-class metric against heuristics only (§9); the factor is tunable.

Preflight fails → reject at the schematic stage, output a machine-readable reason (which constraint, by how much, `kind: proven|policy|heuristic`), **do not enter solving**.

### 7.2 `place` (Placement Solver)

Decision order (a hard-constraint-priority solver, not uninformed annealing):

1. Anchor components (connectors / buttons / mounting holes) — locked by `anchor` properties, highest priority;
2. Core ICs + slave groups (decoupling caps snap to within the owner's distance constraint via `belongs_to`, honoring pin-group `coverage`, treated together with the owner);
3. Pattern instances placed as rigid bodies per their template's reference layout and origin form (internal host or attach-to-pin, §4.3);
4. Generic components fill in by ratsnest clustering;
5. On resource contention (insufficient space), degrade along the degrade chain; once exhausted, consume placement-level escalation authorization; once that is exhausted too → exit 2 (or exit 4 if the next action is schematic-affecting).

**Quality metrics** (constraint satisfaction is the floor, not the goal): the solver reports total wirelength, max decoupling loop area, via count estimate, and a congestion estimate per region; these are recorded in the certificate's `reported` block and tracked against the gold-standard boards (§8 M3, §9). Route-failure feedback from `route` re-enters placement as regional congestion constraints (§5.2).

Randomness: fixed seed (recorded in the certificate).

### 7.3 `route`

M1 uses an external Freerouting (export DSN → re-import after routing); later versions may go in-house (maze + rip-up-and-retry + negotiator). Routing rules come from the board-type rule pack + KiCad defaults (see 4.3.1), translated in lockstep when exporting DSN.

**DRC/ERC execution**: post-route DRC and ERC run through **`kicad-cli`** — the same checker the designer's own KiCad flow uses (fabs run their own DFM on top; this system does not claim to replace that). Two consequences:

- The engine **generates the KiCad board setup and custom rules** (clearances, widths, via specs) from the fab pack + rule packs through a **code path independent of the DSN translation** — otherwise DRC would only be checking the router's own assumptions against themselves;
- KiCad DRC does **not** check return paths; what this system verifies post-route is: clearance/width/via compliance (kicad-cli DRC), per-net connectivity, and the rule-pack-specific checks implemented in this engine (pour presence, keepout compliance, module-level rules). Return-path quality is covered only indirectly, through the template library's empirical rules, and is part of the §4.5 verification-boundary statement.

### 7.4 `pdn` (DC IR-Drop Inference)

1. **Copper discretization**: traces are segmented as `R = ρ·L/(W·t)`, with `t` from the declared stackup copper weight and `ρ` temperature-derated; pour polygons are meshed into sheet-resistance cells; via resistance/current limits are taken from a cited source (fabricator datasheet / IPC-2152), parallel for multiple vias;
2. **Current sources / sinks**: power entry (connector / LDO output) is the source; each powered pin is a sink per `pcb.current_draw.max` (worst case) for the pass/fail drop check, and `.typ` for current-density/thermal estimates;
3. **Solve**: MNA nodal analysis (linear system, hundreds of nodes, seconds);
4. **Output**: per-pin drop, per-segment current density, via current; compared to `max_drop`;
5. **Violation repair**: consume **routing-level actions** along the authorization chain — `widen_trace` (stepped, with max width) → `via_parallel` (up to `max_count`) → `local_pour`; each step only re-routes the affected nets; authorization exhausted → exit 2;
6. **Accuracy validation**: M2 cross-checks the solver against an **independent FEM solve of the same copper geometry** (not hand calculation — hand calc shares the same modeling errors), targeting <20% deviation.

V1 scope: **only DC IR drop + via current density**. AC impedance / plane cavity resonance are out of scope (approximate models have too much error; deferred to the long-term roadmap).

### 7.5 Verification

Before delivery, **re-parse** the output `.kicad_pcb` and run full verification:

- **Matching**: footprints match the intent via their KiCad **`path` field** (sheetpath + symbol UUID — robust to re-annotation and human edits). Footprints without a schematic path must appear in the intent's `mechanical` list; **an unmatched footprint in either direction is an error**, never skipped;
- **Constraint check**: placement constraints (`max_dist`, `side`, coverage, rigid-body integrity, anchors, keepouts, height) are verified by an **independent constraint checker that shares no geometry code with the placer** — the same independence already required between DSN translation and DRC (§7.3). Mutation tests keep it honest (§9);
- **ERC + DRC + PDN**: via `kicad-cli` and the PDN solver (re-run on the final geometry);
- Only when everything is 0/0 (modulo signed waivers) is the certificate signed and `deliver/` produced.

`pcbflow verify` exposes this same check standalone, so human-edited boards can be validated against an intent.json at any time — useful as a constraint checker for hand-designed boards long before `place`/`route` mature.

---

## 8. Milestones

| Milestone | Content | Acceptance Criteria |
| --- | --- | --- |
| M0 | Freeze `intent.json` schema v0.4 + property conventions. **Schemas, CLI, and file formats are split into a versioned spec** (`spec/` directory: intent-json, patterns, rule packs, fab packs, certificate, trust.lock, CLI) so this PRD stays stable while formats evolve. **Before freezing**: hand-write intent.json for 2–3 real boards — one of them an MCU board with multi-sided VDD pins — to smoke-test the schema against reality | Spec documents + JSON Schema validators; the hand-written intent files validate and were actually writable by hand |
| M0.5 | **Freerouting spike** (de-risk the riskiest dependency first) — run **before M0 finalizes**, since findings can change the escalation schema | Written answers: (a) is routed output byte-reproducible under a fixed seed? (b) can it reroute only selected nets while respecting locked existing wiring (required by `widen_trace`/`via_parallel`/`local_pour`)? (c) what does the DSN/SES round trip lose (rules, pours, keepouts)? (d) how are existing pours handled? Findings feed back into §7.3 and the escalation design |
| M1 | `erc` + `emit` (via maintained KiCad-format library) | For 3 test projects: every missing declared property is caught; intent.json emitted from valid projects passes schema validation |
| M2 | `pdn` DC solver | On a known hand-routed board: voltage-drop calc deviates <20% from an **independent FEM solve of the same geometry**; bottleneck segments correctly identified |
| M3 | `place` minimum-viable version (priority solver + degrade) | On test set: 100% constraint satisfaction or correct exit 2/4; reproducible under a fixed seed; quality metrics reported and within the §12 bands of the gold-standard boards |
| M4 | `route` (Freerouting bridge) + `build` closed loop + certificate | End-to-end: test projects produce 0/0 deliverables with one command; infeasible projects correctly exit 2; approval-pending projects correctly exit 4 |

Rationale for development order: M0.5 front-loads the dependency with the most untested assumptions (Freerouting determinism, selective reroute, DSN/SES fidelity) and its findings can still reshape the schema before the freeze; the hand-written-intent exercise catches schema friction that no review can; M1 depends on no solver and is the fastest way to validate the data spec; solver implementations can be iterated and swapped once the interface is stable.

---

## 9. Test Strategy

- **Gold-standard test set**: several hand-designed, validated boards → reverse-engineer constraints → compare engine output to the hand version. Because constraints reverse-engineered from a board are satisfied by construction, the set is split: **calibration boards** (derive constraints/defaults) and **held-out boards** (evaluate). Prefer open-hardware designs with clean licenses. Track **quality metrics** (wirelength, loop area, via count, congestion) against the hand boards per the §12 bands — not only pass/fail. Corpus assembly is a tracked work item (Appendix A #8);
- **Mutation tests for the independent verifier**: perturb a gold board in ways that *keep DRC clean* — push a cap past `max_dist`, break pin-group `per_pin` coverage, violate a rigid body's internal geometry — and require the constraint checker to fail each one. A verifier that passes mutated boards is sharing too much logic with the placer;
- **Trust tests**: unsigned or modified trust.lock → engine refuses; lockfile signed by a key added only to the local user config (not the protected human key) → engine refuses under arrangements 1–3 (§4.7); template with forged `reviewed` string but no lockfile entry → `emit` refuses; stale patch (input hashes no longer matching) → `--approve` refuses;
- **AI pre-fill evaluation**: measure role-inference **precision and recall** on labeled schematics; ERC topology cross-checks (§4.1) catch rubber-stamped mis-declarations;
- **Adversarial cases**: deliberately manufacture resource contention (multiple caps fighting for space, multi-side VDD pin groups), dangling belonging, network mismatch, symbol/sidecar property conflicts, unbound mechanical footprints; verify ERC/preflight interception rate of 100%;
- **Closed-loop termination test**: construct infeasible inputs and oscillating route→place feedback cases; verify the loop always exits 2/4 within a finite number of rounds (no hang);
- **Reproducibility test**: same input + same seed → two runs produce byte-identical output files. This requires deterministic UUID generation and no wall-clock timestamps in emitted files; the certificate records tool versions and input hashes (including trust.lock) so "same input" is checkable;
- **Preflight false-reject tracking**: run preflight over feasible, previously-built boards; applies to **heuristic** rejects only (§7.1) — a `proven` reject false-rejecting anything is a bug, and a `policy` reject means exactly what it says;
- **Certificate credibility test**: tamper with the output file *without* breaking DRC (e.g., move a silkscreen reference) — verification must still detect it via `artifact_sha256`;
- Engine tests **do not depend on the AI translation layer at all**.

---

## 10. Boundaries and Non-Goals

| Non-Goal (not in v1) | Reason |
| --- | --- |
| Length-matching / impedance control for high-speed signals (DDR / USB3 / RF) | Requires AC simulation and topological-constraint systems; deferred to a later version |
| AC impedance / target-impedance verification | Approximate models have too much error and would mislead; decoupling-class constraint validity is backed by the template library's empirical rules (see 4.5 verification boundary) |
| Fully automatic schematic design | This system starts from schematic properties; it does not replace circuit design |
| Fab DFM replacement | `kicad-cli` DRC + fab packs approximate manufacturability; the fab's own DFM remains the final authority |
| Unrecorded warning-level output | Every exception is either an error or a signed waiver recorded in the certificate (§4.6); there is no silent "human-can-ignore" tier |

| Hard Boundary (never done) | Explanation |
| --- | --- |
| Engine exceeding authority | Forbidden items (board outline, anchor position) are never touched by the engine |
| Geometric guessing | The AI does not participate in geometric decisions for placement or routing |
| Delivery with residue | Nothing partial lands in `deliver/`; failure-state geometry may only exist as an explicitly-marked `debug/` artifact (§5.1) |
| Silent schematic mutation | Schematic-affecting actions (footprint swap, layer change, template variant) require human approval via the two-phase patch flow and are back-annotated (§4.2) |
| Self-asserted trust | Trust claims are anchored in a detached-signed trust.lock whose private key is unusable without the human (§4.7) |

---

## 11. Risks

| Risk | Mitigation |
| --- | --- |
| Engineers reluctant to fill in properties by hand | AI pre-fill + library-side preset + structural auto-inference + sidecar file for bulk editing; human only confirms; ERC enforced as the backstop |
| AI pre-fill rubber-stamping | Role-inference precision/recall evaluation; ERC topology cross-checks of declared roles |
| Copper-discretization engineering effort | M2 standalone milestone to validate first (against independent FEM solve); can initially support only rectangular / simple-polygon pours |
| Authorization chain tail still infeasible | Preflight **qualifies** the terminal action against sound bounds before accepting the chain; loop convergence criterion (feedback rounds included) guarantees exit 2/4 in finite rounds with a machine-applicable `suggested_patch` |
| Freerouting determinism / selective-reroute / DSN-SES fidelity | M0.5 spike before M0 freezes the schema; replace with in-house router after M4 if findings are negative; interface unchanged |
| Preflight heuristics too conservative | False-reject rate tracked on known-feasible boards; heuristic bounds tunable; proven/policy rejects never tuned |
| Template library poisoning by AI-misread datasheets | Provenance fields + detached-signed trust.lock hash gate + version pinning (§4.3, §4.7) |
| Agent self-signing the trust root | Human private key on hardware token / passphrase-gated / CI-held (§4.7 threat model); rotation + revocation procedure defined |
| Fab rules drifting from published data | Fab packs carry source URL + retrieval date + published/applied value pairs + margin rule (§4.3.2) |
| Placement↔routing oscillation | Route→place feedback is deterministic and counted in the N/K convergence guard (§5.2) |
| Verifier sharing bugs with the solver | Independent constraint checker (§7.5) + mutation tests (§9) |
| Gold-standard corpus effort underestimated | Corpus assembly tracked as a dated work item (Appendix A #8); gates M3/M4 acceptance |

---

## 12. Scope Envelope

V1 targets a bounded design class; preflight enforces the envelope as a `kind: policy` reject (§7.1) and the engine declines early rather than degrading silently:

- **Part count**: ≤ ~300 components;
- **Layers**: 2–6, no HDI (no microvias / blind-buried);
- **Minimum pitch**: ≥ 0.5mm (no fine-pitch BGA fanout problems);
- **Signals**: no controlled-impedance / length-matched groups (§10);
- **Success metrics** (initial values; owner: project lead; to be recalibrated after the calibration-board run, see Appendix A):
  - 0/0 delivery rate ≥ 80% on the held-out test set, reported as exact pass counts — the held-out corpus must be **≥ 15 boards** for the rate to mean anything (on 15 boards, 12/15 vs. 15/15 is a real difference; on 4 boards it is a coin flip);
  - Quality bands vs. the hand-designed gold standards: total wirelength ≤ 1.3×, via count ≤ 1.5×, max decoupling loop area ≤ 1.2×;
  - Preflight heuristic false-reject rate < 10% on the known-feasible board corpus;
  - Reproducibility 100%.

---

## Appendix A: Open Questions

Tracked explicitly; each has an owner and a resolution vehicle. **The remaining risks are now empirical, not documentational** — this PRD is frozen at v1.5; format evolution happens in the versioned spec (§8 M0).

1. M0.5 findings — Freerouting byte-reproducibility, selective reroute with locked wiring, DSN/SES round-trip losses, pour handling (vehicle: M0.5 spike, **before M0 finalizes**);
2. Hand-written intent.json exercise — 2–3 real boards incl. one multi-sided-VDD MCU board; catches schema friction (vehicle: M0 gate, owner: project lead);
3. Which maintained KiCad-format parsing library covers the pinned KiCad version (vs. the thin subset we must own) (vehicle: M1, owner: project lead);
4. Via resistance and current-density limit values: which authoritative source per fab (fabricator datasheet vs. IPC-2152), and per-layer copper-weight derating table (vehicle: M2, owner: project lead);
5. Congestion-estimate definition good enough to drive deterministic route→place feedback (vehicle: M3, blocks the §5.2 feedback edge);
6. Whether `debug/partial.kicad_pcb` is sufficient for failure diagnosis or a structured failure-overlay format is needed (vehicle: M4 dogfooding);
7. §12 initial bands (wirelength 1.3×, vias 1.5×, loop area 1.2×, false-reject <10%, corpus ≥15) are placeholders pending the calibration-board run — owner: project lead; due: end of M3;
8. **Gold-standard corpus assembly** — ≥15 held-out boards + calibration boards, each needing hand-written `pcb.*` properties; significant effort, gates M3/M4 acceptance — owner: project lead; due: before M3 acceptance review.

## Appendix B: Revision History

### v1.5

| # | Change | Location |
| --- | --- | --- |
| 1 | Trust threat model stated: attacker = agent with project **and** OS-user-config write access; trust root moved to a human private key that is unusable without the human (hardware token / passphrase-gated / CI-held, ranked); key rotation + revocation procedure | P8, §4.7, §9, §10, §11 |
| 2 | Fab pack stores `published`/`applied` value pairs with an explicit margin rule; validator enforces `applied ≥ published`; trace-to-outline corrected to published 0.2mm | §4.3.2 |
| 3 | Preflight rejects split into three labeled kinds: `proven` (sound bounds; escape check documented as optimistic relaxation), `policy` (scope envelope, rule coverage — out of scope, not infeasible), `heuristic` (tracked false-reject rate) | §7.1, §9, §11, §12 |
| 4 | Corpus assembly (≥15 held-out + calibration boards, hand-written properties) registered as a dated work item gating M3/M4 | §9, §11, App. A #8 |

### v1.4

| # | Change | Location |
| --- | --- | --- |
| 1 | Trust root: detached-signed trust.lock, key outside project; certificate attestation semantics | P8, §4.5, §4.7, §9, §10 |
| 2 | Attach-to-pin template origin; flip semantics; relative `same\|opposite` layers | §4.1.1, §4.2, §4.3, §7.2 |
| 3 | Exit 4 + `kind` field; `patches_applied`; patch input-hash binding | §4.2, §4.4, §4.5, §5, §5.1, §5.2 |
| 4 | Fab pack: per-layer-class values, via diameter/clearances, consistency validation | §4.3.2 |
| 5 | Waiver violation-fingerprint binding; `courtyard_overlap` off the allowlist | §4.6 |
| 6 | Preflight sound/heuristic split | §7.1, §9, §11, §12 |
| 7 | Mechanical footprints without schematic path | §4.2, §7.5, §9 |
| 8 | Independent constraint verifier + mutation tests | P6, §4.5, §7.5, §9, §11 |
| 9 | §12 minimum corpus ≥15 boards | §12, App. A |
| 10 | PRD freeze plan: versioned spec, hand-written intent gate, M0.5 before M0; intent.json v0.4 | header, §4.2, §8, App. A |

### v1.3

| # | Change | Location |
| --- | --- | --- |
| 1 | "Proven feasible" → preflight-qualified | P5, §4.2, §7.1, §11 |
| 2 | Rigid-template semantics: host-origin, mirroring, role-enum matching, template variants | §4.1, §4.2, §4.3, §7.2 |
| 3 | Fab pack corrected; provenance + margin profile; `add_layers` swaps the fab pack | §4.3.2, §4.2, §7.1, §11 |
| 4 | Two-phase patch flow; equivalence + assembly-tier checks; pinned price snapshots | §4.2, §4.4, §5, §10 |
| 5 | trust.lock introduced | P8, §3.2, §4.3, §4.6, §4.7, §9, §10, §11 |
| 6 | Certificate hashes the output artifact | §4.5, §9 |
| 7 | Waivers: allowlist, binding | P2, §4.6 |
| 8 | Symbol/sidecar conflict → ERC error | §4.1, §9 |
| 9 | Pin-group coverage semantics | §4.2, §7.2, §9 |
| 10 | kicad-cli claim corrected; independent board-setup generation | §7.3, §10 |
| 11 | Intent↔footprint matching via KiCad `path` field | §4.2, §7.5 |
| 12 | Escalation actions parameterized | §4.2, §7.4 |
| 13 | Certificate `verified`/`reported` split | §4.5 |
| 14 | Deterministic route→place feedback in convergence guard | §5.2, §9, §11 |
| 15 | Scope envelope enforced; initial thresholds | §7.1, §12, App. A |

### v1.2

| # | Change | Location |
| --- | --- | --- |
| 1 | Rewrite §0: concrete failure examples | §0 |
| 2 | Retitle Delivery Standard | header |
| 3 | Terminal action + preflight check; back-annotation introduced | P5, §4.2, §7.1, §10, §11 |
| 4 | Exit 2 debug artifact | §5.1, §10 |
| 5 | Waiver mechanism introduced | P2, §4.6, §4.5, §7.1, §10 |
| 6 | Rigid template reference layout; template provenance | §4.2, §4.3, §7.2, §11 |
| 7 | UUID + sheet-path identity; owner types | §4.2 |
| 8 | M0.5 Freerouting spike; tool versions + input hashes in certificate | §4.5, §8, §9, §11 |
| 9 | Placement quality metrics; route→place feedback | §4.5, §5.2, §7.2, §8 M3, §9 |
| 10 | Stackup / fab rules / keepouts / height inputs; return-path DRC claim corrected | §3.2, §4.3.2, §7.1, §7.3, §7.4 |
| 11 | kicad-cli DRC/ERC; maintained parsing library | §6, §7.3, §8 M1 |
| 12 | Declared vs. defaulted properties; sidecar; role↔topology ERC | §4.1 |
| 13 | Voltage-divider ruling reframed | §4.1.1 |
| 14 | Auto-belonging covers series power-path elements | §4.1.1 |
| 15 | `current_draw` max/typ; M2 FEM cross-check | §4.1, §4.3.2, §7.4, §8 M2 |
| 16 | Unified action vocabulary | §4.2, §4.3.1 |
| 17 | CLI flags split; exit code 3; `pcbflow verify`; locked-component preservation | §5, §5.2, §7.5 |
| 18 | `suggested_patch` in infeasibility.json | §3.1, §4.4, §11 |
| 19 | Held-out boards; quality metrics; pre-fill precision/recall; false-reject tracking | §9 |
| 20 | §12 Scope Envelope; Appendix A Open Questions | §12, App. A |

### v1.1

| # | Change | Location |
| --- | --- | --- |
| 1 | `belongs_to` expresses physical service only; network consistency resolved in interaction | §4.1 |
| 2 | Loop termination conditions | §5.2, §9, §11 |
| 3 | Design-rule sources: KiCad defaults + board-type rule packs | §3.2, §4.3.1, §5, §7.1, §7.3 |
| 4 | Routing-level repair actions in `escalation` | §4.2, §7.4 |
| 5 | `verification_scope` field and boundary statement | §4.5, §10 |
