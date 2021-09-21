<!-- toc -->

## Format

All images need to be saved as uncompressed tif-Files. Documents, drawings, diagrams etc. can also be provided as pdf files. We prefer for original images the highest available resolution! 

### For Scans:
- 35mm slides: 600%, 300dpi, Colour RGB 16 bit, tiff. 
- x-ray plates: 100%, 600dpi, B & W 16 bit, tiff.
- Black and white photographs: 100%, 300dpi, Colour RGB 16 bit, tiff (black background)

> Pleae save all tif-files as RGB or AdobeRGB; 8-Bit(24-bit colour) or 16-bit(48-bit colour)


## File name

For each image a unique **file name (Image ID)** has to be created according to the following standard:

`Countrycode_Institutioncode_InventoryNo._FR(1978)No._imagedate_imagetype-No`

### Examples

```
DK_SMK_DEP4_ FR173_2009-03_Overall.tif
DE_smkp_G2248_FR287_2009-09-02_X-radiograph.tif
UK_NGL_NG291_FR072_1986_IR-photograph.tif
UK_NGL_NG291_FR072_2011-09_IRR.tif
UK_NGL_NG291_FR072_2010_Detail-001.tif
UK_NGL_NG291_FR072_2010_Detail-002.tif
UK_NGL_NG291_FR072_1988-03_Analysis-report.tif
DE_PRIVATE_NONE_FR116B
DE_PRIVATE_NONE_FR-NONE_001 (Nummer wird durch Frau Herrschaft vergeben)
```

### Notes
1. Please provide the date when the image was first generated as the EXIF data may often refer to the date, when an analogue image was scanned.
2. Please use American date format: “2009-10-14”, no problem, if month or day not available. If year not clearly to identify write “c1967” or “1960s”
3. Please avoid any ä, ö, ü etc. and replace any dots “.”in the inventory number by “-“
4. Do not write: `US_MMA_27.7899.23_FR111_2010-09_Overall`<br>Write instead: `US_MMA_27-7899-23_FR111_2010-09_Overall`

We recommend to work with copy and paste when naming files to avoid spelling mistakes.

### Proposal for image types (may be expanded/adapted to needs)

- _Overall
- _Overall-001
- _Overall-002
- _Reverse
- _Reverse-Detail-001
- _Reverse-Detail-002
- _IRR
- _IRR-Detail-001
- _Cross-section
- _Detail
- _X-radiograph
- _Cross-section-UV-light
- _Photomicrograph [taken with a microscope]
- _IR-photograph
- _Cross-section_back-scattered-electron-image
- _Document
- For scans of references add [Author]_[Page-Page]:
- _Document_Schirmer_012-014
- _Analysis-report
- _Treatment-report_001
- _Examination-report-002
- _During-treatment


----

## Image or Document Metadata

In addition to the file name relevant Metadata for each image (similar to a caption in a book publication) has to be provided for image identification according to the following standard.

### Image ID (Country, Institution,  Inv. No., FR, Image date, Image type, No)
See file name

#### Examples

- AT_KHM_GG6905_FR001_c1995_X-radiograph_Detail-1.tif
- DE_GNM_Gm614_FRnone_1994_Cross-section-1.tif
- DE_ ThHStAW_  Reg.Bb.4321fol.34v_before1998_document.tif

### Object creator (Artist, author…)
Creator of painting, letter etc. [Name, Surname, (attributes)]

#### Examples
- Cranach, Lucas
- Cranach, Lucas (attributed)
- unknown


### Object  / object title / description 
Short title of the object, or descript. if no title available (additional object information such as measurements and location may be added if no Inv.No. and no FR No. available).

#### Examples
- Crucifixion
- Portrait of a Young Lady
- Ausgabe, gemeyne Ausgabe, Maler

### Object date
Date of the object [yyyy/mm/dd (about)(before)(after)]

#### Examples
- 1500 (about)
- 1500/06 (about)
- 1523-09-29 (about)

### File type (name) / file source
- Information on generation and source of image/file
- Provide original file name/No. if important for retrieval in local CMS 

#### Examples
- Scan from X-ray film (KHM 22-11509-44)	Scan of 35 mm colour slide 
- [Or for example: Digital born colour photograph]
- Scan of b/w photograph

### Image/document description
(Technical) description, localization of image, additional information that serves identification of image / document, also information on technical equipment.

#### Examples
- X-radiograph detail of Head of Mary Magdalene
- Cross-section from inscription at top edge (original magnification 400x)
- Payment order for pigments from the court’s account books

### Image date
Information when the image was first created.

#### Examples
- 1995
- 1994
- 1998 (about)

### Image created by / rights / credit
Photographed by: Information about the rights holder and copyright status for the image, may include contact or licensing information.

#### Examples
- Kunsthistorisches Museum, Vienna
- Gunnar Heydenreich, Düsseldorf
- Thüringisches Hauptstaatsarchiv, Ernestinisches Gesamtarchiv, Weimar 

