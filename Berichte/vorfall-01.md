# Vorfall 01 – Bewässerung nach Regen

Datum: 20. Oktober 2026 · Ort: Aussenbereich 1
Anlass für [ADR-001](../entscheidungen/ADR-001.md)

## Beobachtung der Mitarbeiterin (Betriebsjournal)

- Am 20. Oktober regnete es von etwa 17:25 bis 17:45 Uhr im Aussenbereich. Eine Regenmenge wurde nicht gemessen.
- Um 17:55 Uhr stand auf mehreren Topfoberflächen Wasser.
- Auf einem privaten Wetterbildschirm (nicht mit C1 verbunden) war für die nächste Stunde ein weiterer Schauer angekündigt.
- Deshalb hielt die Mitarbeiterin den automatischen Lauf um 18:00 Uhr für unnötig.
- Um 18:03 Uhr sah sie an den Düsen der Düsengruppe 1 (D1) Wasser in Wurzelnähe der Pflanzen sprühen.
- Beim Rundgang am folgenden Morgen waren einige der geprüften Töpfen noch auffällig nass.
- Ihre Einschätzung in der Notiz: «Wir haben wahrscheinlich zu viel gegossen. Das kostet Wasser und kann den Pflanzen schaden.»

## Geräteprotokoll von Controller 1 (C1)

Später aus C1 gelesener Protokollauszug:

```
2026-10-20 18:00 AUTOMATISCH V1=OEFFNEN
2026-10-20 18:10 AUTOMATISCH V1=SCHLIESSEN
```

Der Auszug enthält Befehle an Ventil 1 (V1). Er enthält keine Wetterangaben und keine Messung der Feuchtigkeit in den Töpfen.

## Nachgewiesen oder vermutet?

| Aussage                                          | Beleg                                                                                     |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| Regen von ca. 17:25 bis 17:45 Uhr                | Nachgewiesen durch Augenzeugin (Menge nicht gemessen)                                     |
| Wasser auf mehreren Topfoberflächen um 17:55 Uhr | Nachgewiesen durch Augenzeugin                                                            |
| Automatischer Lauf 18:00–18:10 Uhr               | Nachgewiesen durch Geräteprotokoll (Befehle an V1)                                        |
| Tatsächlicher Wasseraustritt an den Düsen        | Nachgewiesen durch Sichtbeobachtung um 18:03 Uhr (das Protokoll allein belegt dies nicht) |
| Töpfe am Folgemorgen noch auffällig nass         | Nachgewiesen für die geprüften Töpfe; keine Aussage über alle Pflanzen                    |
| «Zu viel gegossen»                               | Vermutung; Wassermenge wurde nicht untersucht                                             |
| Pflanzenschaden                                  | Nicht untersucht, nicht nachgewiesen                                                      |
| Angekündigter weiterer Schauer traf ein          | Nicht festgehalten, offen                                                                 |

## Schlussfolgerung

Das Zeitprogramm von C1 reagierte nicht auf den Regen: Trotz des Regens zwischen 17:25 und 17:45 Uhr und sichtbaren Pfützen auf den Töpfen führte C1 um 18:00 Uhr den geplanten Lauf regulär durch. Die Kombination aus Regen und automatischer Bewässerung führte bei den geprüften Töpfen zu anhaltender Nässe. Ob insgesamt zu viel gegossen wurde und ob Pflanzen geschädigt wurden, ist eine plausible, aber unbelegte Vermutung. Der Vorfall zeigt die Lücke des rein zeitgesteuerten Programms und ist der Anlass für die Wetterregel in ADR-001.

## Offene Fragen

- Traf der angekündigte weitere Schauer tatsächlich ein?
- Wie viel Wasser wurde insgesamt abgegeben (Regen plus Lauf)?
- Sind Pflanzen durch die anhaltende Nässe geschädigt worden?
- Wie verhielten sich die nicht geprüften Töpfe?
- Waren alle Düsen der Düsengruppe 1 funktionsfähig?
