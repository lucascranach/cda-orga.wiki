Für alle Artefakte stehen verschiedene Bildgrößen bereit. Die Bildgrößen **xsmall**, **small** und **medium** liegen als JPG komprimierte Dateien vor und enthalten kein Wasserzeichen. Die Bildgröße **origin** liegt ebenfalls als JPG komprimierte Datei vor und enthält ein Wasserzeichen. Sie ist in der Originalgröße der ursprünglichen TIF Datei abgelegt. Darüber hinaus liegt jeweils noch eine Version im [Deep Zoomable Image Format](https://en.wikipedia.org/wiki/Deep_Zoom) vor. 

Die einzelnen Ressourcen und weitere **Metadaten** zu den Artefakten werden in einer **JSON Datei** pro Artefakt bereit gestellt. Diese Datei ist zusammen mit den Bilddateien im Dateisystem organisiert. Die Verzeichnisstruktur wird weiter unten erläutert.

Für das jeweilige Artefakt liegen teils unterschiedliche Abbildungsarten, wie Detail- oder Infrarotaufnahmen vor. Weitere Informationen hierzu finden sich unter [Guidelines images and pdf documents](Guidelines-images-and-pdf-documents).

## Metadaten

Die Bilddateien und die Metadaten zu einem Artefakt sind in einem Verzeichnis zusammengefasst. Die verschiedenen Abbildungsarten liegen in Unterverzeichnissen. Ein Artefakt muss nicht alle Abbildungsarten enthalten, es enthält jedoch immer die Abbildungsart **overall** im Unterverzeichnis **01_Overall**. Folgende Abbildungsarten sind möglich:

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

Die JSON Datei referenziert die verschiedenen *Abbildungsarten*, die verfügbaren *Bildgrößen* sowie einige Metadaten. Sie ist wie folgt aufgebaut.

```
{
  "imageStack": {
    "overall": {
      "maxDimensions": {
        "width": "5049",
        "height": "7018"
      },
      "images": [
        {
          "medium": {
            "dimensions": {
              "width": "600",
              "height": "762"
            },
            "src": "AT_KHM_GG6905_FR001_2008-08_Overall-m.jpg",
            "path": "01_Overall"
          },
          "tiles": {
            "type": "dzi",
            "src": "AT_KHM_GG6905_FR001_2008-08_Overall.dzi",
            "path": "01_Overall"
          },
          "origin": {…},,
          "small": {…},
          "xsmall": {…},
        }
      ]
    },
    "reverse": {
      "maxDimensions": {
        "width": "2675",
        "height": "3392"
      },
      "images": […]
    },
    […]
  }
}
```

----

## Gemälde

Der Verzeichnisname für das Artefakt-Verzeichnis bei Gemälden setzt sich aus der *Inventarnummer* und dem *Objektnamen* zusammen:

```
"objectName": "FR006",
"inventoryNumber": "CH_SORW_1925-1b",
```

Hieraus ergibt sich folgender Verzeichnisname für obiges Beispiel: [CH_SORW_1925-1b_FR006](https://lucascranach.org/imageserver-2021/CH_SORW_1925-1b_FR006/imageData-1.1.json).

----

## Grafiken

Bei den Grafiken wird zwischen **Abzügen** und **Repräsentanten** unterschieden. Repräsentanten stehen für eine Druckplatte, mit der mehrere Abzüge, teils auch in verschiedenen *Auflagen* und *Zuständen* erstellt wurden. Ein Repräsentant enthält somit ein oder mehrere Abzüge.

### Repräsentanten
Der Verzeichnisname für das Artefakt-Verzeichnis bei Grafik Repräsentanten sich aus der *Inventarnummer* dem Präfix *GWN_* zusammen.

```
"inventoryNumber": "ANO_HVI-8_7-1",
```

Hieraus ergibt sich folgender Verzeichnisname für obiges Beispiel: [GWN_ANO_HVI-8_7-1](https://lucascranach.org/imageserver-2021/GWN_ANO_HVI-8_7-1/imageData-1.1.json).

### Abzüge
Der Verzeichnisname für das Artefakt-Verzeichnis bei Grafik Abzügen sich aus der *Inventarnummer* dem Präfix *G_* zusammen.

```
"inventoryNumber": "AT_A_DG1929-171",
```

Hieraus ergibt sich folgender Verzeichnisname für obiges Beispiel: [G_AT_A_DG1929-171](https://lucascranach.org/imageserver-2021/G_AT_A_DG1929-171/imageData-1.1.json).

----

----

## Archivalien
tbd