### Image source
A reference to / information about the source of image (if additional information is available).

#### Examples
- Kunsthistorisches Museum, Vienna, Paintings Conservation Department
- Cross-section taken 1993; Private archive Heydenreich, EP069
- ThHStAW, Ernestinisches Gesamtarchiv, Reg.Bb.4321, fol.34v

**General Object Metadata** (including measurements, medium etc.) will be collected separately and entered in the Data store. Images will be linked to that. **Image metadata** serves primarily to identify and relate each image.

For a more detailed description of for example a X-radiograph or a cross-section with layer structure and pigments analyzed a separate document may/should be created (this will be embedded in the cda infrastructure in the field “Analysis” and linked with the image)

Metadata can be provided in two ways:
1. You may fill the following template in a word document and save the document with the same file name as the image and send it with the image to us.
2. Alternatively, you may provide us the images without metadata and after the upload of the images to the cda we can provide you an online access to all your images and thus you may enter the metadata subsequently for each of your images.

### Template for all images

```
Object creator:
Object  title / description:
Object date:
File type / file source:
Image/document description:
Image date:
Image created by / rights / credit:
Image source:
```
The template may be filled in English or German (English preferred)

#### Examples:
```
HU_RC_none_FR011_1998_IRR-Detail.tif
HU_RC_none_FR011_1998_IRR-Detail.rtf
```

Field | Data
---|---
Object creator | Lucas Cranach
Object title /description | Martyrdom of St Catherine
Object date | 1508 (about)
File type / file source | Digital image converted from Hamamatsu vidicon
Image/document description | Infrared reflectogram mosaic (Hamamatsu vidicon) Head of St Catherine
Image date | 1998
Image created by / rights / credit | Ingo Sandner, Dresden
Image source | 

### Word list for image description

#### Objekt Autor / Hersteller
vorgegeben

#### Objekt Titel
vorgegeben

#### Objekt Datierung
vorgegeben

#### Dateiart / Beschreibung
Beschreibt Aufnahmeverfahren und Weg der Generierung der vorliegenden Datei, z.B.:
- Digitale Aufnahme
- Scan eines Diapositivs
- Scan eines 35 mm Diapositivs
- Scan eines Schwarz-Weiß-Fotos
- Scan einer Reproduktion
- Scan eines Schwarz-Weiß-Negativs
- Scan eines Dokumentes
- Scan einer IR-Fotografie
- Scan eines Röngtenfilms
- Scan einer UV-Fluoreszenz-Fotografie
- Digitale Montage gescannter Röntgenfilme
- Digitale Montage einer analogen IR-Reflektografie
- Montage digitaler Aufnahmen (Indigo Alpha NIR)

#### Abbildung Beschreibung
Beschreibt Bildinhalt, ggf. mit weiteren Informationen zur Generierung der Abbildung, z.B.:
- Gesamtaufnahme
- Gesamtaufnahme, Rückseite
- Gesamtaufnahme, Streiflicht
- Detail, Gesicht/ Füße / Auge / Signatur etc.
- Mikroskopaufnahme, 10x / 6x, Oberkörper Christus / linke Hand: etc.
- Übersicht zur Lokalisierung der Mikroskopaufnahmen
- Röntgenaufnahme, Gesamtaufnahme / Detail
- Infrarot Reflektografie, Gesamtaufnahme / Detail
- OSIRIS Infrarot-Reflektografie, 900-1700nm
- Querschliff
- Rückseite der Reproduktion /des Fotos

#### Abbildung Datum
JJJJ-MM-TT, z.B.:
- 2008-09-12
- ca. 1905
- vor 2011 
- unbekannt

#### Abbildung Autor / Rechte
Person (Fotograf, Restaurator etc.) und Institution (Museum, Sammlung), z.B.:

- Kunsthistorisches Museum, Wien
- Gunnar Heydenreich, cda
- VAN HAM, Sasa Fuis, Köln
- verwaist
- unbekannt
- Netherlands Institute for Art History (RKD), Den Haag; Max J. Friedländer Archiv

#### Abbildung Quelle
Institution (Museum, Sammlung, Archiv), z.B.:

- Kunsthistorisches Museum, Wien; Gemälderestaurierung
- Archiv Dieter Koepplin, Basel
- cda
- VAN HAM, Köln
- Netherlands Institute for Art History (RKD), Den Haag; Max J. Friedländer Archiv

#### Object creator 
given

#### Object  title / description
given

#### Object date
given

#### File type / file source
- Digital image
- Scan of colour slide
- Scan of 35 mm colour slide
- Scan of black and white photograph
- Scan of reproduction
- Scan of black and white negative 
- Scan of a document
- Scan of IR-photograph
- Scan of a X-ray film
- Scan of UV-fluorescence photograph
- Digital assembly of scanned X-ray films
- Digital assembly of analogue IR-Reflectogram
- Assembly of digital images (Indigo Alpha NIR)
- Digital image converted from Hamamatsu vidicon
- Digital mosaic converted from Hamamatsu vidicon

