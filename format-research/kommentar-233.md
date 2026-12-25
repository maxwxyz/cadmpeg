State of the attribute item at `5280e400`, with two additions that the checklist does not name.

**Attributes are still dropped on `main`.** The comment of 2026-11-09 describes document attributes in the CAx-IF form. On `main`, `writer/target.rs:713` still declares `attributes: Dropped`. A user-defined text attribute on a part decodes to a `SourceAttribute`, and the written file does not hold its text. For example, `Modeled By` in `corpus/nist-pmi/step/nist_ctc_01_asme1_ap242-e1.stp` is absent after `--to step:ap242-e2`. The eight AP242 files in that directory lose 1264 attribute records in this conversion. Most of them are names of curves; the user-defined attributes and the product management data are among them.

**The severity hides it.** `attribute.source-record-not-written` is `info`. With `--reject-lossy-floor warning` the conversion passes, although a value that the user typed is gone. A user-defined attribute or a product management record needs `warning`; a curve name can stay `info`. This is separate from the writer and can come first.

**Material and density are omitted too.** The decoder reads a material name and a density (`reader/validation/materials.rs`). It stores the density in a `MassProperties` record without a mass. `coverage()` declares `physical_materials` and `mass_properties` as `Omitted`, so a STEP to STEP conversion loses them with `export:arena.omitted`. The form that the decoder reads is also the form to write: a `PROPERTY_DEFINITION` of the name `material property` with `material name` and `density of part`. I propose one more line for the checklist:

- [ ] Write the material name of `physical_materials` and the density of `mass_properties` in the form that `reader/validation/materials.rs` reads.

**Test for all three.** One part with one text attribute, one numeric attribute, a material name and a density. After STEP to STEP and a second decode, the four values are equal, and the report has no loss for them.

Sources: [CAx-IF Recommended Practices, User Defined Attributes 1.8](https://www.mbx-if.org/home/wp-content/uploads/2024/05/rec_prac_user_def_attributes_v18.pdf), and the catalogue of [recommended practices](https://www.mbx-if.org/home/cax/recpractices/) for material identification and density.
