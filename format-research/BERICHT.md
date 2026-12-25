# Formate in cadmpeg: STEP, PMI, QIF, JT, PRC

Stand: `cadmpeg/cadmpeg` `main` = `5280e400fe0ef3d771f61bdf6344bef65aab291d` vom 25.12.2026, CLI 0.7.16. Alle Aussagen gelten für diesen Commit.

## 1. Tabelle

Lesart der Spalten "Lesen" und "Schreiben":

- **erhalten**: der Wert steht typisiert in CADIR (Lesen) oder in der Zieldatei (Schreiben).
- **Verlust gemeldet**: der Wert fehlt, ein Verlustcode nennt ihn. Nicht typisierte STEP-Datensätze bleiben als `opaque` mit `step/decode.opaque-record-preserved` (warning) im CADIR-Dokument und fallen beim Schreiben mit `export/source.dropped` (warning) weg.
- **still verloren**: der Wert fehlt, und kein Verlustcode nennt ihn.

Pfade ohne Präfix liegen unter `crates/cadmpeg-codec-step/src/`. "Eigene Datei" ist eine selbst geschriebene Minimaldatei. "Korpus" sind die 8 AP242-Dateien unter `corpus/nist-pmi/step/`. "NIST 17" sind alle 17 AP242-Dateien aus dem NIST-Archiv, das `corpus/nist-pmi/README.md` nennt.

### 1.1 STEP: Ausgaben und Verpackung

| Teilbereich | Lesen | In CADIR abbildbar | Schreiben | Geprüft womit | Issue/PR | Was fehlt |
|---|---|---|---|---|---|---|
| AP203 Ed. 1/2, AP214 | erhalten | ja | alle drei als Ziel wählbar | Register `format-support.md` 651 ff., Goldens `ap203_sheet`, `ap214_sheet`; 11 AP203-Dateien des NIST-Archivs ohne Fehler gelesen | keins offen | nichts Wesentliches |
| AP242 Ed. 1 und 2 | erhalten | ja | erhalten, `options.rs` 73-86 | `integration_tests/nist_pmi_conformance.rs` (9 Tests), NIST 17 | keins offen | siehe PMI und übrige Daten |
| AP242 Ed. 3 | gelesen, Register nur `detected` | ja | als Ziel wählbar, `verified` | Offener Punkt ER-02; 4 öffentliche Ed.-3-Dateien (NIST stc_06 bis stc_09) gelesen, 3 bestehen `check`, stc_06 scheitert zu Recht, weil die Datei Fläche 0 und Volumen 0 angibt | nur ER-02 | Fixture, Golden und Bewertung |
| AP242 Ed. 4 | gelesen als `step:unknown` mit dem Vokabular von Ed. 3 und `source.dialect-unverified`; neue Elemente bleiben `opaque` | teilweise | kein Ziel | `dialect.rs` 250-258; eigene Datei `442 7 1 4`; EXPRESS-Vergleich Ed. 3 gegen Ed. 4 | nur ER-01 | Zeile, Schemavariante, Tessellations-B-Rep, UUIDs |
| `.stpZ` mit Wurzel `ISO-10303.p21` | erhalten | entfällt | Ziel `.stpz` wird abgelehnt | `archive.rs` 16, 76; eigene Datei | keins | Ausgabe |
| `.stpZ` nach CAx-IF (ZIP mit einer `.stp`, gzip) | abgelehnt, "not the expected format" bzw. "unrecognized format" | entfällt | nein | eigene Dateien | keins | Erkennung |
| `.stpA` (mehrere Dateien, `stpa.ini`) | abgelehnt | ja, als Decode Set | nein | eigene Datei | keins | Archivwurzel aus `stpa.ini` |
| `.stpx`, BO-Modell (AP242 Ed. 1) | typisiert abgelehnt, `step:ap242-bo-model-xml` | ja | nein | `codec.rs` 743-758; eigene Datei | keins | bewusste Entscheidung, `step.md` 116 |
| `.stpx`, Domain Model (AP242 Ed. 2 und neuer), `.stpxZ` | abgelehnt mit "unrecognized format", **ohne Formatnamen** | ja (Produkte, Exemplare, Dokumente) | nein | eigene Dateien, Namensraum `-4442` | keins | erst Erkennung, dann Leser |
| Part 28 XML | typisiert abgelehnt, `step:part28-xml` | entfällt | nein | `dialect.rs` 100-121; eigene Datei | keins | nichts, Entscheidung steht in `step.md` 116 ff. |
| Part 21 Ed. 3 ANCHOR | Verweise auf Anker werden aufgelöst; der Ankername selbst ist **still verloren** | nein | nein, Name fehlt ohne Meldung | `parse/tests/anchors.rs`; eigene Datei mit UUID-Anker auf einer Fläche: 0 Treffer in CADIR, kein Verlustcode | keins | dauerhafte Namen in CADIR |
| Part 21 Ed. 3 REFERENCE | lokal und im Archiv aufgelöst, extern nur Berichtsnotiz | teilweise | nein | `archive.rs` 156 ff., `archive/tests.rs` | keins | siehe externe Dateien |
| Part 21 Ed. 3 SIGNATURE | Bytes werden behalten, `reader/mod.rs` 793-800, Signatur wird nicht geprüft | nein | nein, eine neue Datei hätte ohnehin eine ungültige Signatur | Code gelesen, nicht ausgeführt | keins | kein Vorschlag |

