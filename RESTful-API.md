```
Stand: 2020-02-24
Status: WIP
Version: 0.1
```
***


**TODOs**

* Publikations-Referenz als Ressource neu ausarbeiten
  * Aus Verknüpfungen von Objekten und Publikationen, gehen Verknüpfungseigenschaften hervor (siehe URI-Matrix zu Publications.)
* Ausarbeitung von möglichen und sinnvollen Filtermöglichkeiten, die auf Listenressourcen angewandt werden können
* Pagination -> Auf Basis von Limit- und Offsetangabe ausreichend, da Ressourcen nicht veränderlich -> aber interne und feste Reihenfolge von Ressourcen muss gegeben sein
* Suchschnittstelle
  * nicht REST-konform umsetzbar
  * zentraler Endpoint, über den mit Query-Parametern Suchen gestartet werden können; als Beispiel:
    * `query` (Suchstring)
    * `type` (auf Ressourcentyp einschränken)



## HTTP-Methoden

Ressourcen sind zum jetzigen Zeitpunkt rein 'read-only', weshalb Methoden wie `POST`, `PUT`, `PATCH` und `DELETE` keine Funktionalität aufweisen. Denkbar ist hier dennoch die Möglichkeit, Ressourcen zu einem späteren Zeitpunkt über die Schnittstelle aktualisieren bzw. ergänzen zu können.

Die `POST`-Methode, normalerweise genutzt um Ressourcen anzulegen, spielt hier keine wirkliche Rolle, da alle Daten über einen Import-Vorgang eingespielt werden und nicht angedacht ist, weitere Ressourcen von außen dynamisch anlegen zu können. Dies gilt ebenfalls für die `DELETE`-Methode, die für keine Resource implementiert wird, da die Löschung einer Ressource, in Anbetracht der Daten und ihrer Herkunft, nicht vorgesehen ist.

Sollten zu einem Zeitpunkt "schreibende" Vorgänge per entsprechenden HTTP-Methoden implementiert werden, ist es notwendig, sich Gedanken über ein Authentifizierungs- und Authorizierungsansatz zu machen und der Nutzung weiterer sinnvoller HTTP-Statuscodes. Durch den momentanen Fokus auf das reine Lesen von Ressourcen, folgt die API im ersten Schritt einem niederkomplexen Weg.

Im Folgenden werden die Methoden `PUT` und `PATCH` mitberücksichtigt, diesen aber noch keine Funktion hinterlegt. Der Gedanke hierbei ist, dass `PUT` und `PATCH` als Drehpunkte für die Aktualisierung, Ergänzung und Korrektur von Daten fungieren können, wenn die Notwendigkeit dafür gegeben ist. Dies sollte der Fokus einer der nächsten Iterationen darstellen.



| Methode | Implementation | Beschreibung                                                 |
| :------ | :------------: | ------------------------------------------------------------ |
| GET     |       ✓        | Ressource anfragen                                           |
| POST    |       ×        | -/-                                                          |
| PUT     |      (×)       | Existierende Ressource komplett ersetzen / aktualisieren     |
| PATCH   |      (×)       | Nur Bereich einer existierenden Ressource ersetzen / aktualisieren |
| DELETE  |       ×        | -/-                                                          |



## HTTP Statuscodes

| Code | Nachricht            | Einsatz                                                      |
| ---- | -------------------- | ------------------------------------------------------------ |
| 200  | *Ok*                 | Auslieferung einer Ressource in der angeforderten Representationsform |
| 404  | *Not Found*          | Resource konnte unter dem angegebenen Pfad nicht gefunden werden |
| 405  | *Method not allowed* | Zugriff auf die Ressource ist über die Methode nicht erreichbar.<br />Momentan gilt dies für die POST-, PUT-, DELETE- und PATCH-Methode.<br />Erlaubte Methoden (GET u. HEAD) werden über das `Allow`- bzw. `Access-Control-Allow-Methods`-Header-Feld angegeben. |



## Versionierung

Für die Versionierung der API, bieten sich die folgenden Ansätze an:

1. Aufnahme im URI-Pfad (z. B.: `/v1/...`)
2. Angabe in einem Header-Feld (z. B.: `Accept-Version: v1`)
3. Angabe im `Accept`-Header-Feld (z. B.: `Accept: application/vnd.cda+json;version=1.0`)

In diesem Falle wird auf den ersten Ansatz gesetzt, die API-Version über den URI-Pfad anzugeben, um mögliche Probleme mit dem Caching zu umgehen. Zudem ist es in manchen Fällen nicht immer möglich, die HTTP-Header-Felder zu einem HTTP-Request im HTTP-Client frei und dynamisch setzen zu können, oder nur mit zusätzlichem und / oder komplexerem Code seitens Clients.

Somit ergibt sich der folgende Basispfad:

`/v1/...`

In einem Beispiel-Request zur Erfragung einer Ressource:

`GET /v1/paintings/CH_SORW_1925-1b`



## Representationen

Alle Ressourcen verfügen grundlegend über eine JSON-Representation.

Einzig Gemälde-, Grafik- und Archival-Ressourcen, besitzen zusätzlich eine visuelle Representation in Form einer Rastergrafik. Da an einer Ressource mehrere Bilder hängen können, wird das Hauptbild für diese Representationsform herangezogen.

Für bestimmte Ressourcen ist es zudem denkbar, diese zu einem späteren Zeitpunkt um weitere Representationen zu erweitern, sofern der Bedarf dafür existiert.

