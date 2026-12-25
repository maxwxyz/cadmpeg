step: do not decode composite plies as parts

**Problem.** AP242 states each ply of a composite as a `PRODUCT` in the category `ply`, and the layup as a chain of `NEXT_ASSEMBLY_USAGE_OCCURRENCE` from a `PLY_LAMINATE_TABLE` over `PLY_LAMINATE_SEQUENCE_DEFINITION` to the ply. Tables and sequences are subtypes of `PRODUCT_DEFINITION`. The list in `crates/cadmpeg-codec-step/src/reader/product.rs:43` does not hold them.

For a self-written part with two plies the decode at `5280e400` gives:

- two product definitions `PLY1` and `PLY2` of the kind `Part`, without a placement and without geometry,
- four `record.unreadable` losses with the severity **error**: `NAUO ... is reached from no root product definition`,
- opaque table and sequence records.

So a composite part shows components that it does not have, and `--reject-lossy` refuses a file whose exact geometry is complete. A target file then holds empty parts.

**Required result.**

1. A product in a composite category (`ply`, `ply_laminate`, `processed_core` and the others of the practice) does not become a part or an assembly component.
2. The occurrences of a layup give one loss that names composite data, with the severity of a dropped record and not of an unreadable one.
3. The exact geometry and the assembly structure of the file stay as they are.

**Proposal.**

- Recognize the relating definition by its laminate type and the related definition by its category. Exclude both from the product reader.
- Add one `*LossCode`, for example `product.composite-omitted`, with the number of plies and tables.
- Do not add a neutral layup now. Ply order, material and orientation can become a CADIR record when a second format states them. That is a separate decision.

**Acceptance.**

- The two-ply part decodes to one product definition, one loss with the new code and no loss of the severity error.
- A test holds an assembly that contains a composite part, and the component count is right.
- An ordinary product with the name `ply` and the category `part` is not affected.

**Sources.** [CAx-IF Recommended Practices, Composite Materials 4.4](https://www.mbx-if.org/home/wp-content/uploads/2026/01/Rec_Pracs_Composites_V4.4.pdf), section 3. No public sample file under a clear licence was found, so the tests need self-written files.
