step: read and write semantic text notes

**Problem.** AP242 states a note as data with a `PROPERTY_DEFINITION` of the name `semantic text`, on the part or on a `SHAPE_ASPECT`. At `5280e400` no reader takes it. `reader/user_attributes.rs:151` skips the name because it belongs to PMI, and the PMI reader has no path for it. The records stay opaque, and no loss says that a note is missing.

The AP242 files under `corpus/nist-pmi/step/` hold 46 such notes, and none reaches CADIR:

| File | Notes | Examples |
|---|---|---|
| `nist_ctc_02_asme1_ap242-e2.stp` | 2 | the general notes of the part |
| `nist_ctc_04_asme1_ap242-e1.stp` | 4 | datum letters |
| `nist_ftc_06_asme1_ap242-e2.stp` | 7 | `2X 1.00 : 3.00 #{conical-taper}`, `4X INDIVIDUALLY` |
| `nist_ftc_07_asme1_ap242-e2.stp` | 15 | `4 COPLANAR SURFACES`, `INNER AND OUTER RADII` |
| `nist_ftc_10_asme1_ap242-e2.stp` | 18 | `4X R0.15 MAX`, `INDICATED AREA` |

`4X R0.15 MAX` is a size requirement on a group of faces. It exists in the file only as this text and as drawn curves.

**Required result.**

1. Each `semantic text` property decodes to one PMI annotation with its text and its targets.
2. The annotation links to the presentation that draws it, where a `DRAUGHTING_MODEL_ITEM_ASSOCIATION` states the link.
3. The AP242 writer emits the same form.

**Proposal.**

- Use `PmiDefinition::Presentation` with `form: Note`, the text and no placement. That needs no wire change. If you prefer to keep stated notes apart from drawn notes, add `PmiDefinition::Note { text }`. The first choice makes a note without a placement ambiguous, so I would take the second.
- Resolve targets with the existing aspect reader (`reader/pmi/aspects.rs`), also for `COMPOSITE_GROUP_SHAPE_ASPECT`.
- Some files write symbols as control text, for example `#{diameter}85`. Keep the source text. A mapping to ⌀ is a separate decision.
- Remove the special case in `reader/user_attributes.rs` when the PMI reader takes the name, or charge `user-attribute.unread` until then.

**Acceptance.**

- The five files give 46 notes with the source texts. A target that does not resolve gives `pmi.aspect-unresolved`.
- `nist_ftc_10` holds `4X R0.15 MAX` on the faces of its group.
- A STEP to STEP conversion to AP242 and a second decode keep all 46 texts and targets.
- An AP214 target charges a loss for each note.

**Sources.** [CAx-IF Recommended Practices, PMI 4.1](https://www.mbx-if.org/home/wp-content/uploads/2024/06/rec_pracs_pmi_v41.pdf), section 7.4. The files are in the repository.
