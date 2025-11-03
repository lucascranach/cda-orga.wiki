Derzeitig sortieren wir die Anzeigereihenfolge auf der Übersichtsseite für die Gemälde im Feld "Periode"
nach folgendem Code:

```
Gemälde
1506-001            = 3 + 1*10000                     = 1506-10003
1506-002            = 3 + 2*10000                     = 1506-20003
1506-002-01         = 3 + 2*10000 + 1*100             = 1506-20103
1506-002-02         = 3 + 2*10000 + 2*100             = 1506-20203
1506-999            = 3 + 999*10000                   = 1506-99900003
1506-003            = 3 + 2*10000                     = 1506-20003
1507-001            = 3 + 1*10000                     = 1507-10003
1508-001            = 3 + 2*10000                     = 1508-10003

Grafiken
1506-0010           = 4 + 10*1000                    = 1506-10004 // Werknormdatensatz Christophorus
1506-0010-01-01     = 4 + 10*1000 + 1*100 + 1*10     = 1506-10114 // 1. Zustand 1. Abzug Christophorus
1506-0010-01-02     = 4 + 10*1000 + 1*100 + 2*10     = 1506-10124 // 1. Zustand 2. Abzug
1506-0010-02-01     = 4 + 10*1000 + 2*100 + 1*10     = 1506-10214 // 2. Zustand 1. Abzug
1506-0010-02-02     = 4 + 10*1000 + 2*100 + 2*10     = 1506-10224 // 2. Zustand 2. Abzug
1506-0010-02-01-01  = 4 + 10*1000 + 2*100 + 1*10 + 1 = 1506-10215 // 2. Zustand 1. Abzug - der uns erst nachträglich begegnet und dazwischen eingeordnet werden muss.
1506-0011-02-03     = 4 + 10*1000 + 2*100 + 3*10     = 1506-10234 // 2. Zustand 3. Abzug...
1506-0020           = 4 + 20*1000                    = 1506-20004 // Werknormdatensatz Stag Hunt
```

Die Ziffer, die den jeweiligen Werknormdatensatz pro Jahr bezeichnet ist also einfach eine Stelle innerhalb des Vierblocks nach vorne gerückt, von 0001 zu 0010, die letzte Ziffer im Vierblock ist somit den Einschüben vorbehalten. Es stellt sich an manchen Stellen als sinnvoll heraus, gewisse Sprünge in der Reihenfolge zu machen, etwa von 1506-0010-01 zur folgenden Nummer 1506-0010-15. An diesen Stellen ist zu erwarten, dass sich später noch hinzukommende Blätter dazwischenschieben werden. 

## Vorschlag Zeichnungen
```
1530-00010          = 5 + 10*1000                    = 1530-10005
```

## Vorschlag Archivalien
---
1530-000010         = 6 + 10*1000                    = 1530-100006
---

Die Reihenfolge, in der die Werke eines Jahres angezeigt werden sollen, lautet:
1. Gemälde
2. Zeichnungen
3. Druckgraphik
4. Archivalien

