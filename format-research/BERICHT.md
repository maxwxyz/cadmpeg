# Formate in cadmpeg: STEP, PMI, QIF, JT, PRC

Stand: `cadmpeg/cadmpeg` `main` = `5280e400fe0ef3d771f61bdf6344bef65aab291d` vom 25.12.2026, CLI 0.7.16. Alle Aussagen gelten für diesen Commit.

## Ergebnis

- cadmpeg liest und schreibt exakte Geometrie, Baugruppen und semantische PMI in STEP zuverlässig. In den 17 AP242-Dateien von NIST stimmt die Zahl der gelesenen Maße (268) und Bezüge (114) mit der Zahl der Datensätze in den Dateien überein. Nach STEP zu STEP sind die semantischen Zahlen unverändert.
- Die Lücken liegen daneben: externe Teiledateien, gespeicherte Ansichten, dauerhafte Kennungen, Hinweistexte, Einheiten in Attributen, Verpackungen.
- Drei Befunde sind Fehler und keine fehlenden Funktionen: Der Verweis auf eine externe Teiledatei und der Name eines Ankers verschwinden ohne Verlustmeldung. Eine Farbe an einem Exemplar löscht die Farbe des Teils. Faserverbund-Lagen erscheinen als leere Bauteile.
- Für JT ist im NX-Leser viel vorhanden, aber nur für Version 9, nur für Netze und fest mit den NX-Datensätzen verbunden. Für QIF, PRC, U3D und 3D-PDF gibt es nichts.
- Zu keiner der Lücken gab es in den bereitgestellten Issue- und PR-Texten ein eigenes Issue. Vorbereitet sind 12 neue Texte, 2 Kommentare und eine Übersicht.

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
| Farbe je Exemplar (`PRESENTATION_STYLE_BY_CONTEXT`) | Verlust gemeldet; **zusätzlich fällt die Grundfarbe des Körpers weg** (`reader/presentation.rs` 312-327: der überschriebene Stil wird verworfen, bevor feststeht, ob der überschreibende gelesen wird) | ja, `appearance_bindings` mit Exemplarpfad | Verlust gemeldet, `appearance.binding-instance-omitted` | `reader/presentation.rs` 372-376; eigene Datei, Gegenprobe ohne Kontextfarbe | keins | Auflösung je Exemplar |
| Ebenen | erhalten | ja | erhalten, 19 mal `layer.item-without-carrier` | NIST 17 | keins | Einzelfälle |
| Werkstoffname und Dichte | erhalten | ja | Verlust gemeldet, `export/arena.omitted` | `reader/validation/materials.rs` 105-110; `writer/target.rs` 686-730; eigene Datei | [#233](https://github.com/cadmpeg/cadmpeg/issues/233) nennt Attribute und Zeichnungen, Werkstoff nicht | Schreiber |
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

## 2. Bewertung

**STEP-Kern.** Der Leser ist gründlich. Er benennt fast alles, was er nicht versteht. Die 17 NIST-Dateien enthalten 19.343 nicht typisierte Datensätze, und die Verlustmeldungen zählen sie vollständig (19.285 als `opaque`, 58 als `record.undecoded`). Diese Meldungen nennen aber nur den Datensatztyp. Ein Anwender liest darin die Zahl der `PROPERTY_DEFINITION` und erfährt nicht, dass Hinweistexte darunter sind. Deshalb fordern die Texte 05, 06 und 11 benannte Verluste, auch wo der Leser zunächst nichts Neues liest.

**Still verloren** sind nach den Läufen genau zwei Dinge: der Verweis auf externe Teiledateien (Text 01) und Ankernamen (Text 03). Beides widerspricht `AGENTS.md`, wonach jeder Verlustpfad einen Code bekommt. Das ist das stärkste Argument gegenüber den Maintainern.

**Abweichung zwischen Dokumentation und Verhalten.** `docs/format-support.md` 681 sagt, dass externe Verweise übertragen werden. Das trifft nicht zu.

**Geschrieben wird weniger als gelesen.** Benutzerattribute, Verwaltungsdaten, Werkstoff und Dichte werden gelesen und nicht geschrieben. Bei Attributen ist die Meldung nur `info`, also läuft auch eine Umwandlung mit `--reject-lossy-floor warning` durch. Das gehört in das offene Issue #233 und steht im Kommentar dazu.

**Befunde nur aus Dateien außerhalb von `corpus/`** (in den englischen Texten nicht genannt):

- `nist_stc_06` und `nist_stc_07` (Ed. 3): 100 Platzhalter-Darstellungen ohne Grafik fehlen nach STEP zu STEP, gemeldet mit `pmi.annotation-not-written` (82 auf 42 und 102 auf 42).
- `nist_stc_06`: `check` scheitert, weil die Datei Fläche 0 und Volumen 0 als Prüfwerte angibt. Der Befund von cadmpeg ist richtig, die Datei ist fehlerhaft.
- `nist_ftc_08` (Ed. 1, tesselliert): 273 mal `tessellation.item-body-unresolved`.
- 5 AP203-Dateien mit gezeichneten PMI: 141 Darstellungen gelesen, 8 Kameras und 13 Zeichenmodelle `opaque`.

**Abweichung zu einer früheren Zählung.** Der Text zu scx 436 nennt 102 Bezüge und 267 Maße in denselben Dateien. Ich zähle in den Dateien 114 `DATUM` und 268 Maßdatensätze, und cadmpeg liest genau so viele. Vermutlich zählt der andere Text gemeinsame Bezüge anders. Das habe ich nicht weiter verfolgt.

## 3. Reihenfolge und Aufwand

Aufwand relativ: klein = ein PR in einem Modul, mittel = mehrere Module oder eine CADIR-Änderung mit neuen Goldens, groß = mehrere PRs.

| Text | Spezifikation | Freie Testdateien | CADIR-Änderung | Aufwand |
|---|---|---|---|---|
| 01 Externe Teiledateien | CAx-IF External References 3.1, frei | keine gefunden, selbst schreiben | keine für Blattteile, offen für Unterbaugruppen (#2515) | mittel |
| 02 Gespeicherte Ansichten | CAx-IF PMI 4.1 | Korpus, 45 Ansichten | klein: `shows` muss jede Anmerkung nennen können | mittel |
| 03 Anker und UUIDs | Part 21 Ed. 3, CAx-IF Persistent IDs 1.8, EXPRESS Ed. 4, frei | keine gefunden, selbst schreiben | neuer Datensatz | Verlustcode klein, Rest mittel |
| 04 Farbe je Exemplar | `step.md`, EXPRESS | selbst schreiben | keine | klein |
| 05 Benutzerattribute | CAx-IF User Defined Attributes 1.8 | Korpus, 54 Werte mit Einheit | Attributwert mit Einheit | mittel |
| 06 Hinweistexte | CAx-IF PMI 4.1 | Korpus, 46 Hinweise | klein oder keine | klein bis mittel |
| 07 Art der Darstellung | CAx-IF PMI 4.1, Unicode Strings 1.0 | Korpus, 358 Darstellungen; Rauheit und Schweißen nicht enthalten | ein Feld | klein, aber alle Goldens |
| 08 AP242 Ed. 3 und 4 | EXPRESS-Schemas, frei | Ed. 3 im NIST-Archiv, Ed. 4 keine | Netz-Flächen ohne exakte Fläche | Ed. 3 klein, Ed. 4 mittel bis groß |
| 09 Verpackungen | CAx-IF File Compression 1.3 | selbst schreiben | keine | klein bis mittel |
| 10 Prüfwerte | CAx-IF GVP 4.6, PMI 4.1 | Korpus für Anmerkungen und Ansichten | neue Größen und Ziele | mittel |
| 11 Verbundlagen | CAx-IF Composite 4.4 | keine unter klarer Lizenz | keine | klein |
| 12 Weitere Formate | siehe Abschnitt 4 | siehe Abschnitt 4 | je Format | Frage |

Empfohlene Reihenfolge der Bearbeitung: 01, 03, 04 und 11 (Fehler mit kleinem oder mittlerem Aufwand), dann 02, 06 und 07, danach der Rest. Max hat am 25.12.2026 entschieden, alle Texte zugleich zu veröffentlichen. Der Ablauf steht in `UEBERGABE.md`.

## 4. JT, QIF, PRC, 3D-PDF

**JT, wiederverwendbar aus dem NX-Leser** (`crates/cadmpeg-codec-nx/src/`):

| Baustein | Ort | Zustand |
|---|---|---|
| Int32-Pakete, Bitlängen- und Arithmetikcode, Prädiktoren, Normalen, Farben, Texturkoordinaten | `jt.rs` (1115 Zeilen) | direkt nutzbar |
| Topologisch komprimierte Netze | `jt_topology.rs` (684 Zeilen) | direkt nutzbar |
| Kopf, Inhaltsverzeichnis, Segmente, zlib | `native/display_jt.rs` (5669 Zeilen) | nutzbar nach Herauslösen aus den NX-Datensätzen |
| Szenengraph, Transformationen, Werkstoffe, Eigenschaften | `native/display_jt.rs` und Untermodule | wie oben |
| XT-B-Rep | `crates/cadmpeg-parasolid` | liest Parasolid-Daten bereits; Anschluss an JT-Segmente fehlt |

Es fehlen: LZMA-Segmente (`lzma-rs` ist schon Abhängigkeit des Arbeitsbereichs), Netzkopf der Version 10, Big Endian (`display_jt.rs` 410 lehnt ab), andere Netzarten als Dreiecksstreifen, PMI- und Metadatensegmente, JT-B-Rep. Ob der Code JT-Dateien außerhalb von NX tatsächlich liest, ist nicht geprüft: Es fehlt eine freie JT-Datei.

**JT, Versionen.** Die freie Siemens-Referenz beschreibt 10.6. Version 9.5 steht in ISO 14306:2012 (kostenpflichtig). `siemens_nx.md` beschreibt die JT-Teile der Version 9 und nennt dafür keine externe Quelle. Woher diese Kenntnis stammt, habe ich nicht geklärt.

**QIF.** QIF 3.0 ist ISO 23952:2020. Beispiele und Bindungen liegen unter Boost Software License 1.0 (`LICENSE.md` im Repository `qif-community` gelesen). QIF 4.0 wird auf qifstandards.org genannt. Dass es noch ein Entwurf ist, steht nur in einem früheren Text und ist nicht nachgeprüft. Aufwand für einen PMI-Leser: mittel.

**PRC, U3D, 3D-PDF.** PRC nur über ISO 14739-1 (kostenpflichtig). U3D über ECMA-363 (frei). Beides braucht zusätzlich einen PDF-Leser. Nutzen für ein Werkzeug, das Konstruktionshistorie überträgt: gering. Empfehlung: nicht verfolgen.

## 5. Was cadmpeg übernimmt und was in scx bleibt

- **SolidCraft liest und schreibt STEP nur über den eigenen Kern** (solidcraft 24813, RFC 0021). Die STEP-Texte hier nützen SolidCraft also nicht direkt. Sie nützen allen, die cadmpeg als Umwandler verwenden, und als zweite, unabhängige Auswertung derselben Dateien.
- **In scx bleiben** STEP mit PMI (scx 417 bis 430), Verbundlagen (435) und alles, was einen Geometriekern braucht: Vernähen, Heilen, Volumenprüfung an exakten Körpern.
- **cadmpeg übernimmt sinnvoll** JT und die AP242-XML-Struktur, wenn die Maintainer zustimmen. In scx sind ein JT-Leser und -Schreiber abgelehnt und PRC zurückgestellt. cadmpeg hat dagegen den NX-Code und den Parasolid-Leser. SolidCraft könnte JT dann über dieselbe Grenze nutzen wie FreeCAD, Rhino, OpenUSD und IGES.
- **QIF** passt fachlich in beide Projekte. Die Zuordnung hängt davon ab, wer die PMI braucht. Für SolidCraft liegt sie bei scx 434.
- **Nicht vorgeschlagen:** Fertigungs- und Qualitätsdaten in STEP (AP238, Prüfplanung), Kinematik, Konfigurationen. Es fehlen öffentliche Dateien, und der Leser meldet diese Datensätze bereits.

## 6. Lizenzen und Herkunft

| Quelle | Lage | Risiko |
|---|---|---|
| CAx-IF/MBx-IF-Empfehlungen | frei herunterladbar, eigenes Copyright | gering, verlinken und nicht kopieren |
| EXPRESS- und XML-Schemas von ISO und MBx-IF | frei abrufbar | nicht ins Repository übernehmen, solange die Lizenz nicht geklärt ist |
| NIST-Dateien | gemeinfrei | keins |
| JT File Format Reference 10.6 | frei, aber mit eigenen Bedingungen: Programme erlaubt, Copyright-Hinweis verlangt, Kopien des Dokuments und das Einbetten von JT in andere Formate untersagt, Patente ausgenommen | mittel. `LEGAL.md` verlangt "public and unrestricted". Der Dekodierquelltext im Anhang darf nach meiner Lesart nicht benutzt werden. Klärung durch die Maintainer nötig |
| JT-Patente | die Referenz verweist auf eine eigene Patentklarstellung von Siemens, die ich nicht gelesen habe | offen, keine Rechtsberatung |
| ISO 14306, ISO 14739-1 | kostenpflichtig | Prüfer können Aussagen nicht nachlesen |
| PRC-Beschreibung von 2008 | als proprietär gekennzeichnet | nicht verwenden |
| QIF-Beispiele | Boost 1.0 | gering |

Ich habe die JT-Referenz zur Prüfung der Bedingungen, der Segmenttabelle und der Kompression geöffnet. Aus dem Anhang mit Quelltext habe ich nichts gelesen oder übernommen. Wer später JT-Code für cadmpeg schreibt, muss die Herkunftserklärung selbst abgeben können.

## 7. Eigene Entscheidungen und nicht Geprüftes

**Entscheidungen**

- JT, QIF, AP242-XML, PRC und U3D stehen in einem gemeinsamen Text als Frage (12), nicht als fünf Issues. #4496 zu 3DXML fragt dasselbe und ist ohne Antwort.
- Kein Kommentar zu #4496, weil er nur auf Text 12 verweisen würde. Nach dem Veröffentlichen von 12 lohnt ein kurzer Verweis dort.
- Attribute, Werkstoff und Dichte beim Schreiben kommen als Kommentar zu #233 und nicht als neues Issue.
- Platzhalter-Darstellungen, die beim Schreiben fehlen, stehen nur hier. Der Beleg liegt in Dateien außerhalb von `corpus/`, und der Verlust ist gemeldet.
- `default_tolerance_table` (Allgemeintoleranzen) hat keinen eigenen Text. Der Verlust ist gemeldet, und es gibt keine freie Datei damit.
- In `00-overview.md` sowie in den Texten 08 und 10 stehen Platzhalter der Form `{{NEU-01}}` für die späteren Issue-Nummern.
- Die Texte bleiben auf dem Stand `5280e400`. Upstream-main steht inzwischen auf `2a561d66` (vier Commits weiter). Von den genannten Quelldateien hat sich nur `crates/cadmpeg-codec-step/src/export.rs` geändert. Die Stelle in Text 01 liegt dort 7 Zeilen weiter oben. Die Läufe habe ich auf dem neuen Stand nicht wiederholt.

**Nicht geprüft**

- Die Testsammlung von cadmpeg wurde nicht ausgeführt. Tests sind nur gelesen und benannt.
- Gebaut wurde nur die CLI mit dem STEP-Codec. Aussagen über NX, eDrawings, PVZ, CATIA und andere Codecs stammen aus Code und Dokumentation.
- Kein anderes Programm hat die geschriebenen STEP-Dateien gelesen. Die Prüfung des Schreibens beruht auf dem erneuten Lesen mit cadmpeg.
- `cadmpeg/corpus` war nicht zugänglich. Der Zugriff wurde abgelehnt. Dort können Dateien liegen, die einzelne Lücken schon belegen.
- Issues und PRs habe ich nur in den bereitgestellten Texten durchsucht, nicht live. Die PR-Liste enthält die letzten 1500 Einträge. Vor dem Veröffentlichen bitte jeden Titel noch einmal auf GitHub suchen.
- Die Git-Historie der Arbeitskopie umfasst nur 50 Commits. Ältere Entscheidungen sind nur über die Dokumentation belegt.
- Für AP242 Ed. 4, Anker, externe Teiledateien, Exemplarfarben, Verbundlagen und Verpackungen gibt es nur selbst geschriebene Minimaldateien. Sie folgen den genannten Empfehlungen, sind aber nicht mit einem Schemaprüfer geprüft. Dateien aus CAD-Programmen können anders aussehen.
- Die Seite von ISO zu ISO 14739-1 ließ sich nicht abrufen (HTTP 403). Der Link stammt aus einem früheren Text. Ob es eine zweite Ausgabe gibt, ist unbestätigt.

## 8. Offene Fragen

1. **Will SolidCraft JT über cadmpeg beziehen?** Empfehlung: ja, aber erst nach der Antwort auf Text 12. Ohne Zusage der Maintainer lohnt keine Vorarbeit.
2. **Ist die JT-Referenz von Siemens unter `LEGAL.md` zulässig?** Empfehlung: den Maintainern überlassen und bis dahin keinen JT-Code auf ihrer Grundlage schreiben.
3. **Gehören gespeicherte Ansichten in das neutrale Modell?** `cadir-v11.md` 1675 behandelt die Kamera einer Anordnung als Anzeigeeinstellung. Empfehlung: ja, weil eine PMI-Ansicht festlegt, welche Anmerkungen zusammengehören. Die Frage steht in Text 02.
4. **Wer reicht Testdateien ein?** Für externe Teiledateien, Exemplarfarben und Rauheits- oder Schweißsymbole wären kleine CC0-Dateien aus FreeCAD oder einem anderen Programm hilfreich. Empfehlung: zwei bis drei Dateien von dir, jeweils unter 1 MiB, mit den Angaben aus `corpus/README.md`.

## 9. Texte

| Datei | Inhalt |
|---|---|
| `UEBERGABE.md` | Ablauf für das Veröffentlichen |
| `00-overview.md` | Übersichts-Issue mit Tabelle und Reihenfolge |
| `kommentar-233.md` | STEP-Schreiber: Attribute fehlen weiter, Meldung nur `info`, Werkstoff und Dichte ergänzen |
| `kommentar-2515.md` | STEP hat denselben Fall, Votum für ein Verweisfeld |
| `neu-01-step-external-files.md` | Verweis auf externe Teiledateien |
| `neu-02-step-saved-views.md` | Gespeicherte 3D-Ansichten |
| `neu-03-persistent-identifiers.md` | Anker und UUIDs |
| `neu-04-step-occurrence-colours.md` | Farbe an einem Exemplar löscht die Teilefarbe |
| `neu-05-step-user-attributes.md` | Attribute mit Einheit und an Flächen, Kanten, Exemplaren |
| `neu-06-step-semantic-notes.md` | Semantische Hinweistexte |
| `neu-07-pmi-presentation-kind.md` | Art der Darstellung, Rauheits- und Schweißsymbole |
| `neu-08-step-ap242-editions.md` | AP242 Ed. 4 und Belege für Ed. 3 |
| `neu-09-step-packages.md` | `.stpZ`, `.stpA`, Erkennung des Domain Models |
| `neu-10-step-validation-values.md` | Zählwerte für Baugruppe, Anmerkungen, Ansichten |
| `neu-11-step-composite-plies.md` | Verbundlagen nicht als Bauteile |
| `neu-12-scope-exchange-formats.md` | Frage zu JT, QIF, AP242-XML, PRC und U3D |

## 10. Quellen

[Empfehlungen der MBx-IF](https://www.mbx-if.org/home/cax/recpractices/), [EXPRESS-Schemas](https://www.mbx-if.org/home/mbx/resources/express-schemas/), [XML-Schemas](https://www.mbx-if.org/home/mbx/resources/xsd-schemas/), [EXPRESS AP242 Ed. 4](https://standards.iso.org/iso/ts/10303/-442/ed-7/tech/express/mim_lf.exp), [NIST-STEP-Dateien](https://www.nist.gov/document/nist-pmi-step-files), [JT Open mit der JT-Referenz](https://www.siemens.com/en-us/products/plm-components/jt/jt-open-program/), [QIF](https://qifstandards.org/), [QIF-Beispiele](https://github.com/QualityInformationFramework/qif-community), [ECMA-363](https://ecma-international.org/wp-content/uploads/ECMA-363_4th_edition_june_2007.pdf), [ISO 14739-1](https://www.iso.org/standard/54948.html). Die Einzeldokumente sind in den Texten verlinkt.
