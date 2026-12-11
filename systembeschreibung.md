# Systembeschreibung: Bewässerung im Gartencenter – Aussenbereich A1

**Dokumentstand:** 4. Dezember 2026
**Systemstand:** Wetterregel ab 21. Oktober 2026 gemäss [ADR-001](entscheidungen/ADR-001.md) (zuvor reines Zeitprogramm, Stand 12. Oktober 2026)

Diese Beschreibung erklärt Aufbau, Betrieb und Grenzen der automatischen Bewässerung im Aussenbereich A1. Sie basiert auf der Ausgangslage vom 12. Oktober 2026 und wurde nach dem Regenvorfall vom 20. Oktober 2026 ([Vorfallbericht 01](berichte/vorfall-01.md)) auf den Wetterstand aktualisiert.

## 1. Zweck und Abgrenzung

- **Zweck:** Die Topfpflanzen im Aussenbereich A1 sollen bis zum Verkauf versorgt bleiben. Gleichzeitig soll vermieden werden, dass durch unnötige Bewässerung Wasser verbraucht wird und Töpfe über längere Zeit nass bleiben.
- **Bereich:** Nur der Aussenbereich A1 mit rund 180 Topfpflanzen (vor allem Stauden und junge Sträucher), die tagsüber zum Verkauf präsentiert werden und Sonne, Wind und Regen ausgesetzt sind. Andere Verkaufsflächen werden getrennt betreut und sind **nicht** Gegenstand dieser Beschreibung.
- **Nicht enthalten:** Automatische Läufe ausserhalb der beiden festen Termine (z. B. zwischen 06:00 und 18:00 Uhr) gibt es nicht.

## 2. Bestandteile und Beteiligte

| Kennung                               | Bestandteil                                        | Aufgabe                                                                                                                                                                                  |
|:------------------------------------- |:-------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| W1                                    | Wasseranschluss                                    | Liefert das Wasser für den Aussenbereich A1.                                                                                                                                             |
| V1                                    | Elektrisch schaltbares Ventil                      | Öffnet oder schliesst den Wasserweg auf Befehl von C1.                                                                                                                                   |
| D1                                    | Düsengruppe (bodennah angeordnete Mikrosprühdüsen) | Sprüht Wasser auf das Substrat in der Nähe der Wurzeln; die Blätter werden nicht gezielt benetzt.                                                                                        |
| C1                                    | Controller (Steuergerät)                           | Festes Zeitprogramm; sendet Öffnungs- und Schliessbefehle an V1; führt das Geräteprotokoll. Ab 21.10.2026 zusätzlich an den Wetterdienst M1 angebunden.                                  |
| M1                                    | Wetterdienst (ab 21.10.2026)                       | Liefert zwei getrennte Angaben für die Umgebung von A1: Regenbeobachtung der vergangenen Stunde und Schauerprognose für die kommende Stunde. Eine Angabe kann fehlen oder ungültig sein. |
| Verkaufsteam / verantwortliche Person | Handtaste am Steuergerät C1                        | Kann einen Lauf manuell beginnen und beenden; hält Anlass und Beobachtung im Betriebsjournal fest.                                                                                       |

Das Verkaufsteam ist am frühen Morgen und gegen Abend regelmässig vor Ort, kann den Aussenbereich A1 während des Tages aber nicht durchgehend beobachten.

## 3. Wasserweg und Steuerung

**Wasserweg (für alle Läufe gleich):** W1 → V1 → D1 → Substrat der Töpfe.

**Steuerung:** C1 sendet einen Befehl zum Öffnen oder Schliessen an V1. Aus einem solchen Befehl allein geht nicht hervor, ob an jeder Düse tatsächlich Wasser ausgetreten ist; der Austritt kann nur durch eine Beobachtung vor Ort bestätigt werden.

**Abbildung der Ausgangslage** (gemäss Bild `02_Ausgangslage_Systembeschreibung-0.jpg`, Stand 12. Oktober 2026):

```mermaid
flowchart LR
    ZP["Zeitprogramm (automatisch)<br/>täglich 06:00 und 18:00 Uhr"]
    MA["Mitarbeiterin (manuell)<br/>Handtaste am Steuergerät C1"]
    M1["M1 · Wetterdienst (ab 21.10.2026)<br/>Angaben können fehlen oder ungültig sein"]
    C1["C1 · Steuergerät<br/>prüft vor jedem geplanten Lauf<br/>die Wetterregel (ADR-001)"]
    MERKER["Merker in C1<br/>Schauerprognose des letzten<br/>geplanten Termins<br/>(Vertrocknungsschutz)"]
    W1["W1 · Wasseranschluss"]
    V1["V1 · Ventil (elektrisch schaltbar)"]
    D1["D1 · Düsengruppe (bodennah, Mikrosprühdüsen)"]
    P["Rund 180 Topfpflanzen (Stauden, junge Sträucher)"]
    GP["Geräteprotokoll<br/>Datum, Uhrzeit, Betriebsart, Befehle,<br/>Entscheidung samt Angaben und<br/>Prognose-Bewertung"]
    BJ["Betriebsjournal (papiergebunden)<br/>Beobachtungen von Hand"]

    ZP -->|"Geplanter Termin erreicht"| C1
    MA -.->|"Handtaste: Lauf starten / beenden<br/>(unabhängig von der Wetterregel)"| C1
    MA -->|"Anlass und Beobachtung von Hand"| BJ
    M1 -->|"Regenbeobachtung vergangene Stunde"| C1
    M1 -->|"Schauerprognose kommende Stunde"| C1
    C1 -->|"speichert aktuelle Schauerprognose"| MERKER
    MERKER -->|"letzte Prognose «ja», aber kein Regen gefallen?<br/>(Prognose widerlegt → Lauf findet statt)"| C1
    C1 -.->|"Regel trifft zu: Steuerbefehl<br/>öffnen / schliessen"| V1
    C1 -->|"protokolliert"| GP
    W1 -->|"Wasserweg"| V1
    V1 -->|"Wasserweg"| D1
    D1 -->|"Wasser auf Substrat in Wurzelnähe"| P
```

