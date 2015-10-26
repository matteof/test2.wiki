## Caricamento delle coverage (API)
La libreria [[ImportLib]] fornisce le API per creare un GBR e caricare le coverage all'interno di un unico file GBR.

Le seguenti API sono esposte come funzioni DLL, richiamabili direttamente da C / C++:
* **creazione GBR**, funzione che prende in input: la dimensione in pixel dell'immagine, il sistema di riferimento, le coordinate del punto in alto a sinistra e la risoluzione (m/pixel);
* **importazione di un coverage in un GBR**: funzione che prende in input il path di un coverage locale (raggiungibile tramite SMB) al GBR e alla DLL e copia il coverage in una GBR esistente; restituisce il bounding box, in proiezione del GBR, del coverage appena caricato;
* **caricamento di una cartella**: questa funzione prende in input un path locale di una cartella, esamina i coverage contenuti in questa cartella, crea un GBR con proiezione, risoluzione e dimensione automaticamente adattate ad importare tutti i file nella cartella; restituisce in output l'identificativo del GBR creato e i bounding box delle coverage caricate;
* **richiesta di informazione**: data un identificativo di GBR, questa funzione restituisce informazioni relative all'immagine quali proiezione, scala, bounding box.
* **distruzione**: un GBR si compone di un insieme di files e folders; questa funzionalita' consente di eliminare dal filesystem tutto l'insieme di files e folders di un gbr desiderato.

Nel tipico caso d'uso, l'importazione di più coverage puo' avvenire indicando la cartella dove sono presenti i coverage, che dovranno essere coerenti in proiezione e scala, senza la necessità di ciclare esternamente sui file di coverage. E' compito del chiamante salvare le informazioni relative ai bounding box delle immagini caricate nella propria base dati, poiché il formato raster GBR non prevede il salvataggio di informazioni vettoriali.
Tali informazioni verranno restituite al chiamante tramite una opportuna struttura. Il chiamante puo' unire, dissolvendo, tali geometrie in un unico poligono che indica il quadro di unione coperto dall'unico GBR.

### [[ImportLib]] API

La documentazione delle API esposte da [[ImportLib]] e' reperibile a:

