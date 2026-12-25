step: compare the stated counts of children, annotations and views

**Problem.** cadmpeg compares the stated volume, area and centroid of a part with the decoded model, and `check` fails when they differ. A STEP file states more values of this kind, and at `5280e400` they stay opaque:

- **Assembly:** `number of children` and `notional solids centroid` on each assembly node. A file that states 3 children and holds 2 passes `check`.
- **PMI:** `number of annotations`, `number of views`, and the counts by type.
- **Faces:** an area on a `SHAPE_ASPECT` of one face decodes as a declared measure with the target `Unresolved`, so `check` reports `declared-not-compared`.

The AP242 files under `corpus/nist-pmi/step/` show the value of the PMI counts. Seven files state the number of annotations of the part, and all seven equal the decoded count (23, 46, 29, 27, 22, 67 and 53). Five files state the number of views, and cadmpeg decodes none. A comparison would have reported that gap without a manual search. `nist_ctc_05_asme1_ap242-e1.stp` states 10 views and holds 2 cameras, so the comparison must be a warning and not an error.

**Required result.**

1. The stated counts and centroids decode to declared measures with their target.
2. `check` compares each one that has a decoded counterpart and names each difference.
3. The writer computes and writes the values that it writes today for parts, and also the assembly values.

**Proposal.**

- `DeclaredQuantity` (`crates/cadmpeg-ir/src/declared_measures.rs:49`) gets a count with its subject: children, annotations, views. `DeclaredTarget` gets a face.
- Start with `number of children`. It is small, it has an exact comparison, and it protects against a lost component.
- Severity: a difference in children is an error. A difference in annotations or views is a warning.
- Do not write a PMI count that comes from the source. Compute it from what the writer emits.

**Acceptance.**

- An assembly with a wrong `number of children` fails `check` and names the definition with both numbers.
- The seven files report equal annotation counts.
- `docs/measurement.md` states the rules.

**Sources.** [CAx-IF Recommended Practices, Geometric and Assembly Validation Properties 4.6](https://www.mbx-if.org/home/wp-content/uploads/2024/05/rec_prac_gvp_v46.pdf), sections 4 and 7. [PMI 4.1](https://www.mbx-if.org/home/wp-content/uploads/2024/06/rec_pracs_pmi_v41.pdf), sections 10.1 and 10.2.

**Depends on.** The comparison of views needs the reading of saved views ({{NEU-02}}).
