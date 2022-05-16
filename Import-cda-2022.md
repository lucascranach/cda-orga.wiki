## Step 1: Rohdaten bereitstellen
Datensätze in vollständigen Objektverzeichnissen in folgendes Verzeichnis legen:

```
/home/mkpacc/CURRENT_IMPORT/_source
```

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

Es folgt ein kleiner Dialog, der selbsterklärend ist. Danach müssen mit dem selben Skript die Dokumente katalogisiert werden. Also noch mal das Script anschmeißen und dem Dialog folgen.