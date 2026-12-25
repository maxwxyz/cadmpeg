step: AP242 Edition 4 row and evidence for Edition 3

**Problem.** `docs/formats/step-open-items.md` ER-01 asks if AP242 Edition 4 is an intended exchange grammar, and ER-02 states that `step:ap242-e3` has no fixture, golden or evaluation of a decode. This issue adds facts for both.

**Edition 4.** `docs/formats/step.md` §1 already gives the object identifier `{ 1 0 10303 442 7 1 4 }`. At `5280e400` a file that declares it reads as `step:unknown` with `source.dialect-unverified` and with the Edition 3 vocabulary. Exact geometry decodes completely.

A comparison of the two published EXPRESS schemas gives these additions that change what a decoder must read:

- **Tessellated B-rep:** `TESSELLATED_CLOSED_SHELL`, `TESSELLATED_OPEN_SHELL`, `TESSELLATED_FACE_SURFACE`, `TESSELLATED_EDGE_CURVE`, `TESSELLATED_VERTEX_POINT`, `TESSELLATED_BREP_SHAPE_REPRESENTATION`. The first is a `CLOSED_SHELL` and can bound a `MANIFOLD_SOLID_BREP`. With such a solid the present decoder gives no body, detached meshes, `record.undecoded` and `tessellation.item-undeclared`. The model has lost its topology.
- **Hybrid B-rep:** `HYBRID_BREP_SHAPE_REPRESENTATION` and its assignments, for a model with exact and tessellated faces.
- **Persistent identifiers:** `UUID_ATTRIBUTE` and subtypes (separate issue).
- **PMI:** `GEOMETRIC_TOLERANCE_RELATED_TO_EDGE`, `LIMITED_LENGTH_AREA_INDICATOR`, `DIRECTION_FEATURE_TOLERANCE_ZONE`, `DATUM_SYSTEM_FOR_COMPOSITE_GROUP_ELEMENT`.

**Edition 3.** No CAD application is necessary for the fixture. A small self-written Part 21 file that declares `{ 1 0 10303 442 4 1 4 }` closes the first part of ER-02. For an evaluation, the NIST archive of STEP files that `corpus/nist-pmi/README.md` lists also holds Edition 3 files, which the present subset excludes. Most of them are larger than the 1 MiB limit for `corpus/`, so `cadmpeg/corpus` is the place for them.

**Required result.**

1. An `Ap242Edition4` schema variant and a `step:ap242-e4` row, first as a read row.
2. A tessellated B-rep decodes to one body that owns its meshes. `Face.surface` (`crates/cadmpeg-ir/src/topology.rs:708`) is mandatory, and a `TESSELLATED_FACE_SURFACE` can have no exact surface. So the first step keeps the shell and face structure in the mesh groups, and a loss states that the faces have no exact surface.
3. A committed Edition 3 fixture and golden, and an evaluation when a maintainer asks for one.

**Proposal.** Three pull requests: the Edition 3 fixture; the Edition 4 row with the unchanged vocabulary, which removes `source.dialect-unverified` for the entities that both editions share; the tessellated B-rep. The write target of Edition 4 can wait until a reading application needs it.

**Acceptance.**

- ER-02 is deleted, or states the remaining part. ER-01 is answered in `step.md`.
- A minimal Edition 4 file with one tessellated solid decodes to one product with one owned mesh per face, and with no `tessellation.item-undeclared`.
- An entity that only Edition 4 defines gives a loss that names it, as today.

**Sources.** [EXPRESS schema catalog](https://www.mbx-if.org/home/mbx/resources/express-schemas/). [Edition 4 schema](https://standards.iso.org/iso/ts/10303/-442/ed-7/tech/express/mim_lf.exp). [NIST PMI STEP files](https://www.nist.gov/document/nist-pmi-step-files). No public Edition 4 sample file was found.
