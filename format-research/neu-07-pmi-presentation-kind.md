pmi: keep the kind of a drawn annotation, with surface texture and weld symbols

**Problem.** At `5280e400` a drawn annotation loses its kind. AP242 names the geometry of each annotation with its PMI type, for example `position`, `diameter dimension`, `surface roughness`, `weld symbol` or `note`. `reader/pmi/presentations.rs:891` charges `pmi.presentation-element-omitted` with "which no member holds". `PresentationForm` (`crates/cadmpeg-ir/src/pmi.rs:860`) has `Note`, `Symbol`, `Image`, `Dimension`, `Balloon`, `Leader` and `CenterMark`.

In the AP242 files under `corpus/nist-pmi/step/` this affects each of the 358 presentations: 27 have the kind `label`, 11 `note`, and the others a dimension, tolerance or datum kind.

For a dimension or a tolerance the linked semantic annotation still states the kind. For three groups no other record states it:

- surface texture symbols,
- weld symbols,
- each annotation that the file does not link to semantic PMI.

CADIR also has no semantic type for a surface texture or a weld. FreeCAD (`weld symbol` in `docs/formats/freecad_fcstd.md`) and SLDPRT (`docs/formats/sldprt-open-items/7-assembly-documents/EV-248.md`) state them too, so this is not a STEP question only.

**Required result.**

1. A presentation states its kind in the neutral model, and the STEP writer emits the matching name.
2. A surface texture or a weld that a source states only as a symbol is recognizable as such in CADIR.

**Proposal.**

- Add `kind: Option<PresentationKind>` to `Presentation`, with the list of the practice and a `Native` arm for other names. Charge no loss when the name is in the list.
- Do not add semantic types for surface texture and welds in this step. AP242 has entities for surface texture, but the recommended practices describe the symbol text (`SRF`, `WLD` and their fields), and that is what files hold. Keep that text in `Presentation.text` when the file states it.
- A semantic type can follow when two formats state the same fields.

**Acceptance.**

- The eight corpus files give no `pmi.presentation-element-omitted` for a name in the list. That removes 358 of 433 losses of this code. The other 75 concern plane normals.
- A STEP to STEP conversion and a second decode keep the kind.
- Unit tests cover `surface roughness`, `weld symbol` and an unknown name.
- The schema, Annex A and dependent goldens are regenerated once.

**Sources.** [CAx-IF Recommended Practices, PMI 4.1](https://www.mbx-if.org/home/wp-content/uploads/2024/06/rec_pracs_pmi_v41.pdf), section 8.4, Table 18. [Unicode String Specification 1.0](https://www.mbx-if.org/home/wp-content/uploads/2024/05/rec_prac_unicode_strings_v1_20230425.pdf), sections 7.2 and 8.3.