#### Image / document description
- Overall
- Overall, reverse
- Detail, face / feet / eye / signature…
- Photomicrograph, 10x / 6x, left hand / torso: …
- Location of the Photomicrographs
- X-Radiograph, overall / detail
- Infrared Reflectogram, overall / detail
- OSIRIS Infrared-Reflectogram, 900-1700nm
- Cross-section
- Reverse of photograph / reproduction

#### Image date
YYYY-MM-DD, z.B.:
- 2008-09-12
- c. 1905
- before 2011
- unknown

#### Image created by / rights / credit
Person (Photographer, Conservator) & Institution (Museum, Collection), z.B.:
- Kunsthistorisches Museum, Vienna
- Gunnar Heydenreich, cda
- Van Ham, Sasa Fuis, Köln
- unknown

#### Image source
Institution (Museum, Collection, Archive), z.B.:
- Kunsthistorisches Museum, Vienna; Paintings Conservation Department
- Dieter Koepplin Archive, Basel
- cda
- Van Ham, Köln





----

## Organisation of images

All images are organized in folders and we would be grateful if you may provide us the images in folders named as follows:

### Grouping level: Countrycode_City(6)

Example: 
```
DE_Kassel(5)
```

### Top folder named: Countrycode_Institutioncode_InventoryNo._FR(1978)No.

Examples:
```
DK_SMK_DEP4_ FR173
DE_smkp_G2248_FR287
UK_NGL_NG291_FR072
```

### Subfolders named:
```
01_Overall
02_Reverse
03_IRR
04_X-radiograph
05_UV-light
06_Detail
07_Photomicrograph
08_Conservation
09_Other
10_Analysis
11_RKD
12_KOE
13_Transmitted-light
```

Images and pdfs (and possibly also the metadata documents) are provided in one or more of these subfolders. The name of the folder should not be changed.


----

## Images from Friedländer Archive

Concering images provided by the RKD, The Hague:

### Zum RKD Ordner

Dieser Ordner enthält wieder Unterordner (nach Bedarf kann z.B. auch nur 01_Overall verwendet werden):
```
01_Overall
02_Reverse
03_IRR
04_X-radiograph
05_UV-light
06_Detail
07_Photomicrograph
08_Conservation
```

Die Abbildungen vom RKD werden nach folgendem Muster benannt:

- Datierung “1945” nur wenn bekannt, ansonsten kein Eintrag
- Overall-001 etc. wieder von 001 beginnend, unabhängig von Nummerierung in übergeordnetem 01_Overall-Ordner
- Bei Scans von Vorder- und Rückseite der Fotografien oder Dokumente -001r und -001v (recto, verso) nutzen.
- Scans von Dokumenten werden abhängig vom Inhalt in Ordner Conservation, Other… einsortiert.

> Wichtig: Keine Sonderzeichen, keine Punkte, keine Klammern in Dateibenennung verwenden.

```
DE_SKD_GG1906A_FR014_1945_RKD_Overall-001
DE_SKD_GG1906A_FR014_RKD_Overall-002r
DE_SKD_GG1906A_FR014_RKD_Overall-002v
DE_SKD_GG1906A_FR014_RKD_Overall-003
DE_SKD_GG1906A_FR014_2007-10-11_RKD_Document-001r
DE_SKD_GG1906A_FR014_2007-10-11_RKD_Document-001v
```




----

## Images of paintings in private ownership

Concerning images provided from paintings in private collections
- Jedes Bild bekommt an der Stelle der Inventarnummer eine dreiteilige Bezeichnung, bestehend aus „NONE“ + Kürzel der Besitzer + dreistelliger Nummer
- „NONE“ weist darauf hin, dass das Bild keine Inventarnummer hat
- Das Kürzel der Besitzer wiederholt sich in der Benennung, doch lässt sich auf diese Weiser eine Dopplung ausschließen und auch einige Museen haben vor ihren Inv.-Nummern die Buchstaben ihrer Kürzel 
- Die dreistellige Nummer ist durchlaufend, bei allen Bildern in Privatbesitz (egal in welchem Land sich die Sammlung befindet), bei Bildern in Kirchenbesitz beginnt die Nummerierung mit jeder Kirche von neuem

### Examples

#### Dom zu Meißen

```
DE_DM_NONE-DM001_FR222
DE_DM_NONE-DM002_FR-none
```

#### Privatbesitz
```
BE_PRIVATE_NONE-P001_FR-none
BE_PRIVATE_NONE-P002_FR358B
CH_PRIVATE_NONE-P003_FR-none
CH_PRIVATE_NONE-P004_FR042
DE_PRIVATE_NONE-P005A_FR-none
DE_PRIVATE_NONE-P005B_FR-none
DE_PRIVATE_NONE-P007_FR166A
UNKNOWN_PRIVATE_NONE-P008_FR-none
UNKNOWN_PRIVATE_NONE-P009_FR055
```
