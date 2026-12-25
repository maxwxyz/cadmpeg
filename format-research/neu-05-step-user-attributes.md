step: read user-defined attributes with units, and on faces, edges and occurrences

**Problem.** At `5280e400` `reader/user_attributes.rs` reads a user-defined attribute when its value is a text or a plain number and its target is a product definition. Two groups are missing:

- **Values with a unit.** `:323-327` refuses each measure with a unit, because `AttributeValue` has no unit. In the AP242 files under `corpus/nist-pmi/step/` this gives 54 `user-attribute.unread` losses in three files. The attribute `Density` of `nist_ftc_07_asme1_ap242-e2.stp` is an example.
- **Other targets.** An attribute on a face, an edge or a component occurrence stays opaque. The report names the record types, but no `user-attribute.unread` names the attribute, unlike the first group. The same holds for each target that `targets.of` does not resolve. `nist_ctc_04_asme1_ap242-e1.stp` holds such an attribute: `Angle`, 90 degrees, on a `SHAPE_ASPECT` that identifies one geometric item. The validation values of the file count it as one edge attribute.

**Required result.**

1. An attribute whose value is a measure decodes with value and unit.
2. An attribute on a face, edge, body or occurrence decodes to the same `SourceAttribute` with the matching target.
3. An attribute that does not decode gives `user-attribute.unread` with its name, whatever its target is.

**Proposal.**

- Add one arm to `AttributeValue` for a quantity in canonical units with its dimension. CADIR has quantities for parameters (`docs/cadir-v11.md` §5.15); use the same type. Keep the unit of the source for display if §5.15 does that for parameters.
- Resolve targets through the reader that PMI uses for `SHAPE_ASPECT` and `GEOMETRIC_ITEM_SPECIFIC_USAGE`, not through a second one.
- An attribute on an occurrence uses the `NEXT_ASSEMBLY_USAGE_OCCURRENCE`, or its `PRODUCT_DEFINITION_SHAPE`, as its definition. Both forms exist in practice.
- Part 3 is small and can come first.

**Acceptance.**

- The 54 losses in the corpus files become attributes. `Density`, `Volume` and `Mass` of `nist_ftc_07` keep their stated values after the unit conversion.
- `Angle` of `nist_ctc_04` decodes on its edge with the value 90 degrees.
- `integration_tests/user_attributes.rs` has one test for each target and one for a unit that cadmpeg does not know.

**Sources.** [CAx-IF Recommended Practices, User Defined Attributes 1.8](https://www.mbx-if.org/home/wp-content/uploads/2024/05/rec_prac_user_def_attributes_v18.pdf), sections on attachment and on measures, Annex C.

**Related.** #233 lists the writing of attributes.
