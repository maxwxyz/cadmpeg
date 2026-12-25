# Übergabe an die Projektzentrale

Ziel: `cadmpeg/cadmpeg`. Max hat am 25.12.2026 entschieden, alle Texte zugleich zu veröffentlichen. Bisher ist nichts davon auf GitHub.

Die Texte gelten für `5280e400`. Upstream-main stand bei der Übergabe auf `2a561d66`. Von den genannten Quelldateien hat sich bis dahin nur `crates/cadmpeg-codec-step/src/export.rs` geändert. Die Stelle in Text 01 liegt dort 7 Zeilen weiter oben. Der Text nennt den Commit und stimmt deshalb weiter.

## Vor dem Veröffentlichen

1. Jeden Titel und die Stichwörter live in Issues und PRs suchen. Durchsucht sind bisher nur die Texte unter `prior-texts/`. Gibt es schon ein passendes Issue oder einen PR, den Text dort als Kommentar anbringen und Max nennen.
2. In #233 und #2515 die neuesten Kommentare lesen. Was sich erledigt hat, weglassen.
3. Hat sich der STEP-Codec seit `2a561d66` geändert, die Fundstellen des betroffenen Textes nachsehen.

## Reihenfolge

Die erste Zeile jeder Datei `neu-*.md` und von `00-overview.md` ist der Titel, der Rest ist der Text. Das Repository hat keine Issue-Vorlagen.

| Schritt | Datei | Ziel | Platzhalter |
|---|---|---|---|
| 1 | `neu-01-step-external-files.md` | neues Issue | keine |
| 2 | `neu-02-step-saved-views.md` | neues Issue | keine |
| 3 | `neu-03-persistent-identifiers.md` | neues Issue | keine |
| 4 | `neu-04-step-occurrence-colours.md` | neues Issue | keine |
| 5 | `neu-05-step-user-attributes.md` | neues Issue | keine |
| 6 | `neu-06-step-semantic-notes.md` | neues Issue | keine |
| 7 | `neu-07-pmi-presentation-kind.md` | neues Issue | keine |
| 8 | `neu-08-step-ap242-editions.md` | neues Issue | `{{NEU-03}}` |
| 9 | `neu-09-step-packages.md` | neues Issue | keine |
| 10 | `neu-10-step-validation-values.md` | neues Issue | `{{NEU-02}}` |
| 11 | `neu-11-step-composite-plies.md` | neues Issue | keine |
| 12 | `neu-12-scope-exchange-formats.md` | neues Issue, eine Frage | keine |
| 13 | `00-overview.md` | neues Issue | `{{NEU-01}}` bis `{{NEU-12}}` |
| 14 | `kommentar-233.md` | Kommentar in #233 | keine |
| 15 | `kommentar-2515.md` | Kommentar in #2515 | keine |

Jeden Platzhalter durch die Nummer mit `#` ersetzen, zum Beispiel `#5001`. Zum Schluss prüfen, dass kein `{{` mehr in einem veröffentlichten Text steht.

Nicht veröffentlichen: `BERICHT.md` und diese Datei.

## Danach

Max die Links zu allen 15 Einträgen schicken und nennen, welcher Text weggelassen oder geändert wurde.