[ImportLib C API](http://www.geoflyer.it/abaco/3drasterserver/doc/ImportLib/html/_import_lib__c_8h.html)

[ImportLib C++ API](http://www.geoflyer.it/abaco/3drasterserver/doc/ImportLib/html/class_u_import_lib.html)

** Note **
[[ImportLibSdk]] viene fornito con plugin gdal_ECW_JP2ECW per Win32/Win64/Linux64 al fine di supportare le immagini ECW.
Il plugin gdal_ECW_JP2ECW, linkato verso ECW SDK ecw_sdk_5.2.1 (licenza Desktop Read Only), va posto nella cartella *gdal_plugins* che deve essere contenuto nella stessa directory che contiene la libreria dinamica [[ImportLib]].

## Caricamento delle coverage ([[GeoGbrTool]])
**GeoGbrTools** e' un programma  per chiamare da linea di comando le API definite sopra.
Viene fornito con il suddetto plugin gdal_ECW_JP2ECW che consente l'apertura di immagini ECW.

### Parametri 

[[GeoGbrToools]] usage:
* cmd e' un parametro obbligatorio e puo' valere:
    * info : fornnisce inbformazioni su un sorgente o su un intero folder;
    * create : crea un raster con le caratteristiche desiderate;
    * import : crea un raster con le caratteristiche adeguato a contenere il raster sorgente o il folder sorgente indicato; l'estensione del raster e' automaticamente calcolata come unione delle estensioni dei sorgenti;
    * copy : crea un raster con le caratteristiche desiderate e vi copia il raster sorgente o il folder sorgente indicato; l'estensione del raster e' definita dall' utente;
    * delete : distrugge i files pertinenti del gbr indicato;
* source e' il path del raster sorgente o del folder contenente i rasters , nei casi :
    * cmd=info
    * cmd=import
    * cmd=copy
* dest e' il path del raster destinazione, nei casi:
    * cmd=delete
    * cmd=import
    * cmd=copy
* srid e' lo srid durante la creazion del destinazione;
* interpolation (opzionale, "bilinear" per default) rappresenta il modo di interpolazione da usare nella copia, valido per:
     * cmd=import 
     * cmd=copy;
   possibili valori sono:
     * nearestneighbour
     * bilinear
     * bicubic
* options sono le opzioni di importazione, sono separate da ";" (punto-e-virgola).
   Sono specifiche del driver impiegato in scrittura e per un Gbr possibili opzioni sono:
     - [[GeoreferencedTiles]] : indica se le tiles in formato tiff sono tiff o geotiff;
     - tileFormat=[Tiff,Jpeg] :indica se le tiles sono in formato Tiff o Jpeg;
     - jpegQuality=[xx%] :indica la qualita' in caso di tiles di tipo jpeg;
* res e' la risoluzione da usare nella creazione di un'immagine
* bbox e' il bounding box da usare nella creazione di un'immagine.
* filterExt (opzionale) consente di specificare l'estensione dei files da considerare nel caso il parametro source indichi una directory; tale parametro e' significativo nei casi :
   * cmd=info
   * cmd=copy
   * cmd=import
** Nota **
 I path relativi vengono resi assoluti rispetto alla posizione dell'eseguibile [[GeoGbrtools]].

### Esempi

* Creazione di un Gbr di caratteristiche specificate:


    [[GbrTools]].exe -cmd=create -bbox=1609315.25,5050642.75,1731743.25,5159134.75 -srid=3003 -res=8 -dest=f:/prova.gbr


Output:


    [[GeoGbrTools]] v1.0.0
    Using for CSV : D:/DEVEL/BUILDER/ComputingServer_18.06.12/app/GeoGbrTools/exe/win32-msvc2008//csv
    Using for PROJ4 : D:/DEVEL/BUILDER/ComputingServer_18.06.12/app/GeoGbrTools/exe/win32-msvc2008//csv
     * [[GeoRasterLib]] loading :D:/DEVEL/BUILDER/ComputingServer_18.06.12/app/GeoGbrTools/exe/win32-msvc2008/drivers/3drfDriver.dll
    Setting GDAL_DRIVER_PATH=D:/DEVEL/BUILDER/ComputingServer_18.06.12/app/GeoGbrTools/exe/win32-msvc2008/gdal_plugins/
     * [[GeoRasterLib]] loading :D:/DEVEL/BUILDER/ComputingServer_18.06.12/app/GeoGbrTools/exe/win32-msvc2008/drivers/GdalDriver.dll
     * [[GeoRasterLib]] loading :D:/DEVEL/BUILDER/ComputingServer_18.06.12/app/GeoGbrTools/exe/win32-msvc2008/drivers/GeoGbrDriver.dll
     * [[GeoRasterLib]] loading :D:/DEVEL/BUILDER/ComputingServer_18.06.12/app/GeoGbrTools/exe/win32-msvc2008/drivers/GeoTiffDriver.dll


* Importazione di un ecw in un gbr con tiles di tipo jpeg e quality=95%:

    [[GeoGbrTools]] -cmd=import -source=.\testdata\ecw1\026100w.ecw -dest=.\testdata\test1_95.gbr -srid=3003 -options=tileFormat=jpeg;jpegQuality=95


* Importazione di un folder contenente ecw multipli in un solo gbr con tiles di tipo jpeg e quality=95%:


    [[GeoGbrTools]] -cmd=import -source=.\testdata\ecw3\ -dest=.\testdata\test1_95.gbr -srid=3003 -options=tileFormat=jpeg;jpegQuality=95


* Copia del contenuto di un folder in un gbr preesistente:
 

    [[GeoGbrTools]].exe -cmd=copy -source=f:\mezzocorona\tmp\ -dest=f:\prova.gbr -srid=3003


In tale caso il contenuto della directory **f:\mezzocorona\tmp\**, ossia:

    027120w.ecw 
    027080w.ecw
    026150w.ecw
    026140w.ecw
    026130w.ecw
    026110w.ecw
    026100w.ecw
    026090w.ecw
    026070w.ecw
    026060w.ecw


viene esaminato e se trovato compatibile a livello di modello colore viene copiato 
sul destinazione **f:\prova.gbr**.

Output:

    [[GeoGbrTools]] v1.0.0
    Using for CSV : D:/DEVEL/BUILDER/ComputingServer_18.06.12/app/GeoGbrTools/exe/win32-msvc2008//csv
    Using for PROJ4 : D:/DEVEL/BUILDER/ComputingServer_18.06.12/app/GeoGbrTools/exe/win32-msvc2008//csv
     * [[GeoRasterLib]] loading :D:/DEVEL/BUILDER/ComputingServer_18.06.12/app/GeoGbrTools/exe/win32-msvc2008/drivers/3drfDriver.dll
    Setting GDAL_DRIVER_PATH=D:/DEVEL/BUILDER/ComputingServer_18.06.12/app/GeoGbrTools/exe/win32-msvc2008/gdal_plugins/
     * [[GeoRasterLib]] loading :D:/DEVEL/BUILDER/ComputingServer_18.06.12/app/GeoGbrTools/exe/win32-msvc2008/drivers/GdalDriver.dll
     * [[GeoRasterLib]] loading :D:/DEVEL/BUILDER/ComputingServer_18.06.12/app/GeoGbrTools/exe/win32-msvc2008/drivers/GeoGbrDriver.dll
     * [[GeoRasterLib]] loading :D:/DEVEL/BUILDER/ComputingServer_18.06.12/app/GeoGbrTools/exe/win32-msvc2008/drivers/GeoTiffDriver.dll
    Scanning: f:\mezzocorona\tmp\027120w.ecw
    Scanning: f:\mezzocorona\tmp\027080w.ecw
    Scanning: f:\mezzocorona\tmp\026150w.ecw
    Scanning: f:\mezzocorona\tmp\026140w.ecw
    Scanning: f:\mezzocorona\tmp\026130w.ecw
    Scanning: f:\mezzocorona\tmp\026110w.ecw
    Scanning: f:\mezzocorona\tmp\026100w.ecw
    Scanning: f:\mezzocorona\tmp\026090w.ecw
    Scanning: f:\mezzocorona\tmp\026070w.ecw
    Scanning: f:\mezzocorona\tmp\026060w.ecw
    Importing f:\mezzocorona\tmp\026060w.ecw
    
    Copying f:\mezzocorona\tmp\026060w.ecw
    (1659535 5151525 1666335 5157515)
    
    Importing f:\mezzocorona\tmp\026070w.ecw
    
    Copying f:\mezzocorona\tmp\026070w.ecw
    (1665915 5151695 1672725 5157695)
    
    Importing f:\mezzocorona\tmp\026090w.ecw
    
    Copying f:\mezzocorona\tmp\026090w.ecw
    (1653285 5145795 1660085 5151785)
    
    Importing f:\mezzocorona\tmp\026100w.ecw
    
    Copying f:\mezzocorona\tmp\026100w.ecw
    (1659675 5145965 1666485 5151955)
    
    Importing f:\mezzocorona\tmp\026110w.ecw
    
    Copying f:\mezzocorona\tmp\026110w.ecw
    (1666075 5146145 1672885 5152135)
    
    Importing f:\mezzocorona\tmp\026130w.ecw
    
    Copying f:\mezzocorona\tmp\026130w.ecw
    (1653425 5140235 1660235 5146225)
    
    Importing f:\mezzocorona\tmp\026140w.ecw
    
    Copying f:\mezzocorona\tmp\026140w.ecw
    (1659825 5140415 1666635 5146405)
    
    Importing f:\mezzocorona\tmp\026150w.ecw
    
    Copying f:\mezzocorona\tmp\026150w.ecw
    (1666225 5140585 1673045 5146575)
    
    Importing f:\mezzocorona\tmp\027080w.ecw
    
    Copying f:\mezzocorona\tmp\027080w.ecw
    (1697865 5152655 1704695 5158675)
    
    Importing f:\mezzocorona\tmp\027120w.ecw
    
    Copying f:\mezzocorona\tmp\027120w.ecw
    (1698045 5147105 1704885 5153125)
    
    Info on   f:\mezzocorona\tmp\027120w.ecw
      valid  1
      SRID   32767
      NESW   1698045.2500000000, 5141084.7500000000, 1704885.2500000000, 5153124.7500000000
      scale  0.5000000000m/px
      PAO    1
      width  13680.0000000000
      height 24080.0000000000
      type   RGB
    
    Info on   f:\mezzocorona\tmp\027080w.ecw
      valid  1
      SRID   32767
      NESW   1697865.2500000000, 5146634.7500000000, 1704695.2500000000, 5158674.7500000000
      scale  0.5000000000m/px
      PAO    1
      width  13660.0000000000
      height 24080.0000000000
      type   RGB
    
    Info on   f:\mezzocorona\tmp\026150w.ecw
      valid  1
      SRID   32767
      NESW   1666225.2500000000, 5134594.7500000000, 1673045.2500000000, 5146574.7500000000
      scale  0.5000000000m/px
      PAO    1
      width  13640.0000000000
      height 23960.0000000000
      type   RGB
    
    Info on   f:\mezzocorona\tmp\026140w.ecw
      valid  1
      SRID   32767
      NESW   1659825.2500000000, 5134424.7500000000, 1666635.2500000000, 5146404.7500000000
      scale  0.5000000000m/px
      PAO    1
      width  13620.0000000000
      height 23960.0000000000
      type   RGB
    
    Info on   f:\mezzocorona\tmp\026130w.ecw
      valid  1
      SRID   32767
      NESW   1653425.2500000000, 5134244.7500000000, 1660235.2500000000, 5146224.7500000000
      scale  0.5000000000m/px
      PAO    1
      width  13620.0000000000
      height 23960.0000000000
      type   RGB
    
    Info on   f:\mezzocorona\tmp\026110w.ecw
      valid  1
      SRID   32767
      NESW   1666075.2500000000, 5140154.7500000000, 1672885.2500000000, 5152134.7500000000
      scale  0.5000000000m/px
      PAO    1
      width  13620.0000000000
      height 23960.0000000000
      type   RGB
    
    Info on   f:\mezzocorona\tmp\026100w.ecw
      valid  1
      SRID   32767
      NESW   1659675.2500000000, 5139974.7500000000, 1666485.2500000000, 5151954.7500000000
      scale  0.5000000000m/px
      PAO    1
      width  13620.0000000000
      height 23960.0000000000
      type   RGB
    
    Info on   f:\mezzocorona\tmp\026090w.ecw
      valid  1
      SRID   32767
      NESW   1653285.2500000000, 5139804.7500000000, 1660085.2500000000, 5151784.7500000000
      scale  0.5000000000m/px
      PAO    1
      width  13600.0000000000
      height 23960.0000000000
      type   RGB
    
    Info on   f:\mezzocorona\tmp\026070w.ecw
      valid  1
      SRID   32767
      NESW   1665915.2500000000, 5145694.7500000000, 1672725.2500000000, 5157694.7500000000
      scale  0.5000000000m/px
      PAO    1
      width  13620.0000000000
      height 24000.0000000000
      type   RGB
    
    Info on   f:\mezzocorona\tmp\026060w.ecw
      valid  1
      SRID   32767
      NESW   1659535.2500000000, 5145534.7500000000, 1666335.2500000000, 5157514.7500000000
      scale  0.5000000000m/px
      PAO    1
      width  13600.0000000000
      height 23960.0000000000
      type   RGB
    
     Dissolved bounds:
      NESW   1653285.2500000000, 5134244.7500000000, 1704885.2500000000, 5158674.7500000000

