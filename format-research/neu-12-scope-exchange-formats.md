Question: are JT, QIF, AP242 XML, PRC and U3D in scope?

This is a question and not a request for a decoder. #4496 asks the same for 3DXML and has no answer yet. One rule for all of these formats would help contributors.

These formats hold no design history. cadmpeg already reads two formats of that kind, eDrawings and Creo View, and `docs/format-support.md` gives them the levels L2 and L3. So a mesh or B-rep format without history is not excluded by practice. The north star in `AGENTS.md` speaks of native formats with editable output, and these formats can give only geometry, structure and PMI.

| Format | Content | Specification | Base in the repository at `5280e400` |
|---|---|---|---|
| JT | Structure, meshes, exact B-rep, PMI, attributes | JT File Format Reference 10.6, free from Siemens; ISO 14306, paid | Large, see below |
| QIF 3.0 | PMI with links to a B-rep, measurement results | XML schemas and samples free, ISO 23952:2020 | `roxmltree`; PMI records in CADIR |
| AP242 Domain Model XML | Assembly structure with links to part files, attributes | Schema and practice free | `Storage::External`, STEP product reader |
| PRC | Structure, compressed B-rep and meshes, PMI | ISO 14739-1, paid | None |
| U3D | Compressed meshes, scene | ECMA-363, free | None |

**JT.** The NX codec already decodes the display JT of an NX part: header, table of contents, zlib segments, Int32 packets, topologically compressed strips, scene graph, transforms and materials (`crates/cadmpeg-codec-nx/src/jt.rs`, `jt_topology.rs`, `native/display_jt.rs`). A stand-alone reader would need:

- the move of the packet, topology and scene-graph code out of the native NX records, for example into a crate `cadmpeg-jt`,
- LZMA segments and the version 10 mesh header (the NX reader takes version 9 bodies),
- big-endian files, which the NX reader refuses,
- the XT B-rep segment, which can go to `cadmpeg-parasolid`,
- PMI and metadata segments.

Provenance needs a decision before any code. The Siemens reference permits software that reads and writes JT, asks for a copyright notice, forbids copies of the document, and prints decoder source in its annexes. `LEGAL.md` admits vendor documentation that is "public and unrestricted" and excludes sample code from vendor material. I read this as: the text is usable, the annex source is not. Is that also your reading? I found no public JT file under a clear licence, so tests need donated files.

**QIF.** Its PMI maps to the present CADIR PMI records. It can serve as an independent check of PMI that a STEP file states. The measurement results have no CADIR counterpart. The [community repository](https://github.com/QualityInformationFramework/qif-community) has samples under the Boost Software License 1.0.

**AP242 Domain Model XML.** `docs/formats/step.md` §1 decides that the STEP codec admits Part 21 only. The XML is the usual form for an assembly structure with part files in other formats. If that decision stays, only a typed refusal is missing.

**PRC and U3D.** Their main carrier is a 3D PDF. A reader needs a PDF container reader as well. For PRC the paid standard is the only description that I would treat as an allowed source.

**Questions.**

1. Does cadmpeg accept readers for formats without design history? If yes, up to which level, and in this repository or as a separate crate?
2. Is a move of the JT code out of the NX codec welcome, also if no stand-alone JT reader follows at once?
3. Is the JT File Format Reference an allowed source under `LEGAL.md`, without its annex source?
4. Is a paid ISO standard an allowed source when a contributor owns a copy? Reviewers cannot check the text without a purchase.

**My recommendation.** Accept JT and the AP242 XML structure. JT reuses the NX and Parasolid code, and the XML completes the reading of external part files. Take QIF when someone needs it. Leave out PRC, U3D and 3D PDF: the cost is high and the result is a mesh or a B-rep that the source application can also write as STEP.

**Sources.** [JT Open program page with the reference](https://www.siemens.com/en-us/products/plm-components/jt/jt-open-program/). [QIF](https://qifstandards.org/). [Domain Model schema](https://standards.iso.org/iso/ts/10303/-4442/ed-5/tech/xml-schema/domain_model/DomainModel.xsd). [AP242 XML Product and Assembly Structure 4.0](https://www.mbx-if.org/home/wp-content/uploads/2025/10/rec_prac_ap242xml_assy_struct_v4.0.pdf). [ECMA-363](https://ecma-international.org/wp-content/uploads/ECMA-363_4th_edition_june_2007.pdf). [ISO 14739-1](https://www.iso.org/standard/54948.html).
