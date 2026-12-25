step: read `.stpZ` and `.stpA` packages, and name an AP242 Domain Model file

**Problem.** The codec reads a ZIP only when its root member is `ISO-10303.p21` (`crates/cadmpeg-codec-step/src/archive.rs:16`, `:76`), the form of Part 21 edition 3, Annex A. The CAx-IF practice for compressed files describes three other forms. At `5280e400`:

| File | Form | Result |
|---|---|---|
| `part.stpZ` | ZIP with one member `part.stp` | `not the expected format: STEP ZIP has no required root ISO-10303.p21` |
| `part.stpZ` | gzip of `part.stp` | `unrecognized format` |
| `set.stpA` | ZIP with several files and a `stpa.ini` that names the root files | `STEP ZIP has no required root ISO-10303.p21` |
| `part.stpx` | AP242 Domain Model XML, namespace `https://standards.iso.org/iso/ts/10303/-4442/...` | `unrecognized format` |

The practice asks importers to accept ZIP and gzip. The XML case is a smaller gap: a BO-Model file gets the typed refusal `step:ap242-bo-model-xml`, but a Domain Model file, which AP242 Edition 2 and later use, gets no format name. `codec.rs:757-760` lists the two BO-Model namespaces only.

`--output part.stpZ` also fails, because the path gives no format.

**Required result.**

1. A ZIP with exactly one Part 21 member, and a gzip stream of a Part 21 file, decode like the plain file.
2. A `.stpA` decodes from the root file that `stpa.ini` names. The other members are the decode set.
3. A Domain Model document gives a typed refusal, like the BO-Model.
4. The extensions `stpz` and `stpa` select STEP.

**Proposal.**

- Use the present order: the root `ISO-10303.p21` first, then `stpa.ini`, then exactly one member that starts with the Part 21 magic. More than one candidate without `stpa.ini` is an error that lists the names.
- `stpa.ini` with several root files needs a selection. Refuse it with the list of names in the first step.
- Inflate gzip through the bounded readers of `cadmpeg-container` and `cadmpeg-core`. `flate2` is already a dependency of both.
- Add the Domain Model as an alternate encoding in `dialect.rs`, with the namespace values of the published editions. `docs/formats/step.md` §1 already says that this XML is not the BO Model.
- Reading the XML is not part of this issue.
- Writing `.stpZ` can follow: the Annex A form with the root `ISO-10303.p21`, or the CAx-IF form with the file name. I would write the CAx-IF form, because current applications exchange it.

**Acceptance.**

- Tests with small self-written packages for each row of the table, including two Part 21 members, an encrypted member, a member path with `..`, and a truncated gzip stream.
- The decode of a package equals the decode of its member, except for the container notes.
- `docs/formats/step.md` §2 states the admission order and replaces the present CADIR decision on the container.

**Sources.** [CAx-IF Recommended Practices, STEP File Compression 1.3](https://www.mbx-if.org/home/wp-content/uploads/2024/05/rec_prac_file_compression_v13.pdf), sections 3.1 to 3.4. [Domain Model schema of AP242 Edition 4](https://standards.iso.org/iso/ts/10303/-4442/ed-5/tech/xml-schema/domain_model/DomainModel.xsd).
