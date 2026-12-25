step: keep anchors and UUIDs of faces, edges and PMI

**Problem.** A STEP file can give a face, an edge, a tolerance or a product a name that stays the same across exports. At `5280e400` cadmpeg loses it.

- **ANCHOR section (Part 21 edition 3).** `<4f0f2f0e-8a8a-5d1e-9f61-3b8f3c0a0001>=#141;` names an `ADVANCED_FACE`. The parser reads the entry and uses it to resolve references. After that the name is in no CADIR record, and **no loss names it**. Only `inspect` states an `anchor_count` (`codec.rs:255`). A STEP to STEP conversion drops the anchor without a loss.
- **UUID attributes (AP242 Edition 4).** `V5_UUID_ATTRIBUTE` and `V4_UUID_ATTRIBUTE` stay opaque with `decode.opaque-record-preserved`.
- **`ID_ATTRIBUTE`.** The eight AP242 files under `corpus/nist-pmi/step/` hold 1520 instances, all opaque. Their values name records of the same file (`shape_aspect.1`, `SA #93 on entity #85`). They are not persistent, so this record is of lower priority.

The first point breaks the rule that a drop has a loss code. All three matter for a compiler of design history: a persistent identifier is the one name of a face that a STEP source can offer to a later import of a changed model.

**Required result.**

1. An anchor whose value is an entity gives a loss when its name is not transferred.
2. CADIR holds external persistent identifiers of bodies, faces, edges, PMI and product records.
3. The STEP writer emits them as anchors for Part 21 edition 3, and as UUID attributes for AP242 Edition 4 when that target exists.

**Proposal.**

- Step 1 is small and independent: a `*LossCode` for the name of an anchor.
- Step 2: a model-class record `{ identifier, scheme, targets }`, where `scheme` separates a UUID from other text. The identifiers of cadmpeg stay as they are; a source UUID is data, not an identity of the document.
- An anchor name that is a UUID and a UUID attribute on the same entity give one record.
- A target that the decoder does not type keeps the loss.

**Acceptance.**

- A minimal Part 21 file with one UUID anchor on a face decodes to one record with a `Face` target. The STEP output holds the same anchor and target after a second decode.
- An anchor on a record that CADIR does not type yields one loss that names the anchor.
- An anchor that only forwards a resource, and an anchor with a literal value, keep their present treatment (`parse/tests/anchors.rs`).

**Sources.** [Part 21 edition 3 text](https://www.steptools.com/stds/step/IS_final_p21e3.html), which `docs/formats/step.md` already cites. [CAx-IF Recommended Practices, Persistent IDs 1.8](https://www.mbx-if.org/home/wp-content/uploads/2026/03/rec_pracs_PID_v1.8.pdf), section 4. AP242 Edition 4 [EXPRESS schema](https://standards.iso.org/iso/ts/10303/-442/ed-7/tech/express/mim_lf.exp), entity `uuid_attribute`.

**Depends on.** The UUID attributes depend on the Edition 4 row (open item ER-01). Anchors do not.
