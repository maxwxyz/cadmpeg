STEP and PMI coverage: what is read, written and lost

This issue collects the state of STEP, its PMI and the related exchange formats at `5280e400`. Each gap has its own issue. The list is ordered by importance. "Reported" means that a loss code names the drop. "Silent" means that none does.

**Basis.** The code, `docs/format-support.md`, and runs of the CLI with the STEP codec on the files under `corpus/nist-pmi/step/` and on small self-written Part 21 files. The test suite was not run for this survey.

**What works.** AP203 Editions 1 and 2, AP214 and AP242 Editions 1 and 2 read and write exact geometry, assemblies, colours, layers, tessellation and semantic PMI. In the eight AP242 files under `corpus/nist-pmi/step/` the decoder finds 112 dimensions, 153 geometric tolerances, 57 datums, 61 datum systems, 21 datum targets and 358 drawn annotations. Seven of the files state their number of annotations, and each number agrees. The semantic counts are the same after a STEP to STEP conversion and a second decode.

**Gaps.**

| Area | Read | CADIR | Write | Issue |
|---|---|---|---|---|
| Link to an external part file | Silent | Yes | Silent for STEP sources, reported for others | {{NEU-01}} |
| Saved 3D views | Reported, 0 of 45 in the corpus | Mostly | No | {{NEU-02}} |
| Part 21 anchors | Silent | No | Silent | {{NEU-03}} |
| UUID attributes of AP242 Edition 4 | Reported | No | No | {{NEU-03}} |
| Colour of one occurrence | Reported, and the part colour is lost | Yes | Reported | {{NEU-04}} |
| User attributes with a unit | Reported, 54 in the corpus | No | No | {{NEU-05}} |
| User attributes on faces, edges, occurrences | Reported by record type only | Yes | No | {{NEU-05}} |
| User attributes and management data on parts | Yes | Yes | Reported as `info` | #233 |
| Material, density | Yes | Yes | Reported | #233 |
| Semantic text notes | Reported by record type only, 46 in the corpus | Partly | No | {{NEU-06}} |
| Kind of a drawn annotation; surface texture and weld symbols | Reported, 358 of 358 in the corpus | No | No | {{NEU-07}} |
| AP242 Edition 3 evidence, Edition 4 row, tessellated B-rep | Partly | Partly | Edition 3 only | {{NEU-08}} |
| `.stpZ`, `.stpA`, name for Domain Model XML | Refused | Not applicable | No | {{NEU-09}} |
| Counts of children, annotations and views | Reported by record type only | No | No | {{NEU-10}} |
| Composite plies | Wrong: plies become parts | No | No | {{NEU-11}} |
| JT, QIF, AP242 XML, PRC, U3D | No reader | Mostly | No | {{NEU-12}}, a question |

**Order.** {{NEU-01}}, {{NEU-03}} (the loss code), {{NEU-04}} (the part colour) and {{NEU-11}} correct wrong or silent results. {{NEU-02}}, {{NEU-06}} and {{NEU-07}} complete the PMI of files that are already in the repository, so the saved views, the notes and the annotation kinds need no new test data. {{NEU-05}}, {{NEU-09}} and {{NEU-10}} can follow. {{NEU-08}} can follow in parts.

**Not proposed.** Kinematics, product configurations and inspection planning in STEP stay opaque and reported. I found no public sample files that show a common need. Part 28 XML stays refused, as `docs/formats/step.md` §1 decides.

**Related.** #2515 (link of a sub-assembly to its document), #4496 (3DXML), open items ER-01 and ER-02 in `docs/formats/step-open-items.md`.
