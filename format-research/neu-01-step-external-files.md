step: keep the link to an external part file, and write it

**Problem.** At `5280e400` the STEP decoder drops the file name of a component that lives in its own file. The recommended practice for external references puts the link on the component's `PRODUCT_DEFINITION`:

```
#2301=DOCUMENT_FILE('child.stp','','',#2300,'',$);
#2302=APPLIED_DOCUMENT_REFERENCE(#2301,'',(#7));
#2305=APPLIED_EXTERNAL_IDENTIFICATION_ASSIGNMENT('child.stp',#2306,#2304,(#2301));
```

For a small assembly with two occurrences of such a component:

- `reader/dependencies.rs` turns the reference into the report note `external document child.stp` and claims `DOCUMENT_FILE` and `APPLIED_DOCUMENT_REFERENCE` as typed.
- `reader/product.rs:313` gives the component `Storage::Embedded` with no body. The file name is in no CADIR record, and no loss names it.
- A STEP to STEP conversion exits 0. The output holds the component without geometry and without a link. `export:source.dropped` lists the untyped neighbour records, but not the two claimed records.

The writer has the same gap from the other side. `export.rs:2728-2775` omits each occurrence of a `Storage::External` definition with `occurrence.external-product`, although several decoders (CATIA, Creo, Inventor, NX, FreeCAD, Onshape, Rhino, SLDPRT) fill `Storage::External`.

`docs/format-support.md` states for STEP: "Transfers ... external references".

**Required result.**

1. A component whose definition holds no body and no child occurrence, and whose shape is given by an external file, decodes to `Storage::External` with `path`, and with `document_id` and `version` where the file states them.
2. The STEP writer writes a `Storage::External` definition and its occurrences with their placements and the document link.
3. A document link that is not the shape of the part (a specification, a drawing) stays apart from the link in 1. It becomes a source attribute or a loss, not a claimed record without a carrier.

**Proposal.**

- Read the link in this order: `PROPERTY_DEFINITION('external definition', ...)` on a shape representation of the part; then `APPLIED_DOCUMENT_REFERENCE` on the product definition, unless its `OBJECT_ROLE` is `informative`; then the managed form through `DOCUMENT_PRODUCT_EQUIVALENCE`.
- Take the file name from `APPLIED_EXTERNAL_IDENTIFICATION_ASSIGNMENT.assigned_id`, then `EXTERNAL_SOURCE.source_id`, then the document id, as the practice states.
- A component that has a document link and also child occurrences in the parent file has no `Storage` arm. #2515 asks that question for SLDASM. STEP should follow its answer. Until then the decoder keeps the occurrences and charges a loss that names the link.
- Reading the linked file as part of the decode set is a later step.

**Acceptance.**

- A unit test in `reader/product/tests.rs` decodes the form above to `Storage::External { path: "child.stp" }` with two occurrences.
- A writer test re-decodes a `Storage::External` definition with the same path and placements, for AP203 Edition 2, AP214 and AP242.
- A test proves that no claimed document record lacks both a carrier and a loss.
- `ap242_external_documents.p21` (a document on a product definition context) still decodes without an `External` definition.

**Sources.** [CAx-IF Recommended Practices, External References 3.1](https://www.mbx-if.org/home/wp-content/uploads/2024/05/rec_prac_ext_ref_v31.pdf), sections 5.1, 5.2.3, 5.2.4 and 5.5.

**Depends on.** #2515 for the case with child occurrences.
