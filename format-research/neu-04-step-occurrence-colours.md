step: a colour on one occurrence also removes the colour of the part

**Problem.** A STEP assembly can colour one occurrence of a part differently from the part itself. The file states the colour of the part in a `STYLED_ITEM`, and the colour of the occurrence in an `OVER_RIDING_STYLED_ITEM` whose style is a `PRESENTATION_STYLE_BY_CONTEXT`:

```
#2707=STYLED_ITEM('',(#2706),#213);
#2714=PRESENTATION_STYLE_BY_CONTEXT((#2713),#2104);
#2715=OVER_RIDING_STYLED_ITEM('',(#2714),#213,#2707);
```

`#213` is the solid and `#2104` is the `CONTEXT_DEPENDENT_SHAPE_REPRESENTATION` of one occurrence. At `5280e400`:

- `#2715` gives up with `record.undecoded`. `docs/formats/step.md` §8, "Styles, colors, and visibility", records that decision: the decoder has no requested presentation context.
- `#2707` is lost as well. `reader/presentation.rs:312-317` collects each overridden style before it is known whether the overriding style transfers, and `:324-327` claims it as typed and skips it. The part has no colour in CADIR. Without `#2715` the same file decodes with the colour of the part.

**Required result.**

1. An override that does not transfer does not remove the style that it overrides.
2. A style whose context is the `CONTEXT_DEPENDENT_SHAPE_REPRESENTATION` of an occurrence decodes to an appearance binding on that placed instance.

**Proposal.**

- Part 1: add a style to `overridden_styles` only when the overriding style has no context, or when its context applies wherever the overridden style applies.
- Part 2: `AppearanceBinding.target` is an `InstanceTarget`, so the neutral model already holds a colour with an occurrence path. A `CONTEXT_DEPENDENT_SHAPE_REPRESENTATION` names one `NEXT_ASSEMBLY_USAGE_OCCURRENCE`. No choice of a context is necessary, because the binding states the context. For nested components the path starts at the definition that holds the occurrence.
- The other members of `style_context_select` keep the present treatment.
- The writer omits a binding with a path (`appearance.binding-instance-omitted`). The same form is its target. This can be a second pull request.

**Acceptance.**

- The form above decodes to two bindings: one on the body with the base colour, one on the body with the path of the first occurrence.
- A style with a `REPRESENTATION` as context still gives `record.undecoded`, and the base colour stays.
- Part 1 alone passes the test for the base colour.

**Sources.** `docs/formats/step.md` §8 with ISO 10303-46; [AP242 Edition 3 EXPRESS](https://www.mbx-if.org/home/mbx/resources/express-schemas/), type `style_context_select`.
