```
Stand: 2020-12-04
Status: Concept
Version: 0.1
```
***

## Fragen
- Wie sind Archivalien, Literatur und Gemälde/ Grafiken verknüpft?

***

## Struktur des CDA

Die über das CDA zugänglich gemachten Werke und Daten lassen sich wie folgt kategorisieren:

### Gemälde
Zu jedem Gemälde, identifizierbar über eine eindeutige ObjectId, liegen ein bis n [Abbildungen](#abbildungen) sowie struktuierte textuelle Informationen vor. Gemälde können untereinander verknüpft sein, z.B. wenn es sich um eine Serie oder ein mehrteiliges Werk (z.B. Triptychon) handelt. Gemälde sind darüber hinaus mit [Archivalien](#archivalien) und [Literatur](#literatur) innerhalb des CDA verknüpft.

### Grafiken (beta)
Grafiken sind deutlich komplexer in der Struktur als Gemälde. Sie sind in ihrer Struktur hierarchisch aufgebaut. Die inhaltliche Klammer bildet der Werknormdatensatz. Dieser repräsentiert die Satzvorlage oder das Motiv und umfasst verschiedene Metadaten der Satzvorlage. Zu den Werknormdaten gehört jedoch kein konkretes Abbild. 

Einem Werknormdatensatz sind verschiedene Abzüge zugeordnet. Ein Abzug ist ein konkreter Druck und somit sind diesem auch ein bis n [Abbildungen](#abbildungen) zugeordnet. Die Abzüge sind nach Zuständen und Auflagen strukturiert. Ein **Zustand** bezieht sich auf den Zustand der Satzvorlage, z.B. des Holzschnitts. Die **Auflage** bezeichnet die Gesamtzahl der nach einer unveränderten Satzvorlage gedruckten Exemplare.

Die Satzvorlage wurde über die Zeit teils verändert, so dass sich verschiedene Zustände ergeben, innerhalb derer ein bis n Auflagen gedruckt wurden. Die Zuordnung zu einer bestimmten Auflage lässt sich jedoch nicht immer bestimmen.

### Archivalien
Hier handelt es sich im Archivdokumente zu denen es textuelle Informationen und ein bis n [Abbildungen](#abbildungen) gibt. Archivalien sind mit [Gemälden](#gemaelden), [Grafiken](#grafiken) und [Literatur](#literatur) innerhalb des CDA verknüpft.

### Literatur
Im Bereich Literatur werden Veröffentlichungen zu Werken oder Archivalien zugänglich gemacht. Hierzu gibt es ausschließlich textuelle Informationen und Verknüpfungen zu den jeweiligen [Gemälden](#gemaelden), [Grafiken](#grafiken) oder [Archivalien](#archivalien).

### Abbildungen
Die Abbildungen liegen im Dateisystem und werden ausschließlich über eine definierte Ordnerstruktur und [Nomenklatur](https://th-koeln.sciebo.de/s/TYnRJ1oxYI1v2ud) mit den textuellen Inhalten verknüpft.

### Datenstrukturen & -ablage
tbd.


***


## Refactoring 2021

Mit der Entwicklung der ersten Version sind einige Defizite explizit geworden:

- komplexer Code & viele Abhängigkeiten aufgrund von Gatsby
- stark segmentierter Code und komplexe Abhängigkeitsketten aufgrund von Atomic Design
- starke Abhängigkeit von Gatsby
- starke Vermischung von Logik und Darstellung in jsx Files
- schlechte Lesbarkeit der jsx Files

### Ziele

- möglichst einfacher und verständlicher Code
- möglichst einfache und verständliche Dateistruktur
- möglichst gekapselte Datenstrukturen (in inhaltlichen Einheiten)
- möglichst wenige Abhängigkeiten
- möglichst einfache Integration von (studentischen) Teilprojekten

### Realisierungsvorschlag

#### Daten

Die Daten sollten zukünftig möglichst inhaltlich gekapselt, zugänglich und lesbar abgelegt werden. Die Idee wäre hier, die strukturierten textuellen Informationen möglichst nah an die Bilddaten zu legen, statt sie entkoppelt in einem anderen System oder an einem anderen Ort zu halten. Der Gedanke wäre die textuellen Informationen mit ins jeweilige Bildverzeichnis zu legen, sei es als JSON oder XML oder beides. Bei den Bilddaten wird dies ja bereits gemacht:

```
01_Overall
02_Reverse
03_IRR
04_X-radiograph
06_Detail
07_Photomicrograph
image-data-1.0.json
artefakt-information-v1.0.json
```

Derzeit werden auch noch Bildunterschriften zu den Abbildungen gepflegt. Diese werden jedoch nicht in der zentralen Datenbank (TMS) abgelegt, sondern aus organisatorischen Gründen in einer MySQL Datenbank. Hier wäre der Vorschlag diese zukünftig in den EXIF Daten der jeweiligen Abbildung zu speichern. 

Damit wäre ein Datensatz immer in sich geschlossen und autak. Einzelne Werke könnten mitsamt allen Daten nachhaltig genutzt und/ oder zur Nutzung bereit gestellt werden. 

#### Detailseiten
generiert via SPG

#### Übersichtsseite
statischer Rahmen, Daten on Demand aus Elastic Search akquiriert, ggf. Top 100 statisch vorgeneriert

#### Filter
Keine Ahnung :)

***

### Bereiche des CDA

#### Übersichtsseite

In diesem Bereich werden die einzelnen Artefakte zugänglich gemacht. Folgende Funktionen müssen hier abgebildet werden:

- Anzeige der Artefakte die via Cards repräsentiert werden
- Anpassung der Größe der Cards
- Filterung der Cards nach verschiedenen Filterkriterien
- Sortierung der Cards nach verschiedenen Sortierkriterien

Zukünftig werden ggf. folgende Funktionen bereit gestellt:

- Sammeln von Artefakten in einer Art Sammelkorb
- Speichern von Filter- und Sortiereinstellungen

##### Vorschlag für die Realisierung

#### Detailseite
tbd.


## Version 1: Gatsby

Dem ersten Tech Konzept zu den Cranach Grafiken (CDA-G) gingen folgenden Überlegungen voraus:

### XMl Daten
Die Daten liegen in sehr schlecht strukturierten XML Exporten aus dem TMS vor. Sie können nicht direkt weiter verwendet werden und müssen zur Nutzung im Frontend vorverarbeitet werden.

### JAMstack
Die Datenbasis ändert sich ca. vier mal im Jahr. Daher wurde für Version 1 der CDA-G der JAMstack Ansatz gewählt. Die Date

### JSON Daten
Für die erste Version wurden die XML Daten mit Hilfe des neu entwickelten Importers strukturiert, aggregiert und angereichert.

### Atomic Design
tbd.

### Gatsby
tbd.

### Image Viewer
tbd.

### Watermarks
tbd.

### Daten zu Abbildungen
tbd.

### Elastic Search
tbd.