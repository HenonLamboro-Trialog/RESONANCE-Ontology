# RESONANCE Ontology — development & decision log

A running, append-only record of ontology proposals and decisions, kept so the
reasoning is auditable by external parties (consortium reviewers, integrators).
Each entry is dated and states the **context**, the **decision**, and the
**rationale**. Newest entries at the bottom.

## Methodology: reuse-first hierarchy

When a concept is missing, it is resolved in this order (stop at the first that
fits cleanly):

1. **Reuse an established standard** ontology (SAREF / SAREF4ENER, QUDT,
   SOSA/SSN, SEAS) — maximises interoperability.
2. **Extend a RESONANCE module**, *aligned* to a standard
   (`rdfs:subClassOf` / `owl:equivalentClass` / `skos:closeMatch`, QUDT units) —
   when no standard term fits the RESONANCE measurement pattern.
3. **Reuse another public ontology** if it fits better than (2).
4. **Create a new ontology / module** — last resort.

The RESONANCE measurement pattern (per the SRI4ALL diagram) is:
`<resource> <hasXMeasurement> <m> . <m> a sri4all:<Quantity> ; sri4all:value <float> ;
sri4all:timeStamp <dateTime> ; sri4all:hasUnitOfMeasurment <qudt unit> .`

---

## 2026-06-11 — Diagram is the source of truth; SRI4ALL.ttl regenerated

**Context.** The published `SRI4ALL.ttl` (v1.0) lagged the SRI4ALL diagram
(`Diagrams/sri4all.png`, modified 2026-06-11). Mappings/tools built against the
TTL flagged terms as "undefined" that the diagram actually defines
(`Current`, `Voltage`, `EnergyMeasurement`, `TemperatureMeasurement`,
`value`/`timeStamp`/`hasUnitOfMeasurment`, the `hasXMeasurement` relations).

**Decision.** Treat the **diagram as the source of truth** and regenerate
`SRI4ALL.ttl` (→ v1.1) to match it. Verified by parsing and by linting the SRI
service mappings clean against it.

**Rationale.** The implementation (SRI service mapper + mappings) was already
aligned to the diagram; only the published TTL was stale.

**Process note.** Future ontology changes must be reflected in **both** the
diagram and the TTL to avoid re-introducing drift. Changes proposed in the TTL
ahead of the diagram are flagged here as "pending diagram update".

---

## 2026-06-11 — Fleet coverage audit → concrete gaps

**Context.** A fleet-wide configuration audit (42 households, 145 devices, 39
device types; see `Semantic_Resource_Interface/docs/fleet-coverage-report.txt`)
identified quantities present in real device telemetry that the ontology does
not model.

**Gaps identified (ontology side):**
- **`Frequency`** — appears on nearly every electricity meter.
- **Battery state**: `StateOfCharge`, `StateOfHealth`, `Capacity`
  (Wh/Ah) — an entire device family (hybrid inverters / batteries) is
  unmodelled.
- **Directional power** (import vs export) — needs a production/consumption
  qualifier.

(Mapping-side gaps — PV string inverters, heat-pump variants, etc. — are tracked
in the SRI service repo, not here.)

---

## 2026-06-11 — Reuse survey (SAREF / SEAS) for the gaps

**Context.** Applying the reuse-first hierarchy before adding RESONANCE terms.

**Findings.**
- **SAREF core** deliberately removed specific quantity subclasses; it provides
  only the generic `saref:Property` / `saref:Measurement` / `saref:UnitOfMeasure`.
  No reusable measurement class for Frequency/Voltage/Current.
- **SAREF4BLDG** has `nominalFrequency`, `nominalSupplyVoltage`,
  `primaryApparentPower`, `nominalCapacity`, … — but these are **device
  nameplate properties**, not runtime measurements. Not a fit.
- **SAREF4ENER** has `BatteryPowerSource` (a power-source codelist value) — not
  a battery state model. No `StateOfCharge`.
- **SEAS** imports a `BatteryOntology-1.0`, but the IRI does not dereference
  (404 at `ci.mines-stetienne.fr`) and would drag in the full SEAS stack.

**Conclusion.** Pure standard-reuse (tier 1) does not cleanly fit the RESONANCE
measurement pattern for these quantities → resolve at **tier 2 (extend
RESONANCE, aligned to QUDT)**.

**Per-gap decisions.**
| Gap | Decision | Alignment |
|---|---|---|
| Frequency | add `sri4all:Frequency` (like Voltage/Current) | `qudt:Frequency`, unit Hertz; `rdfs:seeAlso` saref4bldg:nominalFrequency |
| Voltage / Current / ApparentPower / ReactivePower | already in `sri4all` — reuse | QUDT units |
| Battery SoC / SoH / Capacity | **new module `SRI4Storage`** (see next entry) | QUDT units (PERCENT, W-HR, A-HR); `rdfs:seeAlso` SEAS Battery |
| Import / export power | reuse existing `sri4all:FlowDirection` (production/consumption) | — |

---

## 2026-06-11 — Battery concepts → new `SRI4Storage` module (option B)

**Context.** Battery state (SoC/SoH/Capacity) needs a home. Options considered:
(a) add to `sri4all`; (b) a dedicated module.

**Decision.** Create a new module **`SRI4Storage`**
(`https://w3id.org/resonance/SRI4Storage#`, prefix `sri4storage`), mirroring how
PV/EV/Building/Weather are separated.

**Rationale.** Energy storage is a distinct, growing domain (many fleet devices);
a dedicated module keeps `sri4all` lean and lets storage evolve independently.
It reuses `sri4all` for the cross-cutting measurement properties
(`value`/`timeStamp`/`hasUnitOfMeasurment`) and for power/energy/voltage/current/
temperature measurements; it adds only storage-specific concepts.

**Scope (initial).** Classes `Battery` (a `sri4all:Resource`), `StateOfCharge`,
`StateOfHealth`, `Capacity`; relations `hasStateOfCharge`, `hasStateOfHealth`,
`hasCapacity`.

**Pending diagram update.** A `SRI4Storage` diagram should be produced to match.

**Units note.** Unit individuals follow the diagram's existing convention
(e.g. `unit:Ampere`, `unit:KiloW-HR`), which is not strict QUDT vocab/unit IRI
casing. Tightening unit IRIs to canonical QUDT is a separate, fleet-wide task.
