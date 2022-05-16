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