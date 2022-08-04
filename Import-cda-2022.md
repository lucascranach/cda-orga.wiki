## Step 1: Rohdaten bereitstellen
Datensätze in **vollständigen Objektverzeichnissen** in folgendes Verzeichnis legen:

```
/home/mkpacc/CURRENT_IMPORT/_source
```
> Vollständig heißt: alle Rohdaten des Objekts, die nachher online sichtbar sein sollen müssen enthalten sein. 

## Step 2: Suffixe in Lowercase umwandeln
Leider sind die Dateiendungen (*.tif) manchmal auch in Versalien. Das ist nicht optimal. Daher einmal folgendes Script ausführen:

```
php /home/cnoss/cranach-tools/lowercase-tif-suffix.php
```

## Step 3: Dokumente (PDFs) extrahieren und katalogisieren
Die PDF Dateien für Analysen und Reports werden im Verzeichnis */var/www/documents* gehalten. Um diese beim Update an die richtige Stelle zu schieben muss einmal folgendes Skript gestartet werden:

```
php /home/cnoss/cranach-document-tools/process-documents.php
```

Das Skript ist Teil der [Cranach Document Tools](https://github.com/lucascranach/cranach-document-tools). Nach dem Start folgt ein kleiner Dialog, der selbsterklärend ist. Danach müssen mit dem selben Skript die Dokumente katalogisiert werden. Also noch mal das Script anschmeißen und dem Dialog folgen.

## Step 5: Derivate & Tiles von den Bildern erzeugen

### Derivate erzeugen
Für die Nutzung im Web rechnen wir verschiedene Bildgrößen und -formate. Dazu muss das *process-images.php* Script von den [Cranach Image Tools](https://github.com/lucascranach/cranach-image-tools) gestartet werden:

```
php /home/cnoss/cranach-image-tools/process-images.php
```

#### Derivate erzeugen
Hier dem Dialog folgen und «Derivate erzeugen» auswählen. Bitte dabei Quell- und Zielverzeichnis prüfen. Quelldatei sollten hier liegen 
```
/home/mkpacc/CURRENT_IMPORT/_source
```

Das Zielverzeichnis sollte folgendes sein
```
/home/mkpacc/CURRENT_IMPORT/_target
```

#### Tiles erzeugen
Danach das gleiche Skript noch mal starten und diesmal «DZI Tiles erzeugen» auswählen.

## Step 6: Bilder katalogisieren

Dazu auch wieder das *process-images* Skript nutzen und die Option «JSON Dateien erzeugen» wählen.

## Konfiguration
Bei den Skripten sind die Pfade im Kopfbereich der Datei oder in einer gesonderten Konfigurationsdatei `image-tools-config.json` angegeben. Diese bei Bedarf anpassen.

## Step 7: Metadaten extrahieren
Dazu auch wieder das *process-images* Skript nutzen und die Option «Metadaten extrahieren» wählen.

## Step 8: Bild- und Dokumentdaten mit TMS Export zusammen führen

### Vorbereitung
Die erstellten Derivate, Dokumente und Metadaten müssen auf dem Server in folgenden Verzeichnissen liegen:

#### Derivate
```
/home/mkpacc/imageserver-data-hiRes2022
```

#### Dokumente (PDF)
```
/var/www/documents
```

#### IPTC Metadaten
```
/var/www/html/data-proxy/iptc-metadata
```

#### Import Skript
Für die Zusammenführung der Daten wird der [Importer](https://github.com/lucascranach/importer) benötigt. Die XML-Exporte aus TMS müssen im Importer Verzeichnis an folgendem Platz liegen:

```
input
  20220728
    CDA-A_Datenuebersicht_20220728.xml
    CDA-GR_Datenuebersicht_20220728.xml
    CDA-GR_RestDokumente_20220728.xml
    …
```

In der *index.html* muss die Date Variable auf das Datum des Exports angepasst werden:
```
$date = '20220728';
```

> Leider ist die Benamung der Dateien im Export nicht immer ganz sauber. Hier muss häufig händisch korrigiert werden. Der Importer wirft einen Fehler, wenn ein Dateiname nicht passt.

Der Import hat eine `.cache` Verzeichnis für die Bildreferenzen. Falls sie Bestandsbilder geändert haben, muss dieser gelöscht werden.

## Step 9: Artefakte neu generieren

## Step 10: Datenschnittstelle aktualisieren

## Step 11: Aufräumen
