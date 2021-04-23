Derzeitig sortieren wir die Anzeigereihenfolge auf der Übersichtsseite für die Gemälde im Feld "Periode"
nach folgendem Code:
```
1506-001
1506-002
1506-002-01
1506-002-02
1506-003
1507-001
1508-001
etc.
```
Mein Vorschlag für die Grafik wäre:
```
1506-0001 = Werknormdatensatz Christophorus
1506-0001-1001         1. Zustand 1. Abzug Christophorus
1506-0001-1002          1.Zustand 2. Abzug
1506-0001-2001        2. Zustand 1.Abzug
1506-0001-2001-01        2.Zustand 2. Abzug - der uns erst nachträglich begegnet und dazwischen eingeordnet werden muss.
1506-0001-2002        2. Zustand 3. Abzug...
1506-0002 =Werknormdatensatz Stag Hunt
etc.
```

Könnt Ihr datentechnisch eine Möglichkeit finden, dass bei der künftigen übergreifenden Suche in Gemälden + Grafik die Gemälde mit dem dreistelligen Zifferncode immer VOR den Grafiken mit dem vierstelligen Zifferncode angezeigt werden. Das wäre super. Ansonsten wäre ich hier für einen Alternativvorschlag dankbar.
Wir würden uns wünschen, dass bei einer übergreifenden Suche aller Werke aus dem Jahr 1506 auf der Übersichtsseite erst alle Gemälde und dann gleich dahinter alle Grafiken mit Thumnails oder als Liste mit Thumbnails angezeigt werden...

## Vorschlag cn 07.2020

```
Gemälde
1506-001            = 3 + 1*10000                    = 1506-10003
1506-002            = 3 + 2*10000                    = 1506-20003
1506-002-01         = 3 + 2*10000 + 1*100            = 1506-20103
1506-002-02         = 3 + 2*10000 + 2*100            = 1506-20203
1506-999            = 3 + 999*10000                  = 1506-99900003
1506-003            = 3 + 2*10000                    = 1506-20003
1507-001            = 3 + 1*10000                    = 1507-10003
1508-001            = 3 + 2*10000                    = 1508-10003

Grafiken
1506-0001           = 4 + 1*10000                    = 1506-10004 // Werknormdatensatz Christophorus
1506-0001-01-01     = 4 + 1*10000 + 1*100 + 1*10     = 1506-10114 // 1. Zustand 1. Abzug Christophorus
1506-0001-01-02     = 4 + 1*10000 + 1*100 + 2*10     = 1506-10124 // 1. Zustand 2. Abzug
1506-0001-02-01     = 4 + 1*10000 + 2*100 + 1*10     = 1506-10214 // 2. Zustand 1. Abzug
1506-0001-02-02     = 4 + 1*10000 + 2*100 + 2*10     = 1506-10224 // 2. Zustand 2. Abzug
1506-0001-02-01-01  = 4 + 1*10000 + 2*100 + 1*10 + 1 = 1506-10215 // 2. Zustand 1. Abzug - der uns erst nachträglich begegnet und dazwischen eingeordnet werden muss.
1506-0001-02-03     = 4 + 1*10000 + 2*100 + 3*10     = 1506-10234 // 2. Zustand 3. Abzug...
1506-0002           = 4 + 2*10000                    = 1506-20004 // Werknormdatensatz Stag Hunt
```

## Anpassung Daniel Görres 04.2021
```
1506-0010 = Werknormdatensatz Christophorus
1506-0010-01-001 1. Zustand 1. Abzug Christophorus
1506-0010-01-002 1.Zustand 2. Abzug
1506-0010-02-001 2. Zustand 1.Abzug
1506-0010-02-001-01 2.Zustand 2. Abzug - der uns erst nachträglich begegnet
1506-0010-02-002 2. Zustand 3.Abzug...
1506-0011 = Werknormdatensatz Adliges Paar zu Pferde, der nachträglich auftauchte
1506-0020 = Werknormdatensatz Stag Hunt
```

Die Ziffer, die den jeweiligen Werknormdatensatz pro Jahr bezeichnet ist also einfach eine Stelle innerhalb des Vierblocks nach vorne gerückt, von 0001 zu 0010, die letzte Ziffer im Vierblock ist somit den Einschüben vorbehalten. Es stellt sich an manchen Stellen als sinnvoll heraus, gewisse Sprünge in der Reihenfolge zu machen, etwa von 1506-0010-01 zur folgenden Nummer 1506-0010-15. An diesen Stellen ist zu erwarten, dass sich später noch hinzukommende Blätter dazwischenschieben werden. 