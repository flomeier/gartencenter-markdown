# Gartencenter: Dokumentation der Bewässerung im Aussenbereich A1

**Dokumentierter Stand:** 4. Dezember 2026 (inkl. Wetterregel ab 21. Oktober 2026 gemäss ADR-001)

## Zweck und Zielgruppe

Diese Dokumentation beschreibt die automatische Bewässerung des Aussenbereichs **A1** im Gartencenter (rund 180 Topfpflanzen, vor allem Stauden und junge Sträucher). Sie richtet sich an das Verkaufsteam, die Leitung des Aussenbereichs und an alle, die das System verstehen, bedienen oder weiterentwickeln wollen.

## Die wichtigsten Punkte in Kürze

- Das Wasser fliesst vom Wasseranschluss **W1** durch das elektrisch schaltbare Ventil **V1** zu den bodennahen Mikrosprühdüsen der Düsengruppe **D1**.
- Der Controller **C1** startet jeden Tag um **06:00 und 18:00 Uhr** einen **10-minütigen** Lauf.
- Seit dem **21.10.2026** fällt ein Lauf aus, wenn in der vergangenen Stunde Regen beobachtet wurde oder für die kommende Stunde ein Schauer prognostiziert ist (Details in [ADR-001](entscheidungen/ADR-001.md)).
- Über die **Handtaste** an C1 kann jederzeit manuell ein Lauf gestartet oder beendet werden; Anlass und Beobachtungen werden handschriftlich im Betriebsjournal festgehalten.
- Das Geräteprotokoll von C1 zeichnet nur Befehle auf (Datum, Uhrzeit, automatisch/manuell), **keine Wassermengen**.

## Leseweg durch die Dokumentation

| Datei | Inhalt |
|:---|:---|
| [systembeschreibung.md](systembeschreibung.md) | Ausführliche technische Beschreibung: Aufbau, Bestandteile, Wasserweg, Steuerung, Automatik und Handbetrieb, Protokolle, Daten und Grenzen. |
| [berichte/vorfall-01.md](berichte/vorfall-01.md) | Regenvorfall vom 20.10.2026 mit unverändertem Geräteprotokollauszug, Schlussfolgerungen und offenen Fragen. |
| [entscheidungen/ADR-001.md](entscheidungen/ADR-001.md) | Architekturentscheid (ADR) zur Wetterregel: Kontext, Möglichkeiten, Entscheid, Begründung, Folgen und Grenzen. |
| [selbstkontrolle.md](selbstkontrolle.md) | Übersicht aller Selbstkontrollen aus dem Arbeitsauftrag mit Verweis auf die erfüllten Stellen. |

Weitere Vorfallberichte werden später im Ordner `berichte/` abgelegt, weitere Architekturentscheide im Ordner `entscheidungen/`.

## Lokales Lesen der Dateien

- Alle Dateien sind reine Markdown-Dateien (`.md`) und liegen in diesem Ordner `gartencenter-markdown` (Unterordner: `berichte/`, `entscheidungen/`).
- Zum Lesen und Bearbeiten genügt ein Texteditor mit Markdown-Vorschau, z. B. **VS Code**: Datei öffnen und Vorschau mit `Ctrl+Shift+V` («Markdown: Preview öffnen»). Alternativ funktioniert die Vorschau direkt im Browser auf GitHub/GitLab, sobald das Repository hochgeladen ist.
- Alle Verweise sind **relative Links** und funktionieren sowohl lokal in der Vorschau als auch auf GitHub/GitLab.
