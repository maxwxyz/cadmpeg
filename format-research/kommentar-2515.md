STEP has the same case, so the answer should cover it.

The CAx-IF practice for external references gives a component a `DOCUMENT_FILE` with the name of its part file. The parent file can also hold the `NEXT_ASSEMBLY_USAGE_OCCURRENCE` children of that component. This is a document that was not read, whose child occurrences the parent file records.

At `5280e400` the STEP reader is one step behind SLDASM: it states each component as `Storage::Embedded` and keeps the file name only as a report note (`crates/cadmpeg-codec-step/src/reader/dependencies.rs`, `reader/product.rs:313`). For a leaf component `Storage::External` is right, and no question is open. For a sub-assembly STEP needs the same form that you need here.

From the STEP side, option 1 is the better one, as a link field and not as a new `Storage` arm:

- The link and the storage are two facts. A STEP file can hold the shape of a component and also name its part file. Then the definition is `Embedded` and has a link.
- The writer needs the link in the neutral model. A STEP target can write it for a definition from any source, and a record in `native.sldprt` is not visible to it.
- The rule `products.external-definition-holds-bodies-occurrences-scope` can stay as it is.

`ExternalDocument` already has the fields for both sources: `path` for `swPath` or the STEP file name, and `object` for `swConfigurationName`.

Source: [CAx-IF Recommended Practices, External References 3.1](https://www.mbx-if.org/home/wp-content/uploads/2024/05/rec_prac_ext_ref_v31.pdf), sections 5.1 and 5.2.
