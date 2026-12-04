# Systembeschreibung – Bewässerung Aussenbereich 1

Dokumentstand: 21. Oktober 2026 · Gilt ab Einführung der Wetterregel gemäss [ADR-001](entscheidungen/ADR-001.md)

## Zweck und Abgrenzung

Im Aussenbereich 1 des Gartencenters stehen rund 180 Topfpflanzen, vor allem Stauden und junge Sträucher. Die Töpfe stehen im Freien und sind Sonne, Wind und Regen ausgesetzt; einzelne Standorte trocknen schneller ab als andere.

Ziele der Bewässerung:

- Die Pflanzen bleiben bis zum Verkauf versorgt.
- Unnötiger Wasserverbrauch wird vermieden.
- Töpfe sollen nicht über längere Zeit nass bleiben.

Dieses Dokument beschreibt ausschliesslich den Aussenbereich 1. Andere Verkaufsflächen werden getrennt betreut.

## Beteiligte Bestandteile

| Kennung | Bauteil / Angabe         | Funktion                                                                                                                         |
| ------- | ------------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| W1      | Wasseranschluss 1        | Wasserquelle für den Aussenbereich 1                                                                                             |
| V1      | Ventil 1                 | Elektrisch schaltbares Ventil im Wasserweg                                                                                       |
| D1      | Düsengruppe 1            | Bodennahe Mikrosprühdüsen, sprühen auf das Substrat nahe den Wurzeln; Blätter werden nicht gezielt benetzt                       |
| C1      | Controller 1             | Steuert V1 per Befehl, verwaltet Zeitprogramm, Wetterregel und Geräteprotokoll                                                   |
| –       | Handtaste am Steuergerät | Startet und beendet manuelle Läufe                                                                                               |
| M1      | Wetterdienst 1           | Liefert zwei Angaben für die Umgebung: Regen in der vergangenen Stunde (Beobachtung) und Schauerprognose für die kommende Stunde |
| –       | Betriebsjournal          | Papiergebundenes Journal für manuelle Läufe und Pflanzenbeobachtungen                                                            |

## Wasserweg

Alle Läufe folgen demselben Weg:

W1 → V1 → D1 → Substrat nahe den Wurzeln

C1 sendet zum Steuern von V1 einen Öffnungs- und später einen Schliessbefehl. Aus einem Befehl allein geht nicht hervor, ob an jeder Düse tatsächlich Wasser ausgetreten ist; den Austritt kann das Team nur durch Beobachtung vor Ort bestätigen.

## Steuerung der Läufe

### Zeitprogramm (Grundlage, unverändert)

C1 enthält ein festes Zeitprogramm mit je einem zehnminütigen Lauf um **06:00 Uhr** und **18:00 Uhr**. Zu Beginn eines Laufs wird V1 geöffnet, zehn Minuten später geschlossen. Bis zum 20. Oktober 2026 liefen diese Termine strikt nach Uhrzeit, unabhängig von Wetter oder Zustand der Töpfe.

### Wetterregel (seit 21. Oktober 2026, gemäss ADR-001)

Vor jedem geplanten Termin wertet C1 die Angaben von M1 aus:

- **Regen in der vergangenen Stunde beobachtet:** Der geplante Lauf fällt aus.
- **Kein Regen beobachtet:** Der Lauf findet wie geplant statt.
- **Angabe fehlt oder ist ungültig:** Der Lauf findet statt (Versorgung geht vor Wassersparen).
- **Schauerprognose für die kommende Stunde:** Beeinflusst die Automatik nicht; sie ist eine Information für das Team.

Begründung, Grenzen und das Vorgehen bei fehlenden Angaben: siehe [ADR-001](entscheidungen/ADR-001.md).

### Handbetrieb

Eine verantwortliche Person kann über die Handtaste am Steuergerät jederzeit einen Lauf starten und beenden. Ein manueller Lauf verändert die nächsten geplanten Termine nicht. Anlass und Beobachtung sind im Betriebsjournal festzuhalten.

## Protokolle und verfügbare Daten

- **Geräteprotokoll von C1:** Speichert für jeden an V1 gesendeten Befehl Datum, Uhrzeit und Betriebsart (automatisch oder manuell). Es enthält weder eine gemessene Wassermenge noch eine Rückmeldung über den tatsächlichen Austritt an den Düsen.
- **Betriebsjournal:** Enthält handschriftliche Pflanzenbeobachtungen (z. B. nasse Topfoberflächen, trockene Erde, hängende Blätter). Die Notizen beruhen auf einzelnen geprüften Töpfen und erlauben ohne weitere Untersuchung keine sichere Aussage über alle Pflanzen des Bereichs.

## Grenzen der vorhandenen Daten

- C1 misst keine Bodenfeuchte und keine Lufttemperatur; Sensoren stehen in dieser Etappe nicht zur Verfügung.
- Die Angaben von M1 gelten für die Umgebung des Aussenbereichs 1, nicht für einzelne Töpfe.
- Das Geräteprotokoll belegt Befehle, aber keinen tatsächlichen Wasseraustritt.
- C1 kann den Bedarf einzelner Pflanzen nicht erkennen und keine Ursache für sichtbare Veränderungen feststellen.
- Ein automatischer Zusatzlauf zwischen 06:00 und 18:00 Uhr ist nicht Teil der aktuellen Regelung.

## Weiterführende Dokumente

- [Vorfall 01 – Bewässerung nach Regen](berichte/vorfall-01.md): Anlass für die Wetterregel, inklusive Protokollauszug von C1
- [ADR-001 – Wetterregel](entscheidungen/ADR-001.md): Entscheidung, Begründung, Folgen und Grenzen