Durch den initialen Fokus auf JSON, wird bei jeder Anfrage, unabhängig des gesetzten `Accept`-Header-Felds, mit einer Ressource in ihrer JSON-Representation geantwortet. Das `Content-Type`-Header-Feld einer Antwort, sollte demnach den Wert `application/json` tragen. Die Notwendigkeit für dieses Verhalten ergibt sich auch hier aus der möglichen Schwierigkeit, Header-Felder im HTTP-Client frei und dynamisch setzen zu können.

Sofern möglich, sollte bei jeder Ressourcenanfrage die erwartete Representation explizit über das `Accept`-Header-Feld angegeben werden. 

Beispielanfragen samt -anworten:

**Anfrage eines Gemäldes als JSON-Representation**

```http
GET /v1/paintings/CH_SORW_1925-1b HTTP/1.1
Host: lucascranach.org
Accept: application/json
...
```

**Antwort**

```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
...
```



**Anfrage eines Gemäldes als Image-Representation**

```http
GET /v1/paintings/CH_SORW_1925-1b HTTP/1.1
Host: lucascranach.org
Accept: image/*
...
```

**Antwort**

```http
HTTP/1.1 200 OK
Content-Type: image/jpeg
...
```





## URI-Matrizen

### Person

| Ressource    | GET                   | PUT  | PATCH |
| ------------ | --------------------- | ---- | ----- |
| /persons     | Liste von Personen    | -/-  | -/-   |
| /persons/:id | Daten zu einer Person | -/-  | -/-   |

**Anmerkungen**

Involvierte Personen besitzen keine aus den Rohdaten entnehmbare und eindeutige ID. Hier muss noch überprüft werden, wie Ressourcenduplikate vermieden werden können. Evtl. durch beim Importvorgang vergebene ID, abgeleitet von Datensatzmerkmalen.



### Paintings

| Ressource                      | GET                                                       | PUT  | PATCH |
| ------------------------------ | --------------------------------------------------------- | ---- | ----- |
| /paintings                     | Liste von Gemälden                                        | -/-  | -/-   |
| /paintings/:id                 | Daten zu einem Gemälde                                    | -/-  | -/-   |
| /paintings/:id/involvedPersons | Liste von Personen, die an der Entstehung beteiligt waren | -/-  | -/-   |
| /paintings/:id/publications    | Liste von Publikationen mit Referenzen auf das Gemälde    | -/-  | -/-   |

**Anmerkungen**

Für den Pfad-Parameter `:id`, wird auf die Inventarnummer eines Gemäldes zurückgegriffen.



### Graphics

| Ressource                     | GET                                                       | PUT  | PATCH |
| ----------------------------- | --------------------------------------------------------- | ---- | ----- |
| /graphics                     | Liste von Grafiken                                        | -/-  | -/-   |
| /graphics/:id                 | Daten zu einer Grafik                                     | -/-  | -/-   |
| /graphics/:id/involvedPersons | Liste von Personen, die an der Entstehung beteiligt waren | -/-  | -/-   |
| /graphics/:id/publications    | Liste von Publikationen mit Referenzen auf die Grafik     | -/-  | -/-   |

**Anmerkungen**

Für den Pfad-Parameter `:id`, wird auf die Inventarnummer einer Grafik zurückgegriffen.



### Archival-Documents

| Ressource                            | GET                                                     | PUT  | PATCH |
| ------------------------------------ | ------------------------------------------------------- | ---- | ----- |
| /archival-documents                  | Liste von Archivalien                                   | -/-  | -/-   |
| /archival-documents/:id              | Daten zu einem Archival                                 | -/-  | -/-   |
| /archival-documents/:id/publications | Liste von Publikationen mit Referenzen auf das Archival | -/-  | -/-   |

**Anmerkungen**

Für den Pfad-Parameter `:id`, wird auf die Inventarnummer eines Archivals zurückgegriffen.



### Publications

| Ressource                    | GET                                                          | PUT  | PATCH |
| ---------------------------- | ------------------------------------------------------------ | ---- | ----- |
| /publications                | Liste von Publikationen                                      | -/-  | -/-   |
| /publications/:id            | Daten zu einer Publikation                                   | -/-  | -/-   |
| /publications/:id/references | Liste von Referenzen zu Gemälde-, Grafik- und Archival-Ressourcen | -/-  | -/-   |

### Paginierung
Eine Paginierung der zurückgegeben Daten ist über die Angabe von Query Parametern möglich. Diese können an die URLs der Listenressourcen gehangen werden.

Mögliche Query Parameter, beispielhaft für die Ressource „publications”:

| Ressource                    | GET                                                          | PUT  | PATCH |
| ---------------------------- | ------------------------------------------------------------ | ---- | ----- |
| /publications/?from          | Offset, ausgehend vom ersten Datensatz                       | -/-  | -/-   |
| /publications/?size          | Anzahl der Datensätze, die zurückgegeben werden sollen       | -/-  | -/-   |


**Anmerkungen**

Die Begriffe "Publikation" und "Literatur" werden synonym verwendet.

Eine Referenz stellt hier einen Datensatz dar, aus dem folgende Informationen hervogehen:

* Typ der referenzierten Ressource
* URI-Pfad der referenzierten Ressource
* Daten auf dessen Basis die Verknüpfung zwischen Publikation und referenzierte Ressource besteht
  * Erwähnung auf Seite
  * Katalognummer
  * Abbildung / Tafel
  * evtl. weitere Informationen

