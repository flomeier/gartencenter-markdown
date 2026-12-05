# Selbstkontrollen – Übersicht

Diese Datei listet alle Selbstkontrollen aus dem Arbeitsauftrag «Abend 1 Markdown» (`01_Arbeitsauftrag_Markdown.md`, Aufgaben 1–4) auf und zeigt, wo jede Anforderung in den erstellten MD-Dateien erfüllt ist. Nicht erfüllte Punkte sind kommentiert.

**Erstellte Dateien in diesem Ordner:**

- `README.md`
- `systembeschreibung.md`
- `berichte/vorfall-01.md`
- `entscheidungen/ADR-001.md`
- `selbstkontrolle.md` (diese Datei)

## Aufgabe 1 – `systembeschreibung.md`

- [x] Alle für das Systemverständnis wichtigen Informationen aus dem Prosa-Text sind enthalten.
  → `systembeschreibung.md`, Kapitel 1–7 (Zweck/Abgrenzung, Bestandteile, Wasserweg/Steuerung, Automatik/Handbetrieb, Wetterregel, Protokolle/Beobachtungen, Daten/Grenzen).
- [x] Der Aufbau des Systems, die Aufgaben seiner Bestandteile und deren Zusammenspiel sind klar beschrieben – einschliesslich des Wasserwegs, der Steuerung sowie des automatischen und manuellen Betriebs.
  → `systembeschreibung.md`, Kapitel 2 (Tabelle Bestandteile), Kapitel 3 (Wasserweg und Mermaid-Abbildung), Kapitel 4 (Automatik und Handbetrieb).
- [x] Geräteprotokoll, Beobachtungen und Grenzen der vorhandenen Daten sind klar unterscheidbar.
  → `systembeschreibung.md`, Kapitel 6 (Protokolle und Beobachtungen) und Kapitel 7 (Daten und Grenzen).
- [x] Dokumentstand, Zahlen, Zeiten und Kennungen stimmen mit der Quelle überein.
  → `systembeschreibung.md`, Kapitel 1, 4 und 8: Dokumentstand 12.10.2026 (Quelle), 06:00/18:00 Uhr, je 10 Minuten, rund 180 Topfpflanzen, Kennungen W1, V1, D1, C1 (sowie M1 ab 21.10.2026 gemäss Vorgaben).
- [x] Die Beschreibung enthält keine erfundenen Funktionen oder Aussagen ohne Belege.
  → `systembeschreibung.md`, Kapitel 7: explizit als nicht möglich gekennzeichnete Aussagen; für den alten Stand werden keine Wetter- oder Sensorfunktionen behauptet.
- [x] Die Markdown-Vorschau ist übersichtlich und gut lesbar.
  → `systembeschreibung.md`: klare Überschriftenhierarchie, Listen, Tabellen, ein Mermaid-Diagramm. *Kommentar:* Die Vorschau wurde strukturell geprüft (Überschriften, Listen, Tabellen, Links, Diagramm-Syntax); eine grafische Vorschau (VS Code/GitHub) kann in dieser Umgebung nicht geöffnet werden.

## Aufgabe 2 – `README.md`

- [x] Die README nennt Zielgruppe, Zweck und dokumentierten Stand.
  → `README.md`, Kopfzeile («Dokumentierter Stand») und Abschnitt «Zweck und Zielgruppe».
- [x] Die README ermöglicht einen schnellen Einstieg, fasst die wichtigsten Informationen zusammen und verlinkt ausführliche Details.
  → `README.md`, Abschnitt «Die wichtigsten Punkte in Kürze» und Tabelle «Leseweg durch die Dokumentation».
- [x] Der relative Link zur Systembeschreibung funktioniert.
  → `README.md` → `[systembeschreibung.md](systembeschreibung.md)` (liegt im selben Ordner).
- [x] Die README erklärt, wie die Dateien lokal gelesen werden und wo weitere Dokumente später zu finden sind.
  → `README.md`, Abschnitte «Leseweg durch die Dokumentation» (Ordner `berichte/`, `entscheidungen/`) und «Lokales Lesen der Dateien» (Texteditor/VS Code/GitHub-Vorschau).
- [x] Alle Angaben sind nachvollziehbar und belegt.
  → `README.md`: Alle Angaben verweisen auf `systembeschreibung.md`, `berichte/vorfall-01.md` oder `entscheidungen/ADR-001.md`.

## Aufgabe 3 – `berichte/vorfall-01.md`

- [x] Beobachtungen, Gerätebefehle, Schlussfolgerungen und offene Fragen sind getrennt.
  → `berichte/vorfall-01.md`, Kapitel 1 (Beobachtungen), 2 (Protokollauszug), 3 (Schlussfolgerungen), 5 (offene Fragen).
- [x] Der tatsächliche Protokollauszug ist vollständig enthalten.
  → `berichte/vorfall-01.md`, Kapitel 2: beide Zeilen unverändert im Codeblock (`2026-10-20 18:00 AUTOMATISCH V1=OEFFNEN`, `2026-10-20 18:10 AUTOMATISCH V1=SCHLIESSEN`).
