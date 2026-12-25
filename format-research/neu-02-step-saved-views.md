step: read and write saved 3D views

**Problem.** At `5280e400` no saved view of a STEP file reaches CADIR. `reader/drawing.rs:74` starts only from `DRAWING_SHEET_REVISION` and `PRESENTATION_VIEW`. A 3D model with PMI states its views as a `CAMERA_MODEL_D3` in a `DRAUGHTING_MODEL`, named by `MODEL_GEOMETRIC_VIEW`. These records stay opaque.

In the eight AP242 files under `corpus/nist-pmi/step/`:

| File | Cameras | Views the file states | Views in CADIR |
|---|---|---|---|
| `nist_ctc_01_asme1_ap242-e1.stp` | 1 | 1 | 0 |
| `nist_ctc_02_asme1_ap242-e2.stp` | 3 | 3 | 0 |
| `nist_ctc_03_asme1_ap242-e2.stp` | 1 | 1 | 0 |
| `nist_ctc_04_asme1_ap242-e1.stp` | 1 | not stated | 0 |
| `nist_ctc_05_asme1_ap242-e1.stp` | 2 | 10 | 0 |
| `nist_ftc_06_asme1_ap242-e2.stp` | 3 | 3 | 0 |
| `nist_ftc_07_asme1_ap242-e2.stp` | 16 | not stated | 0 |
| `nist_ftc_10_asme1_ap242-e2.stp` | 18 | not stated | 0 |

"Views the file states" is the validation value `number of views`. The PMI in these files is read: the count of presentations equals the stated `number of annotations` in all seven files that state it. The assignment of the annotations to the views is lost. `nist_ftc_07` spreads 53 annotations over 16 views.

**Required result.** Each saved view decodes to one neutral record with name, camera, shown annotations, shown or hidden components, and section planes. The writer emits the same structure for AP242.

**Proposal.**

- Use `DrawingDefinition::View` (`crates/cadmpeg-ir/src/drawings.rs:48` and `:250`). `docs/cadir-v11.md` §8 does not require that a sheet lists a view, and `direction`, `x_direction`, `origin`, `perspective` and the section derivation fit a `CAMERA_MODEL_D3`. A new camera type is not necessary.
- One gap is in the model: `shows` takes a `PmiTarget`, and `PmiTarget::Annotation` (`crates/cadmpeg-ir/src/pmi.rs:101`) names a dimension only. A view must be able to name each annotation that it shows.
- Reuse the camera reading of `reader/drawing.rs` for `CAMERA_MODEL_D3` and `CAMERA_MODEL_D3_MULTI_CLIPPING` in a `DRAUGHTING_MODEL`.
- Take the name from `MODEL_GEOMETRIC_VIEW.name`. Where that is empty, take it from the camera, then from the draughting model. In the corpus files all 24 `MODEL_GEOMETRIC_VIEW` names are empty and the cameras are named `MBD_0`, `MBD_A` and so on.
- The items of the `DRAUGHTING_MODEL` give the shown annotations. Its link to the shape representation gives the shown geometry.
- The extent of the camera window has no member in `View`. Keep that decision or add the member; the practice uses it for the zoom of a view.

**Question.** `docs/cadir-v11.md` §5.11 calls the camera of an arrangement a display setting (Rule N case (c)). A PMI view is more than that: it states which annotations belong together, and the drawing standards for 3D models define it as part of the annotated model. Do you agree that it belongs in the neutral model? The answer also applies to eDrawings, which reports saved views and does not transfer them, to `docs/formats/catia-open-items.md` DI-28, and to `docs/formats/solidcraft-open-items.md` SC-06.

**Acceptance.**

- A decode of the eight files yields 45 views. For the files that state 1 or 3 views, the count equals the stated value.
- `nist_ctc_05` states 10 views and holds 2 cameras. The decode yields 2 views and names the difference.
- `nist_ftc_07` yields 16 views with the camera names, and each view lists its annotations by `PmiId`.
- A STEP to STEP conversion and a second decode keep names, camera frames (approximate equality) and annotation lists.
- `docs/formats/step.md` states the reading.

**Sources.** [CAx-IF Recommended Practices, PMI 4.1](https://www.mbx-if.org/home/wp-content/uploads/2024/06/rec_pracs_pmi_v41.pdf), section 9.4 and Annex D. The files are in the repository.

**Depends on.** The answer to the question above.
