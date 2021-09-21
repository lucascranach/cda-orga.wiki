Für alle Artefakte liegen verschiedene Bildgrößen bereit. Die Größen **xsmall**, **small** und **medium** liegen als JPG komprimierte Dateien vor und enthalten kein Wasserzeichen. Die Größe **origin** liegt ebenfalls als JPG komprimierte Datei vor und enthält ein Wasserzeichen. Sie ist in der Originalgröße der ursprünglichen TIF Datei abgelegt. Darüber hinaus liegt jeweils noch ein Version im [Deep Zoomable Image Format](https://en.wikipedia.org/wiki/Deep_Zoom) vor. 

Die einzelnen Ressourcen und weitere **Metadaten** zu den Artefakten werden in einer **JSON Datei** pro Artefakt bereit gestellt. Diese Datei ist zusammen mit den Bilddateien im Dateisystem organisiert. Die Verzeichnisstruktur wird weiter unten erläutert.

Für das jeweilige Artefakt liegen teils unterschiedliche Abbildungsarten, wie Detail- oder Infrarotaufnahmen vor. Weitere Informationen hierzu finden sich unter [Guidelines images and pdf documents](Guidelines-images-and-pdf-documents).

## Gemälde
Die Bilddateien und die Metadaten zu einem Gemälde sind in einem Artefakt-Verzeichnis zusammengefasst. Der Verzeichnisname setzt sich aus der *Inventarnummer* und dem *Objektnamen* zusammen:

```
"objectName": "FR006",
"inventoryNumber": "CH_SORW_1925-1b",
```

Hieraus ergibt sich folgender Verzeichnisname: [CH_SORW_1925-1b_FR006](https://lucascranach.org/imageserver-2021/CH_SORW_1925-1b_FR006/imageData-1.1.json).

Die verschiedenen Abbildungsarten liegen in Unterverzeichnissen:

```
01_Overall/
02_Reverse/
03_IRR/
04_X-radiograph/
05_UV-light/
06_Detail/
07_Photomicrograph/
08_Conservation/
09_Other/
10_Analysis/
11_RKD/
12_KOE/
13_Transmitted-light/
imageData-1.1.json
```

Die JSON Datei ist wie folgt aufgebaut:

```
{
  "imageStack": {
    "overall": {
      "maxDimensions": [],
      "images": [
        {
          "tiles": {
            "type": "dzi",
            "src": "AT_KHM_GG6905_FR001_2008-08_Overall.dzi",
            "path": "01_Overall"
          }
        },
        {
          "tiles": {
            "type": "dzi",
            "src": "AT_KHM_GG6905_FR001_Image-date-unknown_Overall-001.dzi",
            "path": "01_Overall"
          }
        }
      ]
    },
    "reverse": {
      "maxDimensions": [],
      "images": [
        {
          "tiles": {
            "type": "dzi",
            "src": "AT_KHM_GG6905_FR001_2008-08_Reverse.dzi",
            "path": "02_Reverse"
          }
        }
      ]
    },
    "irr": {
      "maxDimensions": [],
      "images": [
        {
          "tiles": {
            "type": "dzi",
            "src": "AT_KHM_GG6905_FR001_IRR.dzi",
            "path": "03_IRR"
          }
        }
      ]
    },
```