- [x] Nachgewiesene Folgen und Vermutungen sind klar voneinander getrennt.
  → `berichte/vorfall-01.md`, Kapitel 4: Tabelle «Nachgewiesen vs. vermutet».
- [x] Der Bericht ist über die Dokumentation auffindbar, und die relativen Links funktionieren.
  → `README.md` (Leseweg) und `systembeschreibung.md` (Kapitel 6 und 8) verlinken `berichte/vorfall-01.md`; `berichte/vorfall-01.md` verlinkt zurück auf `../systembeschreibung.md` und `../entscheidungen/ADR-001.md`.

## Aufgabe 4 – `entscheidungen/ADR-001.md`

- [x] Mindestens zwei sinnvolle Möglichkeiten sind beschrieben, und die Wahl ist begründet.
  → `entscheidungen/ADR-001.md`, Kapitel «Möglichkeiten» (A, B, C) und «Begründung» (Wahl von A mit Verwerfungsgründen für B und C).
- [x] In der Regel berücksichtigst du fehlende oder ungültige Angaben sowie das Eingreifen von Mitarbeitenden.
  → `entscheidungen/ADR-001.md`, Kapitel «Entscheid» (Fail-safe bei fehlenden/ungültigen Angaben) und «Begründung» (Handtaste/manueller Eingriff, Betriebsjournal).
- [x] Beobachtung und Prognose sind unterscheidbar; die Grenzen der Wetterdaten sind benannt.
  → `entscheidungen/ADR-001.md`, Kapitel «Begründung» (Beobachtung = Fakt, Prognose = unsicher) und «Folgen und Grenzen» (keine Topffeuchte-Messung).
- [x] Der ADR enthält Kontext, Möglichkeiten, Entscheid, Begründung, Folgen und Grenzen.
  → `entscheidungen/ADR-001.md`, gleichnamige Kapitel.
- [x] Systembeschreibung und README passen zum dokumentierten Wetterstand.
  → `systembeschreibung.md`, Kapitel 5 (Wetterregel ab 21.10.2026) und Kapitel 8 (Änderungshistorie); `README.md`, Kopfzeile und «Die wichtigsten Punkte in Kürze».
- [x] Die relativen Links zwischen Systembeschreibung, Bericht und ADR funktionieren.
  → `systembeschreibung.md` ↔ `berichte/vorfall-01.md` ↔ `entscheidungen/ADR-001.md` (relative Pfade, siehe jeweilige Kapitel).

## Zusätzliche Prüfungen (über den Arbeitsauftrag hinaus)

- [x] Mermaid-Diagramm zum Bild `02_Ausgangslage_Systembeschreibung-0.jpg` erstellt und an passender Stelle eingefügt.
  → `systembeschreibung.md`, Kapitel 3 «Wasserweg und Steuerung»: Abbildung der Ausgangslage mit W1, V1, D1, C1, Handtaste, Geräteprotokoll, Betriebsjournal und dem Hinweis «Keine Wetter- oder Sensordaten. Das Geräteprotokoll misst keine Wassermenge.» (Legende: durchgezogene Pfeile = Wasserweg, gestrichelte Pfeile = Steuerbefehl).
- [x] Separates MD-File mit allen Selbstkontrollen erstellt.
  → `selbstkontrolle.md` (diese Datei).
- [x] Variante A des ADR um Vertrocknungsschutz ergänzt (falsche Prognosen), geprüft, korrigiert und mit Mermaid-Ablaufdiagramm versehen; bestehende Datei überschrieben.
  → `entscheidungen/ADR-001.md`, Kapitel «Möglichkeit A» (Ergänzung), «Entscheid» (Regel 1–4), «Ablauf» (Mermaid-Diagramm), «Begründung» und «Folgen und Grenzen» (Grenze der Ergänzung); konsistent nachgezogen in `systembeschreibung.md`, Kapitel 5.

## Nicht erledigt / nicht Teil dieses Auftrags

- [ ] Repository auf GitHub/GitLab erstellen, klonen, committen und pushen («Abschluss von Abend 1» im Arbeitsauftrag): **Nicht erledigt**, weil in diesem Chat nur die lokalen MD-Dateien im Ordner `gartencenter-markdown` angefordert wurden. Die Git-Schritte können lokal mit `git add .`, `git commit -m "Dokumentation Gartencenter: Abend 1 abgeschlossen"` und `git push -u origin HEAD` nachgeholt werden, sobald das Remote-Repository konfiguriert ist.
- [ ] «Ob die Wetterregel Wasser spart oder Pflanzen geschützt hat»: **Nicht messbar** – weder die Vorgaben noch der Vorfallbericht enthalten dazu Messungen. Bewusst als offener Punkt dokumentiert in `systembeschreibung.md` (Kapitel 7) und `entscheidungen/ADR-001.md` (Kapitel «Folgen und Grenzen»).
