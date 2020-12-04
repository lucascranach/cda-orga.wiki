```
Stand: 2020-12-04
Status: Concept
Version: 0.1
```
***

## Struktur des CDA

Die über das CDA zugänglich gemachten Artefakte und Daten lassen sich wie folgt kategorisieren:

### Gemälde
Zu jedem Gemälde, identifizierbar über eine eindeutige ObjectId, liegen ein bis n [Abbildungen](#abbildungen) sowie struktuierte textuelle Informationen vor. Gemälde können untereinander verknüft sein, z.B. wenn es sich um eine Serie oder ein mehrteiliges Werk (z.B. Triptychon) handelt. Gemälde sind darüber hinaus mit [Archivalien](#archivalien) und [Literatur](#literatur) innerhalb des CDA verknüpft.

### Grafiken (beta)
Grafiken sind deutlich komplexer in der Struktur als die Gemälde. Sie sind in ihrer Struktur hierarchisch aufgebaut. Die inhaltliche Klammer bildet der Werknormdatensatz. Dieser repräsentiert die Satzvorlage oder Motiv und umfasst verschiedene Metadaten dieses Motivs. Zu den Werknormdaten gehört jedoch kein konkretes Abbild. 

Einem Werknormdatensatz sind verschiedene Abzüge zugeordnet. Ein Abzug ist ein konkreter Druck und somit sind diesem auch ein bis n [Abbildungen](#abbildungen) zugeordnet. Die Abzüge sind nach Zuständen und Auflagen strukturiert. Ein **Zustand** bezieht sich auf den Zustand der Satzvorlage, z.B. des Holzschnitts. Die **Auflage** bezeichnet die Gesamtzahl der nach einer unveränderten Satzvorlage gedruckten Expemplare.

Die Satzvorlage wurde über die Zeit teils verändert, so dass sich verschiedene Zustände ergeben, innerhalb derer ein bis n Auflagen gedruckt wurden. Die Zuordnung zu einer bestimmten Auflage lässt sich jedoch nicht immer bestimmen.

### Abbildungen

## Version 1: Gatsby

Dem ersten Tech Konzept zu den Cranach Grafiken (CDA-G) gingen folgenden Überlegungen voraus:

### XMl Daten
Die Daten liegen in sehr schlecht strukturierten XML Exporten aus dem TMS vor. Sie können nicht direkt weiter verwendet werden und müssen zur Nutzung im Frontend vorverarbeitet werden.

### JAMstack
Die Datenbasis ändert sich ca. vier mal im Jahr. Daher wurde für Version 1 der CDA-G der JAMstack Ansatz gewählt. Die Date

### JSON Daten
Für die erste Version wurden die XML Daten mit Hilfe des neu entwickelten Importers strukturiert, aggregiert und angereichert

