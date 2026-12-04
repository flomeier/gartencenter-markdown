# ADR-001: Geplante Bewässerungsläufe aufgrund von Wetterangaben steuern

Status: Angenommen · Eingeführt ab 21. Oktober 2026 für den Aussenbereich 1

## Kontext

Am 20. Oktober 2026 regnete es von ca. 17:25 bis 17:45 Uhr im Aussenbereich 1, dennoch führte C1 um 18:00 Uhr den geplanten zehnminütigen Lauf automatisch durch ([Vorfall 01](../berichte/vorfall-01.md)). Die Folge waren auffällig nasse Töpfe am nächsten Morgen. Das bisherige Zeitprogramm (06:00 und 18:00 Uhr) reagiert nicht auf Wetter oder Bodenbeschaffenheit; die Leitung möchte aber unnötigen Wasserverbrauch und dauerhaft nasse Töpfe vermeiden, während die Pflanzen zuverlässig versorgt bleiben müssen.

Mit dem Wetterdienst 1 (M1) sind zwei getrennte Angaben für die Umgebung verfügbar:

1. ob in der **vergangenen Stunde Regen beobachtet** wurde,
2. ob für die **kommende Stunde ein Schauer vorhergesagt** wird.

Jede Angabe kann fehlen oder ungültig sein. Eine Prognose ist keine Beobachtung; weder Beobachtung noch Prognose messen die Feuchtigkeit der einzelnen Töpfe. Bodenfeuchte- und Temperatursensoren stehen in dieser Etappe nicht zur Verfügung. Die festen Termine, der Wasserweg (W1 → V1 → D1) und die Handtaste bleiben erhalten; ein automatischer Zusatzlauf zwischen 06:00 und 18:00 Uhr gehört nicht zu diesem Entscheid.

## Geprüfte Möglichkeiten

1. **Keine Anbindung von M1 (bisheriges Verhalten).** Läufe finden immer nach Zeitplan statt. Einfach, aber der Vorfall vom 20. Oktober wiederholt sich bei jedem Regen vor einem Termin.
2. **Lauf ausfallen lassen bei beobachtetem Regen oder bei vorhergesagtem Schauer.** Spart potenziell mehr Wasser, verlässt sich aber auf die Prognose. Tritt der Schauer nicht ein, bleibt den Pflanzen die Bewässerung ersatzlos erspart – die Töpfe könnten trotz Regenmeldung des Vortags trocknen.
3. **Lauf nur bei beobachtetem Regen ausfallen lassen; Prognose ohne Wirkung auf die Automatik (gewählt).** Stützt sich allein auf die gesicherte Vergangenheitsangabe. Die Prognose bleibt dem Team als Information erhalten ( Handtaste, Journal).

Eine einmalige Verschiebung eines Laufs wurde geprüft und verworfen: Sie erzeugt einen undefinierten Zwischenzustand, löst das Grundproblem (keine Reaktion auf tatsächlich gefallenen Regen) nicht und die Termine sind auf die Anwesenheit des Teams am frühen Morgen und gegen Abend abgestimmt.

## Entscheid

Für beide geplanten Termine (06:00 und 18:00 Uhr) gilt:

- Meldet M1 **Regen in der vergangenen Stunde**, fällt der geplante Lauf aus.
- Meldet M1 **kein Regen**, findet der Lauf wie geplant statt.
- **Fehlende oder ungültige** Angabe: Der Lauf findet statt (Versorgung hat Vorrang vor Wassersparen).
- Die **Schauerprognose** für die kommende Stunde beeinflusst die Automatik nicht; sie dient dem Team als Hinweis.

**Eingriff durch Mitarbeitende:** Über die Handtaste kann jederzeit ein manueller Lauf gestartet und beendet werden – insbesondere dann, wenn trotz ausgefallenem Lauf Töpfe trocken wirken oder wenn das Team die Prognoselage anders einschätzt. Anlass und Beobachtung sind im Betriebsjournal festzuhalten. Ein manueller Lauf verändert die nächsten geplanten Termine nicht.

## Begründung

- **Ausgangslage:** Versorgung der Pflanzen bis zum Verkauf hat oberste Priorität; zugleich sollen Wasser und dauerhafte Nässe vermieden werden. Eine Regel, die nur auf gesicherte Beobachtungen reagiert, hält diese Rangfolge ein: Ein möglicherweise unnötiger Lauf kostet nur Wasser, ein fälschlich ausgefallener Lauf gefährdet Pflanzen.
- **Regenvorfall:** Nachgewiesen ist die Kombination «tatsächlich geregnet + Lauf trotzdem durchgeführt». Genau diese Situation unterbindet die gewählte Regel; der Vorfall wäre unter der neuen Regel mit dem Lauf um 18:00 Uhr ausgefallen.
- **Wetterrahmen:** M1 liefert die Beobachtung als gesicherte Vergangenheitsangabe; die Prognose ist ausdrücklich keine Beobachtung. Option 2 hätte bei einer fehlerhaften Prognose Bewässerung ohne Ersatz gestrichen – ein grösseres Risiko als ein gelegentlich unnötiger Lauf.

## Folgen

- Nach Regen kurz vor einem Termin wird nicht zusätzlich bewässert; der erwartete Effekt ist weniger Wasserverbrauch und weniger dauerhaft nasse Töpfe.
- Bei falscher oder nicht repräsentativer Regenbeobachtung von M1 kann ein Lauf zu Unrecht ausfallen. Gegenmassnahme: Kontrolle vor Ort und manuelle Bewässerung über die Handtaste.
- Ob die Regel Wasser gespart oder Pflanzen geschützt hat, ist nicht gemessen und kann aus den vorhandenen Daten nicht belegt werden.

## Grenzen

- Die Angaben von M1 gelten für die Umgebung des Aussenbereichs 1, nicht für einzelne Töpfe oder Standorte mit unterschiedlichem Austrocknungsverhalten.
- Es gibt keine Messung der Bodenfeuchte oder Lufttemperatur; die Regel ist ein Wetterersatz, kein Feuchtigkeitsersatz.
- Die Prognose für die kommende Stunde bleibt für die Automatik ungenutzt.
- Das Geräteprotokoll von C1 belegt weiterhin nur Befehle an V1, nicht den tatsächlichen Wasseraustritt.
- Ein automatischer Zusatzlauf am Mittag ist nicht Teil dieses Entscheids.
