# Änderungsprotokoll

Alle bemerkenswerten Änderungen an diesem Projekt stehen in dieser Datei.

Das Format folgt [Keep a Changelog](https://keepachangelog.com/de/1.1.0/), die Versionsnummern
folgen der [Semantischen Versionierung](https://semver.org/lang/de/). Die Datei wird von Hand
gepflegt, und jede Veröffentlichung bekommt einen Eintrag.

## [Unveröffentlicht]

## [0.2.0] - 2026-12-07

### Hinzugefügt

- **`bb_invoices_create_draft` setzt ein Zahlungsziel (`due_days`).** Die Spezifikation führt das
  Feld beim Entwurf nicht, die API nimmt es aber an; der Entwurf zeigte im Live-Test vom
  2026-11-26 „Zahlungsziel 14 Tage“ (Befund L9). Auf Entscheidung des Projektinhabers führt das
  Werkzeug es als belegte Ausnahme: Das Feld trägt seinen Befund, die Beschreibung sagt „live
  belegt“, und die Registerprüfung P3 lässt solche Felder nur über eine ausdrückliche
  Ausnahmeliste zu.

- **Discovery-Modus als zweite Betriebsart (`BB_MCP_TOOL_MODE`).** Die Vorgabe bleibt
  `direct`: Der Server meldet jedes Endpunktwerkzeug einzeln an. Mit `discovery` meldet er
  stattdessen fünf Gatewaywerkzeuge an (`bb_tools_discover`, `bb_tools_describe`,
  `bb_tools_invoke_read`, `bb_tools_invoke_write`, `bb_tools_invoke_destructive`) und führt
  die Endpunktwerkzeuge über sie aus; die Bündel bleiben in beiden Modi direkt nutzbar. Der
  Einrichtungsassistent trägt `discovery` für Cursor, Windsurf, Cline und LM Studio ein, für
  Claude Desktop, Claude Code, Codex und VS Code setzt er nichts. `bbutler-mcp doctor` und
  `bbutler-mcp print-config` nennen die aktive Betriebsart; das `.mcpb`-Bundle führt sie als
  Feld „Betriebsart" mit der Vorgabe `direct`. Gemessen: 967 Token für die fünf
  Gatewaydefinitionen statt 53.228 für die 61 Endpunktwerkzeuge; eigene Grenzen von 1.100 Token
  für die Gatewaydefinitionen und 1.000 für die Übersicht von `bb_tools_discover` (gemessen
  768), die Grenze der Serverbeschreibung (2.100) gilt in beiden Betriebsarten.

- **Der wöchentliche Lauf `drift.yml` gleicht die eingecheckte Spezifikationsdatei mit der
  Live-Spezifikation des Anbieters ab** (`pnpm check-spec-drift`). Anlass: BuchhaltungsButler
  hat die Spezifikation geändert, sieben neue Pfade und geänderte Parameter, ohne die
  Versionsnummer 1.9.1 zu erhöhen. Ein Vergleich der Versionsnummer allein fand das nicht. Der
  Schritt nennt neue, entfernte und geänderte Pfade und Datentypen und läuft auch, wenn ein
  Schritt davor gescheitert ist.
- **Sieben neue Werkzeuge für die Endpunkte der Spezifikation vom 2026-11-22**:
  `bb_payment_accounts_update`, `bb_invoices_create_correction` (Rechnungskorrektur einer
  Ausgangsrechnung), `bb_payment_accounts_delete`, `bb_creditors_delete`, `bb_debtors_delete`,
  `bb_postingaccounts_delete` und `bb_transactions_delete`. Der Server führt damit 61
  Endpunktwerkzeuge. Alle sieben schreiben und sind nicht live aufgerufen; ihre Beschreibungen
  nennen die Bedingungen der Spezifikation, etwa dass `/transactions/delete` in einem
  revisionssicheren Konto ein Storno anlegt.
- **One-Stop-Shop an den sechs Buchungswerkzeugen.** Sechs neue Steuerschlüssel `vat_oss_*`
  (29 statt 23) und je Buchung bzw. Position die Felder `oss_origin_country`,
  `oss_destination_country` und `oss_vat_rate`. Die neue Kreuzprüfung Q10 verlangt die Länder
  bei jedem OSS-Schlüssel und den Satz außer bei `vat_oss_deli_eude_19`, und sie weist OSS-Werte
  ab, die die API stillschweigend verwerfen würde. Die Resource `bb://vat-keys` erklärt die
  Schlüssel.

### Behoben

- **Der Release-Schritt von `publish.yml` übersteht einen Serverfehler von GitHub.** Bei v0.1.2
  antwortete die Release-Schnittstelle am 2026-09-15 mit HTTP 500; Lauf und Deployment `npm`
  blieben rot, obwohl `npm publish` gelungen war und Release und Bundle danach vorlagen. Der
  Schritt versucht es jetzt bis zu dreimal und lädt, wenn das Release schon steht, nur das Bundle
  nach, statt ein zweites anzulegen.

- **`bb_debtors_update`, `bb_creditors_update` und `bb_postingaccounts_update` meldeten eine
  erfolgreiche Änderung als Fehler.** Das Ausgabeschema der drei Werkzeuge verlangte das Feld
  `data`, weil ihr Eintrag die Form `object` hat. Die Antwort dieses Servers legt den
  geänderten Datensatz bei Schreibwerkzeugen aber unter `changed` ab und nie unter `data`. Ein
  Client, der `structuredContent` gegen das Ausgabeschema prüft, verwarf deshalb jede
  erfolgreiche Antwort mit „Structured content does not match the tool's output schema: data
  must have required property 'data'“, obwohl die Änderung in BuchhaltungsButler gespeichert
  war. Das Ausgabeschema eines Schreibwerkzeugs verlangt jetzt `success` und den aufgelösten
  Datensatz (`created`, `changed` oder `removed`) und keinen Datenbehälter mehr. Drei neue
  Golden-Dateien aus der Spezifikation prüfen die drei Werkzeuge im Vertragstest.
- **Acht Anlegewerkzeuge nennen jetzt ihren Weg zurück.** `bb_debtors_create`,
  `bb_creditors_create`, beide Stapelfassungen, `bb_postingaccounts_create`,
  `bb_payment_accounts_create`, `bb_transactions_create` und `bb_transactions_create_batch`
  sagten, die API biete keinen Endpunkt, sie rückgängig zu machen. Mit den neuen
  Löschendpunkten stimmt das nicht mehr; sie tragen jetzt den Pflichtsatz U1 mit dem passenden
  Löschwerkzeug.
- **Der Stammdatenspeicher veraltete nach Änderungen an Zahlungskonten.** Zahlungskonten stehen
  auch in der vereinigten Kontenliste von `/settings/get/postingaccounts`. Anlegen, Ändern und
  Löschen eines Zahlungskontos verwerfen jetzt den gespeicherten Stand von
  `bb_postingaccounts_search`; vorher blieben Liste und Kontobezeichnungen bei eingeschaltetem
  Speicher (`BB_MCP_CACHE_TTL_MS` größer 0) bis zum Ablauf alt. Eine neue Prüfung hält jedes
  Werkzeug gegen die Invalidierungstabelle.
- Einrichtungsassistent und Client-Hinweise nannten feste Werkzeugzahlen („Alle 54 Werkzeuge“,
  „39 schreibende Werkzeuge“, Windsurf „bringt 54 mit“). Sie zählen jetzt aus dem Register.
- `pnpm measure-tokens` nannte im Bericht fest „54
  Werkzeugdefinitionen“, gleich wie viele es maß. Die Zahl wird jetzt gezählt.

### Geändert

- **Abhängigkeiten aktualisiert.** `@modelcontextprotocol/server` und `-client` gemeinsam von
  2.0.0 auf 2.4.0 (Release Notes 2.1.0 bis 2.4.0 gelesen; für diesen stdio-Server ohne Bruch),
  `zod` 4.6.7, `undici` 8.13.1, Biome 2.6.9, Vitest und `@vitest/coverage-v8` 5.1.2, ESLint
  10.15.0, `typescript-eslint` 8.74.0, `@types/node` 22.20.7, `tsdown` 0.23.7; in den Workflows
  `actions/setup-node` v7.1.0 und `pnpm/action-setup` v6.1.1 (SHA gegen Tag und Release
  geprüft). Bewusst nicht angehoben: TypeScript bleibt auf 6.0.3, weil `typescript-eslint` 8.74.0
  weiter `typescript <6.1.0` verlangt; `@types/node` bleibt bei Hauptversion 22 (`engines.node`);
  `gpt-tokenizer` bleibt exakt 4.0.0, weil die eingecheckten Tokenmessungen an dieser Fassung
  hängen.
- Biome 2.6 formatiert auch Markdown; `biome.json` schaltet das ab, damit Tabellen in README,
  CHANGELOG und Dossiers unverändert bleiben, und lässt Biome die `.gitignore` beachten.

- **Erste schreibende Live-Messung mit Freigabe (Befund L9).** Ein Rechnungsentwurf über
  `/invoices/create/draft` speichert das Rechnungsdatum, übernimmt einen Freitext-Leistungszeitraum
  über das Rechnungsdatum hinaus und nimmt das nicht dokumentierte `due_days` an. Eine Zuordnung
  zum Debitor über `customer_number` ist nicht belegt. `/settings/delete/debtor` ist live geprüft;
  die Beschreibungen von `bb_invoices_create_draft` und `bb_debtors_delete` nennen das.

- **Die Grenze für die Endpunktwerkzeuge steigt von 49.000 auf 54.000 Token**, auf Entscheidung
  des Projektinhabers vom 2026-11-22: gemessener Stand nach Umsetzung plus rund 1.000 Token
  Luft. Die 61 Endpunktwerkzeuge wiegen **53.228 Token** (217.370 Zeichen, gemessen am 2026-11-26 mit den gemessenen Antwortfeldern aus Befund L8; bei der Entscheidung 53.086); vorher waren es 54
  mit 48.964 Token. Zuwachs aus den sieben neuen Werkzeugen und den OSS-Feldern, abzüglich der
  Ersparnis aus den Ausgabeschemata der Schreibwerkzeuge, die kein ungenutztes Feld `data` mehr
  ankündigen. Die Bündel bleiben bei 6.852 Token, zusammen 60.080.
- Der Fehlerkatalog führt 899 Paare über 61 Pfade (vorher 786 über 54). Die zwei
  Einstellungstexte des One-Stop-Shops stehen in der Klasse `config`, damit der Rat auf die
  Steuereinstellungen zeigt.

## [0.1.2] - 2026-09-15

### Behoben

- **Das `.mcpb`-Bundle startete in Claude Desktop nicht, wenn „Werkzeuggruppen" leer blieb.**
  Claude Desktop ersetzt `${user_config.<feld>}` nur für Felder mit einem Wert oder einer
  Vorgabe im Manifest. Das optionale Feld hatte keine Vorgabe, der Platzhalter kam wörtlich im
  Server an, galt als unbekannter Gruppenname, und der Server beendete sich beim Start. In
  Claude Desktop erschien das als „Server disconnected" ohne eigene Fehlermeldung. Belegt an
  der Referenzimplementierung `getMcpConfigForManifest` von `@anthropic-ai/mcpb`.
  Die Behebung hat zwei Teile: Die optionalen Felder „Nur lesen" und „Werkzeuggruppen" tragen
  jetzt Vorgaben, und der Server behandelt einen nicht ersetzten Platzhalter wie einen nicht
  gesetzten Wert, mit einer Warnung, statt abzubrechen.
- Ein neuer Integrationstest startet den gebauten Server mit der Umgebung, die der Bundle-Host
  aus der Vorlage erzeugt, wenn nur die Pflichtfelder ausgefüllt sind. Gegen den Stand von
  0.1.1 schlägt er fehl.

## [0.1.1] - 2026-09-15

### Behoben

- **Die drei Berichtsabholwerkzeuge liefern ihre Daten jetzt als Tabelle.**
  `bb_reports_get_ledger`, `bb_reports_get_bwa` und `bb_reports_get_sums` waren als Quittung
  ohne Daten modelliert, weil die API diese Berichte ohne `data`-Hülle als verschachteltes
  Objekt liefert. Der Bericht kam dadurch als ein einziges unbekanntes Feld und als roher
  JSON-Block beim Agenten an. Die Antworten werden jetzt vor dem Antwortvertrag in flache Zeilen
  umgeformt: das Kontenblatt eine Zeile je Buchung, die Summen- und Saldenliste eine Zeile je
  Konto, die BWA Gruppen, Klassen, Konten und Ergebniszeilen in Lesereihenfolge. Die
  Kopfangaben stehen in `summary`, angeforderte Berichtsdateien ebenfalls dort. Hat eine
  Antwort nicht die gemessene Form, geht sie unverändert hinaus, mit einer einzigen Meldung.
- **`bb_reports_run` zeigt BWA und Summen- und Saldenliste als Tabelle.** Bisher stand in der
  Kurzform nur die oberste Ebene des Berichts, die Beträge fanden sich allein im strukturierten
  Teil. Jetzt stehen sie im Textblock, mit denselben Spalten wie bei den Abholwerkzeugen.
- **Der Antwortvertrag der drei Werkzeuge ist gemessen**, nicht mehr aus der Spezifikation
  übernommen (Befund L7 in `docs/api/live-befunde.md`). BWA und Summen- und Saldenliste sind
  dafür mit Freigabe über die API erzeugt worden, für September 2026 und für das
  abgeschlossene Jahr 2024. Dabei zeigte sich, dass die Kontenliste einer BWA-Klasse gefüllt als
  Objekt und leer als Array kommt; beide Formen werden gelesen.

### Geändert

- Der Antwortvertrag kennt den Feldtyp `array` für Listen, deren Inhalt nicht geprüft wird.
- Die 54 Endpunktwerkzeuge wiegen jetzt **48.964 Token** (vorher 48.368) bei einer Grenze von
  49.000. Der Zuwachs sind die Ausgabeschemata der drei Berichte. Der Spielraum bis zur Grenze
  beträgt damit nur noch 36 Token.

## [0.1.0] - 2026-09-14

Erste Fassung auf npm, veröffentlicht über den Workflow `publish.yml` mit Provenance.

### Hinzugefügt

- MCP-Server für die BuchhaltungsButler-API v1 mit **54 Endpunktwerkzeugen, genau einem je
  Endpunkt**, jedes mit allen Parametern des Endpunkts. Wirkung dieser 54: 15 lesend, 24
  anlegend, 8 ändernd, 7 löschend. Dazu kommen **5 Bündelwerkzeuge** (Punkt unten), die keines
  davon ersetzen; bei allen zwölf aktiven Gruppen meldet der Server damit 59 Werkzeuge an.
- **Fünf Bündelwerkzeuge in der eigenen Gruppe `bundles`**, die je einen Arbeitsschritt aus
  mehreren Endpunkten in einem Aufruf erledigen: `bb_masterdata_search` sucht Zahlungskonto,
  Sachkonto, Debitor, Kreditor und Kostenstelle in einem Zug und liefert ohne `query` den
  Arbeitskontext für den Sitzungsanfang; `bb_records_collect` läuft über alle Seiten von
  Belegen, Zahlungen oder Buchungen und gibt Anzahl und Summe statt aller Zeilen;
  `bb_assignments_get` holt einen Beleg oder eine Zahlung samt allen zugeordneten Gegenstücken;
  `bb_reports_run` erzeugt BWA oder Summen- und Saldenliste, wartet auf die serverseitige
  Berechnung und liefert die fertige Auswertung im selben Aufruf; `bb_balances_get` liefert das
  Kontenblatt eines Kontos mit fortgeschriebenem Saldo.
  **Sie kommen zusätzlich und ersetzen kein einziges der 54 Endpunktwerkzeuge**, weil jedes
  Bündel nur den häufigen Weg abkürzt und dabei bewusst etwas weglässt; jede Beschreibung nennt
  ausdrücklich, welches Einzelwerkzeug für Felder, Sortierung oder Dateien weiterhin zuständig
  bleibt. Als eigene Gruppe sind sie über `BB_MCP_TOOL_GROUPS_EXCLUDE=bundles` **als Ganzes
  abschaltbar**, ohne eine Endpunktgruppe zu berühren; umgekehrt hängt `bundles` an keiner
  Endpunktgruppe, weil ein Bündel die HTTP-Schicht ruft und nicht die Endpunktwerkzeuge.
  **`bb_reports_run` ist das einzige schreibende unter ihnen**: `/reports/create/bwa` und
  `/reports/create/sums` ersetzen serverseitig den zuvor erzeugten Bericht desselben Typs im
  ganzen Mandanten. Es trägt deshalb Klasse `AR` mit `readOnlyHint: false` und
  `destructiveHint: true`, führt den Pflichtsatz U7 und **ist bei `BB_MCP_READ_ONLY=true`
  gesperrt**; die vier übrigen Bündel sind Klasse `R` und bleiben dort nutzbar.
- Werkzeugbeschreibungen, Fehlermeldungen und Serverbeschreibung auf Deutsch.
- Alle vier MCP-Annotationen an jedem der 59 Werkzeuge, ausdrücklich gesetzt:
  `destructiveHint: true` bei 14 Werkzeugen, `idempotentHint: true` bei 23,
  `openWorldHint: true` bei allen.
- Optionaler Nur-Lesen-Schalter `BB_MCP_READ_ONLY`, **standardmäßig aus**. Bei `true` lehnen die
  40 schreibenden Werkzeuge ab, bevor eine Anfrage hinausgeht; die Werkzeugliste bleibt
  unverändert sichtbar.
- Betrags-, Mengen- und Ratengrenzen über `BB_MCP_MAX_AMOUNT`, `BB_MCP_MAX_BATCH` und
  `BB_MCP_RATE_LIMIT`, ein optionaler Duplikatshinweis (`BB_MCP_DUPLICATE_CHECK`, Vorgabe aus)
  und ein optionaler Stammdatenspeicher (`BB_MCP_CACHE_TTL_MS`, Vorgabe aus).
- Einrichtungsassistent `bbutler-mcp setup` mit Verbindungstest, Mandantenbestätigung über die
  gefundenen Zahlungskonten, Sicherungskopien vor jeder Änderung und neun Clientadaptern plus
  einer Ausgabevariante für Zed, Continue und Jan.
- Diagnose `bbutler-mcp doctor` und Verbindungstest `bbutler-mcp test`, beide ohne jede Ausgabe
  von Zugangsdaten.
- Vier MCP-Resources: Kontenkunde, Wegweiser durch die Buchungswerkzeuge,
  Umsatzsteuerschlüssel und Kontenrahmen des Mandanten.
- Fehlerkatalog über alle **786 Paare** aus Pfad und `error_code` der Spezifikation.
- Vertragslauf `pnpm contract:read` gegen die 15 lesenden Endpunkte, hart auf diese begrenzt.
- **Abschaltbare Werkzeuggruppen über `BB_MCP_TOOL_GROUPS` und `BB_MCP_TOOL_GROUPS_EXCLUDE`**,
  Vorgabe: alle zwölf Gruppen an. Die Positivliste meldet nur die genannten Gruppen an, die
  Negativliste zieht Gruppen ab; abgeschaltete Werkzeuge werden **gar nicht erst registriert**.
  Der Schalter spart Kontext und begrenzt keinen Zugriff — dafür bleibt `BB_MCP_READ_ONLY`
  zuständig, und beide sind voneinander unabhängig. Ein unbekannter Gruppenname, ein
  Widerspruch zwischen beiden Variablen, ein Ausschluss ohne Wirkung und eine leere wirksame
  Menge sind Startfehler mit erklärender Meldung; ein leerer Wert gilt wie „nicht gesetzt".
  Aktive Gruppen, Zahl der angemeldeten Werkzeuge und gemessener Tokenpreis stehen in der
  Startmeldung, in `doctor`, in `print-config` und in den `instructions`. Das Desktop-Bundle
  führt das Feld als „Werkzeuggruppen". Die Gruppe steht als Feld `group` im Registereintrag und
  wird niemals aus dem Werkzeugnamen abgeleitet.
- **Ein zweites, getrenntes Tokenbudget `BUNDLE_DEFINITION_TOKEN_BUDGET` = 6.950** für die
  Gruppe `bundles`. Das Gesamtbudget von 49.000 Token bleibt unverändert und deckt weiterhin
  genau die 54 Endpunktwerkzeuge; beide Grenzen werden getrennt geprüft, damit sichtbar bleibt,
  was die Ergänzung kostet. Zuerst standen 7.000 im Raum, ausdrücklich als Schätzung mit
  großzügiger Luft, weil die Bündel noch nicht geschrieben waren; nach dem ersten Lauf von
  `pnpm measure-tokens` sollte die Zahl auf den gemessenen Stand zuzüglich einer kleinen Marge
  sinken. Gemessen sind **6.852 Token** (`gpt-tokenizer@4.0.0`, Kodierung `o200k_base`, über die
  Definition, wie `tools/list` sie ausliefert); 6.950 sind dieser Stand zuzüglich 98 Token Marge,
  also rund 1,4 Prozent und damit dasselbe Maß, in dem die 49.000 über ihren gemessenen 48.305
  liegen. Ein Zwischenstand von 6.800 stand auf einer veralteten Messung (6.675 Token, zwei der
  fünf Summanden sind danach gewachsen), lag unter dem ausgelieferten Stand und hat den Testlauf
  rot hinterlassen. Die gemessene Zahl und ihre fünf Summanden stehen seither ausschließlich in
  `src/registry/groups.ts`; `src/registry/budget.ts` verweist darauf, statt sie abzuschreiben, und
  `test/bundles/read-bundles-contract.test.ts` hält beide Zahlenreihen gegeneinander.
- `pnpm measure-tokens` weist die Tokenlast **je Werkzeuggruppe** aus und meldet, wenn die
  eingecheckte Gruppentabelle in `src/registry/groups.ts` der Messung davonläuft.
- Deutschsprachige README, [NOTICE.md](NOTICE.md), [SECURITY.md](SECURITY.md) und
  [CONTRIBUTING.md](CONTRIBUTING.md). Die Werkzeugtabellen der README werden aus dem Register
  erzeugt und in der CI dagegen geprüft.

### Geändert

- **Der Name des Servereintrags heißt `bbutler` statt `buchhaltungsbutler`.** Ein Client stellt
  den Eintragsnamen jedem Werkzeugnamen als `mcp__<name>__` voran, und die Messages API lässt
  für einen Werkzeugnamen höchstens 64 Zeichen zu. Mit dem alten Eintragsnamen kam
  `mcp__buchhaltungsbutler__bb_postings_create_for_transaction_batch` auf 65 Zeichen und fiel
  in einem solchen Client aus, erfahrungsgemäß ohne sprechende Meldung; mit `bbutler` sind es
  54 Zeichen und damit 10 Abstand. **Gekürzt wurde allein der Eintragsname**, kein einziger der
  59 Werkzeugnamen; am Werkzeugsatz ändert sich nichts. `SERVER_NAME` in
  `src/cli/clients/types.ts`, alle Clientblöcke der README und die Continue-Datei
  (`.continue/mcpServers/bbutler.yaml`) tragen denselben Namen, und
  `test/registry/name-length.test.ts` rechnet die Grenze für jedes Werkzeug gegen die Konstante
  nach. Ältere Installationen führen den Eintrag weiterhin unter `buchhaltungsbutler`:
  `LEGACY_SERVER_NAMES` hält den alten Namen fest, `bbutler-mcp uninstall` entfernt beide, und
  `bbutler-mcp setup` erkennt einen Alteintrag und ersetzt ihn mit `--overwrite`, statt einen
  zweiten daneben zu schreiben.
- **Das Kontextbudget der 54 Werkzeugdefinitionen steht auf 49.000 Token statt auf 32.000.** Das
  ist eine **ausdrückliche Entscheidung des Projektinhabers vom 2026-09-13** und keine
  stillschweigende Anhebung. Die ursprünglichen 32.000 Token waren **vorgerechnet und nicht
  gemessen**: Sie beruhten auf dem angenommenen Verhältnis von 3,2 Zeichen je Token. Die Messung
  vom 2026-09-12 mit `gpt-tokenizer@4.0.0` (Kodierung `o200k_base`), auf der die Entscheidung
  beruht, kam auf 48.305 Token, ein Überschuss von 16.305. Die vorgesehene Reihenfolge der
  Gegenmaßnahmen — erstens die sechs Sparmaßnahmen S1 bis S6 nachziehen, zweitens die
  Beschreibungen der Stufe 3 auf die untere Wortgrenze kürzen, drittens weitere Inhalte aus den
  Beschreibungen in Resources verschieben — kann diese Lücke nicht schließen, und das ist
  ausgerechnet statt behauptet: 16.305 Token
  sind rund 66.700 Zeichen, während alle 54 Werkzeugbeschreibungen zusammen nur 32.654 Zeichen
  lang sind — selbst wenn jede von ihnen vollständig in die Resources wanderte, wäre das weniger
  als die Hälfte. Übrig bliebe allein der Posten Parameterbeschreibungen mit 67.161 Zeichen, der
  damit praktisch ganz entfallen müsste; das widerspricht der Vorgabe, dass jeder Parameter
  eines Endpunkts genau einmal im Werkzeug erscheint, so wie Werkzeuge zu streichen oder
  zusammenzulegen der Vorgabe widerspricht, genau ein Werkzeug je Endpunkt auszuliefern.
  S6 ist dabei nachweislich umgesetzt, nämlich 0 Zeichen
  Feldbeschreibung in allen 54 Ausgabeschemata.
  **Der gemessene Stand sind heute 48.368 Token**, also 63 Token mehr als am 2026-09-12 und ein
  Überschuss von 16.368 gegenüber den vorgerechneten 32.000; die Lücke ist damit eher größer
  geworden, und die
  Rechnung darüber trägt unverändert. Die Grenze ist der am 2026-09-12 gemessene Stand zuzüglich
  **695 Token Luft** und ausdrücklich keine Erlaubnis zu wachsen; von dieser Luft sind nach der
  aktuellen Messung noch **632 Token** übrig. Sie trägt eine Umformulierung, aber weder ein
  weiteres Werkzeug noch ein Schemafeld von Gewicht. **P11
  (`test/registry/token-budget.test.ts`) bricht wieder hart an dieser Grenze ab**, statt den
  Überschuss nur auf stderr zu melden. Was das den Nutzer kostet, steht unverändert offen in
  Abschnitt 13 der README: rund 48.000 Token je Sitzung allein für diesen Server. Einzelheiten
  und die Postentabelle in `docs/entwicklung/tokenbudget.md`.
- **`TOOL_DEFINITION_TOKEN_REGRESSION_LIMIT` ist entfallen.** Die Konstante war der Ersatz für
  ein Gesamtbudget, das nur noch warnte. Mit der Entscheidung oben ist das Gesamtbudget selbst
  wieder die harte Grenze; zwei harte Zahlen nebeneinander wären dieselbe Grenze zweimal.

### Bekannte, ausdrücklich benannte Unsicherheiten

Diese Punkte sind nicht gemessen und werden im Quelltext, in der README und hier als solche
geführt. Sie sind kein offener Fehler, sondern der ehrliche Stand.

- **Die Aufrufform von `bb_receipts_delete` und `bb_receipts_restore` ist abgeleitet, nicht
  gemessen.** Sie folgt der Form, die an `/receipts/get/<wert>` und `/transactions/get/<wert>`
  am 2026-09-12 lesend gemessen wurde. Beide Endpunkte sind schreibend und wurden deshalb nicht
  getestet; die Einträge tragen `verified: false`. Es liegt **kein Testmandat außerhalb der
  Produktivbuchhaltung** vor: Die einzigen vorhandenen Zugangsdaten öffnen die echte
  Buchhaltung, und ein Test- oder Demo-Mandant des Anbieters ist nirgends dokumentiert. Es wurde
  deshalb kein einziger schreibender Aufruf gegen die API ausgeführt.
- **Das Wiederholungsverhalten der löschenden und aufhebenden Werkzeuge ist nicht verifiziert.**
  Sie tragen deshalb alle `idempotentHint: false`.
- **Welche Währungen die Belegendpunkte annehmen, ist nicht verifiziert**; die Spezifikation
  widerspricht sich dort dreifach. Das Feld ist deshalb ein freier Text, und der Widerspruch
  steht in der Parameterbeschreibung.

### Sonstiges

- Node ab 22.19.0; genau drei Laufzeitabhängigkeiten
  (`@modelcontextprotocol/server`, `undici`, `zod`).
- `CHARS_PER_TOKEN` in `src/registry/budget.ts` steht nach der Messung mit `pnpm measure-tokens`
  auf `4` statt auf dem geschätzten Wert 3,2.

## [0.0.0]

Platzhalter ohne Inhalt. Er existiert nur, weil npm Trusted Publishing erst für ein bereits
veröffentlichtes Paket einrichten lässt. Auf npm als veraltet markiert; nicht verwenden.
