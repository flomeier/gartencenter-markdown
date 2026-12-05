# Vorfallbericht 01: Bewässerung nach Regen am 20. Oktober 2026

**Datum des Vorfalls:** 20. Oktober 2026, ca. 17:25–18:10 Uhr; Nachbeobachtung am 21. Oktober 2026 (morgens)
**Ort:** Aussenbereich A1 des Gartencenters
**Quellen:** Vorfallnotiz 01 (`03_Regenvorfall.md`) und Geräteprotokollauszug aus Controller C1

## 1. Beobachtungen und Aussagen der Mitarbeiterin

- 17:25–17:45 Uhr: Regen im Aussenbereich beobachtet. Eine Regenmenge wurde **nicht gemessen**.
- 17:55 Uhr: Auf mehreren Topfoberflächen steht Wasser.
- Privater Wetterbildschirm der Mitarbeiterin: Für die nächste Stunde wurde ein weiterer Schauer angekündigt. Die Anzeige war **nicht mit C1 verbunden**.
- 18:03 Uhr: An den Düsen der Düsengruppe D1 sprüht Wasser in Wurzelnähe der Pflanzen.
- Folgender Morgen (21.10.): Einige der geprüften Töpfe sind noch auffällig nass.
- Notiz der Mitarbeiterin: „Wir haben wahrscheinlich zu viel gegossen. Das kostet Wasser und kann den Pflanzen schaden.“

## 2. Geräteprotokollauszug (C1)

Unveränderter Auszug aus dem Controller C1:

```
2026-10-20 18:00 AUTOMATISCH V1=OEFFNEN
2026-10-20 18:10 AUTOMATISCH V1=SCHLIESSEN
```

Der Auszug enthält Befehle an Ventil V1. Er enthält keine Wetterangaben und keine Messung der Feuchtigkeit in den Töpfen.

## 3. Schlussfolgerungen (mit Begründung)

- Der Lauf um 18:00 Uhr wurde **automatisch** gestartet und nach 10 Minuten beendet: belegt durch den Protokollauszug (`AUTOMATISCH`, 18:00 `OEFFNEN`, 18:10 `SCHLIESSEN`).
- Tatsächlicher Wasseraustritt an D1: belegt durch die Beobachtung um 18:03 Uhr (Sprühen in Wurzelnähe).
- Der Lauf fand trotz Regen (17:25–17:45 Uhr) und stehendem Wasser (17:55 Uhr) statt, weil C1 zum damaligen Stand (12.10.2026) keine Wetterdaten verarbeitet – siehe [Systembeschreibung](../systembeschreibung.md), Kapitel 4.
- Dass einzelne geprüfte Töpfe am nächsten Morgen auffällig nass waren, ist plausibel durch Regen plus Bewässerungslauf; gemessen wurde es nicht.

## 4. Nachgewiesen vs. vermutet

| Aussage | Status |
|:---|:---|
| C1 hat um 18:00/18:10 automatisch OEFFNEN/SCHLIESSEN an V1 gesendet | **Nachgewiesen** (Geräteprotokoll) |
| Wasser ist an den Düsen von D1 ausgetreten (18:03 Uhr) | **Nachgewiesen** (Beobachtung vor Ort) |
| Regen 17:25–17:45 Uhr; stehendes Wasser 17:55 Uhr | Beobachtet, aber nicht gemessen |
| „Zu viel gegossen“, Wasserverschwendung, möglicher Pflanzenschaden | Vermutung der Mitarbeiterin, nicht untersucht |
| Ob der angekündigte weitere Schauer tatsächlich eintrat | Nicht festgehalten |
| Ob alle Töpfe von A1 betroffen sind | Nicht untersucht (nur einzelne Töpfe geprüft) |

## 5. Offene Fragen

- Wie viel Regen fiel tatsächlich? (Keine Messung.)
- Ist der angekündigte weitere Schauer eingetreten? (Nicht festgehalten.)
- Wie nass sind die Töpfe insgesamt? (Nur einzelne Töpfe geprüft.)
- Gibt es Schäden an den Pflanzen? (Nicht untersucht; weder Wassermenge noch Schaden wurden gemessen.)
- Warum lief die Anlage trotz Regen? → Beantwortet durch die [Systembeschreibung](../systembeschreibung.md): keine Wetteranbindung bis 20.10.2026. Ab 21.10.2026 regelt [ADR-001](../entscheidungen/ADR-001.md), dass ein solcher Lauf ausfällt.