Legende: Durchgezogene Pfeile = Wasserweg, gestrichelte Pfeile = Steuerbefehl.

## 4. Automatik und Handbetrieb

**Bisheriger Stand (bis 20. Oktober 2026):** C1 enthielt ein festes Zeitprogramm und startete jeden Tag um **06:00 Uhr** und um **18:00 Uhr** einen **zehnminütigen** Lauf: zu Beginn einen Öffnungsbefehl, zehn Minuten später einen Schliessbefehl an V1. Die Uhrzeiten blieben unabhängig davon gleich, ob es gerade geregnet hatte oder die Töpfe zwischen den beiden Terminen trocken wurden.

**Handbetrieb (unverändert):** Eine verantwortliche Person kann über die Handtaste am Steuergerät C1 zusätzlich einen Lauf beginnen und beenden. Ein solcher manueller Lauf verändert die nächsten geplanten Termine nicht. Wer die Handtaste betätigt, soll Anlass und Beobachtung im papiergebundenen Betriebsjournal festhalten.

## 5. Wetterregel ab 21. Oktober 2026 (aktueller Stand)

Seit dem **21. Oktober 2026** berücksichtigt C1 vor jedem geplanten Lauf die beiden Angaben des Wetterdienstes M1 (Details und Begründung in [ADR-001](entscheidungen/ADR-001.md)):

- **Regenbeobachtung vergangene Stunde = ja** → Der Lauf fällt aus.
- **Schauerprognose kommende Stunde = ja** → Der Lauf fällt aus, **ausser** die Schauerprognose des letzten geplanten Termins war «ja», ohne dass Regen beobachtet wurde (Prognose widerlegt). Dann findet der Lauf unabhängig von der aktuellen Prognose statt (Schutz vor Vertrocknen durch falsche Prognosen; Ablauf siehe Diagramm in [ADR-001](entscheidungen/ADR-001.md)).
- **Beide Angaben = nein** → Der Lauf findet wie geplant statt (10 Minuten).
- **Eine oder beide Angaben fehlen oder sind ungültig** → Der Lauf findet wie geplant statt (Fail-safe zugunsten der Pflanzen).

Die beiden festen Termine, der Wasserweg W1 → V1 → D1 und die Handtaste bleiben erhalten. Zusätzliche automatische Läufe zwischen 06:00 und 18:00 Uhr sind nicht Bestandteil der Wetterregel. Manuelle Läufe sind weiterhin jederzeit möglich und werden im Betriebsjournal festgehalten.

## 6. Protokolle und Beobachtungen

Es gibt zwei klar getrennte Aufzeichnungen:

- **Geräteprotokoll (C1):** Für jeden an V1 gesendeten Befehl speichert C1 automatisch **Datum, Uhrzeit und Betriebsart** (automatisch/manuell). Das Protokoll enthält **keine gemessene Wassermenge** und **keine Rückmeldung über den tatsächlichen Austritt** an den Düsen von D1. Es belegt also nur, welche Befehle gesendet wurden.
- **Betriebsjournal (papiergebunden, handschriftlich):** Beobachtungen vor Ort, z. B. nasse Topfoberflächen, trockene Erde oder hängende Blätter, sowie Anlass und Beobachtung manueller Läufe. Die Notizen beruhen auf einzelnen geprüften Töpfen und erlauben ohne weitere Untersuchung keine sichere Aussage über alle Pflanzen des Aussenbereichs A1.

**Verweis:** Ein dokumentierter Vorfall, bei dem Protokoll und Beobachtung zusammenspielen, ist der [Vorfallbericht 01](berichte/vorfall-01.md) vom 20. Oktober 2026.

## 7. Daten und Grenzen

- **Bisher verarbeitete Daten (bis 20.10.2026):** weder Wetterdaten noch Messwerte der Bodenfeuchte oder Lufttemperatur; keine Wassermengen; keine Rückmeldung über den Wasseraustritt.
- **Ab 21.10.2026 zusätzlich:** zwei Wetterangaben von M1 (Regenbeobachtung vergangene Stunde, Schauerprognose kommende Stunde). Auch diese messen nicht die Feuchtigkeit der einzelnen Töpfe.
- **Deshalb nicht möglich:** den Bedarf einzelner Pflanzen erkennen, eine Ursache für sichtbare Veränderungen feststellen, Wassermengen bilanzieren oder eine sichere Aussage über alle Pflanzen treffen.
- **Offene Punkte:** Regenmengen werden nicht gemessen; ob die Wetterregel tatsächlich Wasser spart oder Pflanzen schützt, wurde nicht gemessen.

## 8. Änderungshistorie

| Datum      | Änderung                                                                              |
|:---------- |:------------------------------------------------------------------------------------- |
| 12.10.2026 | Ausgangslage dokumentiert: reines Zeitprogramm ohne Wetterdaten.                      |
| 20.10.2026 | Regenvorfall dokumentiert, siehe [berichte/vorfall-01.md](berichte/vorfall-01.md).    |
| 21.10.2026 | Wetterregel gemäss [entscheidungen/ADR-001.md](entscheidungen/ADR-001.md) eingeführt. |
| 04.12.2026 | Systembeschreibung auf den Wetterstand aktualisiert (dieses Dokument).                |