### 1.2 PMI in STEP

| Teilbereich | Lesen | In CADIR abbildbar | Schreiben | Geprüft womit | Issue/PR | Was fehlt |
|---|---|---|---|---|---|---|
| Semantische Maße | erhalten, 268 in NIST 17 | ja | erhalten, nach STEP zu STEP wieder 268 | `nist_pmi_conformance.rs`, `reader/pmi/tests/`, `writer/tests/pmi/` | [#4886](https://github.com/cadmpeg/cadmpeg/pull/4886) und Vorgänger, gemergt | Zahlenformat (`VALUE_FORMAT_TYPE_QUALIFIER`) bleibt `opaque` |
| Form- und Lagetoleranzen | erhalten, 362 | ja | erhalten, 362 | wie oben | keins offen | Ed.-4-Zusätze (`GEOMETRIC_TOLERANCE_RELATED_TO_EDGE` u. a.) |
| Bezüge, Bezugssysteme | erhalten, 114 und 122 | ja | erhalten | wie oben | keins offen | nichts Wesentliches |
| Bezugsstellen | erhalten, 21 | ja | erhalten, 21 | `reader/pmi/tests/datum_targets.rs` | keins offen | 8 Parameter mit `pmi.datum-target-parameter-unread` |
| Gezeichnete PMI | erhalten, 900 Darstellungen | ja | 800 von 900; 100 Platzhalter ohne Grafik in zwei Ed.-3-Dateien fehlen mit `pmi.annotation-not-written` | NIST 17, `writer/tests/pmi/presentations.rs` | keins | Platzhalter schreiben |
| Art der Darstellung (Position, Rauheit, Schweißen, Hinweis) | Verlust gemeldet: `pmi.presentation-element-omitted`, im Korpus bei allen 358 Darstellungen | **nein**, `PresentationForm` (`crates/cadmpeg-ir/src/pmi.rs` 860) nennt keine Art | nein | Korpus | keins | Feld für die Art |
| Oberflächenangaben, Schweißsymbole, Kantenzustand | nur als gezeichnete Grafik ohne Art | **nein** | nur Grafik | Codesuche | keins | Typen in CADIR oder mindestens Art und Unicode-Text |
| Semantische Texte (`semantic text`) | `opaque`, Verlust nur je Datensatztyp gemeldet, nicht als Hinweis; 46 im Korpus, zum Beispiel `4X R0.15 MAX` an einer Flächengruppe | teilweise (`PresentationForm::Note`, gedacht für gezeichnete Hinweise) | nein | Korpus; `reader/user_attributes.rs` 24, 151 überspringt sie mit Verweis auf den PMI-Leser, der sie nicht liest | keins | Leser und Schreiber |
| Allgemeintoleranzen | `DEFAULT_TOLERANCE_TABLE` nicht gelesen, bleibt `opaque` | ja, `crates/cadmpeg-ir/src/products/general_tolerance.rs` | Verlust gemeldet, `export/general_tolerance.dropped`; die Klasse am Einzelmaß (`Tolerance::General`) fällt mit weg | `integration_tests/general_tolerance.rs`; Codesuche | keins | Leser und Schreiber |
| Gespeicherte Ansichten | `opaque`, Verlust gemeldet; 45 Kameras und 24 `MODEL_GEOMETRIC_VIEW` im Korpus, 0 Ansichten in CADIR | weitgehend ja, `View` in `crates/cadmpeg-ir/src/drawings.rs` 250 | nur 2D-Zeichnungsansichten | `reader/drawing.rs` 74 liest nur `PRESENTATION_VIEW` und `DRAWING_SHEET_REVISION`; Korpus | keins | Leser und Schreiber für 3D-Ansichten |
| Bezug zu Flächen, Kanten, Baugruppenteilen | erhalten; 34 `pmi.aspect-unresolved` in NIST 17 | ja | erhalten | `reader/pmi/tests/associations.rs`, `aspect_scope.rs` | [#3390](https://github.com/cadmpeg/cadmpeg/pull/3390), gemergt | Einzelfälle |

### 1.3 Übrige STEP-Daten

| Teilbereich | Lesen | In CADIR abbildbar | Schreiben | Geprüft womit | Issue/PR | Was fehlt |
|---|---|---|---|---|---|---|
| Baugruppen in einer Datei | erhalten | ja | erhalten | `reader/product/tests.rs` (38), `writer/tests/products.rs` (33) | keins offen | nichts Wesentliches |
| Externe Teiledateien (CAx-IF External References) | **still verloren**: Dateiname nur als Berichtsnotiz, Definition ist `Embedded` ohne Körper | ja, `Storage::External` (`crates/cadmpeg-ir/src/products.rs` 316-378), vom STEP-Leser nie gesetzt | **still verloren** aus STEP; aus anderen Quellen fallen die Exemplare mit `occurrence.external-product` weg (`export.rs` 2728-2775) | eigene Datei; `reader/dependencies/tests.rs` (12), Fixture `ap242_external_documents.p21` | verwandt [#2515](https://github.com/cadmpeg/cadmpeg/issues/2515) (SLDPRT) | Leser, Schreiber |
| Konfigurationen | `opaque`, Verlust gemeldet | ja, `design` | nein | eigene Datei | keins | geringe Verbreitung, niedrig |
| Farben | erhalten | ja | erhalten | Korpus, `reader/presentation/` | keins | siehe nächste Zeile |
| Farbe je Exemplar (`PRESENTATION_STYLE_BY_CONTEXT`) | Verlust gemeldet; **zusätzlich fällt die Grundfarbe des Körpers weg** (`reader/presentation.rs` 315-331: der überschriebene Stil wird verworfen, bevor feststeht, ob der überschreibende gelesen wird) | ja, `appearance_bindings` mit Exemplarpfad | Verlust gemeldet, `appearance.binding-instance-omitted` | `reader/presentation.rs` 372-376; eigene Datei, Gegenprobe ohne Kontextfarbe | keins | Auflösung je Exemplar |
| Ebenen | erhalten | ja | erhalten, 19 mal `layer.item-without-carrier` | NIST 17 | keins | Einzelfälle |
| Werkstoff und Masse | erhalten | ja | Verlust gemeldet, `export/arena.omitted` | `reader/validation/materials.rs` 105-110; `writer/target.rs` 686-730; eigene Datei | [#233](https://github.com/cadmpeg/cadmpeg/issues/233) nennt Attribute und Zeichnungen, Werkstoff nicht | Schreiber |
| Benutzerattribute am Teil, Text und Zahl | erhalten | ja | Verlust gemeldet, nur `info`: `attribute.source-record-not-written` | `integration_tests/user_attributes.rs`; eigene Datei | [#233](https://github.com/cadmpeg/cadmpeg/issues/233) | Schreiber |
| Benutzerattribute mit Einheit | Verlust gemeldet, `user-attribute.unread`, 54 im Korpus | nein, Attributwert ohne Einheit | nein | `reader/user_attributes.rs` 30, 323 | keins | Einheit im Attributwert |
| Benutzerattribute an Flächen, Kanten, Exemplaren | nur `opaque`, ohne `user-attribute.unread` | ja, Attributziel ist eine Entität | nein | eigene Dateien | keins | Leser |
| Prüfwerte Volumen, Fläche, Schwerpunkt je Teil | erhalten und verglichen | ja | erhalten | `integration_tests/validation_properties.rs` (10), eigene Datei mit falschem Volumen wird erkannt | keins | je Fläche wird nicht verglichen |
| Prüfwerte Baugruppe, PMI, Text | `opaque`, Verlust gemeldet; falsche Teilezahl fällt nicht auf; `nist_ctc_05` nennt 10 Ansichten und hat 2 Kameras | nein | nein | eigene Dateien | keins | Leser und Vergleich |
| Tessellierte Geometrie bis Ed. 3 | erhalten; Netz ohne Körperbezug bleibt am Teil, 273 mal `tessellation.item-body-unresolved` in einer Datei | ja | erhalten | `integration_tests/tessellated_parts.rs`, NIST 17 | keins | Netz als einzige Form eines Teils |
| Tessellations-B-Rep (Ed. 4) | Netze gelöst vom Körper, Rest `opaque`, Verlust gemeldet | teilweise, `Face.surface` ist Pflicht (`crates/cadmpeg-ir/src/topology.rs` 708) | nein | eigene Datei | keins | Leser |
| Faserverbund-Lagen | **falsch**: Lagen erscheinen als Bauteile, Zuordnung mit `record.unreadable` (error) | nein | nein | eigene Datei nach CAx-IF Composite 4.4 | keins | Lagen als eigene Art, zunächst nicht als Teil |
| Kinematik | `opaque`, Verlust gemeldet | ja, `articulations` | nein | eigene Datei | keins | niedrig |
| `ID_ATTRIBUTE` | `opaque`, Verlust gemeldet; 1520 im Korpus | nein | nein | Korpus | keins | geringe Dringlichkeit: die Werte im Korpus (`SA #93 on entity #85`) gelten nur innerhalb der Datei und sind nicht dauerhaft |
| Dauerhafte Kennungen: UUIDs in Ed. 4 | `opaque`, Verlust gemeldet | nein | nein | eigene Datei | keins | siehe ANCHOR |
| Verwaltungsdaten (Freigaben, Personen, Daten) | erhalten als Quellattribute | ja | Verlust gemeldet, `info` | `reader/management.rs` | [#4886](https://github.com/cadmpeg/cadmpeg/pull/4886) | Schreiber, Teil von #233 |
| Fertigungs- und Qualitätsdaten (AP238, AP242 Prüfplanung) | nicht typisiert, `opaque` | Prozessebene in CADIR vorhanden, für STEP nicht genutzt | nein | Codesuche, keine Datei | keins | kein Vorschlag, siehe Abschnitt 5 |

### 1.4 QIF, JT, PRC, 3D-PDF

| Format | Lesen | Schreiben | Vorhandener Code | Issue/PR | Lage |
|---|---|---|---|---|---|
| QIF 3/4 | nein | nein | keiner | keins | Schema öffentlich, Beispiele öffentlich |
| JT eigenständig | nein | nein | JT-Anzeigedaten in NX-Dateien: `crates/cadmpeg-codec-nx/src/jt.rs`, `jt_topology.rs`, `native/display_jt.rs` | keins | teilweise wiederverwendbar, siehe Abschnitt 4 |
| PRC | nein | nein | keiner | keins | Norm kostenpflichtig |
| U3D | nein | nein | keiner | keins | ECMA-363 frei |
| 3D-PDF | nein | nein | kein PDF-Leser | keins | nur mit PRC oder U3D sinnvoll |
