== Caricamento delle coverage (API) ==
La libreria ImportLib fornisce le API per creare un GBR e caricare le coverage all'interno di un unico file GBR.

Le seguenti API sono esposte come funzioni DLL, richiamabili direttamente da C / C++:
 * '''creazione GBR''', funzione che prende in input: la dimensione in pixel dell'immagine, il sistema di riferimento, le coordinate del punto in alto a sinistra e la risoluzione (m/pixel);
 * '''importazione di un coverage in un GBR''': funzione che prende in input il path di un coverage locale (raggiungibile tramite SMB) al GBR e alla DLL e copia il coverage in una GBR esistente; restituisce il bounding box, in proiezione del GBR, del coverage appena caricato;
 * '''caricamento di una cartella''': questa funzione prende in input un path locale di una cartella, esamina i coverage contenuti in questa cartella, crea un GBR con proiezione, risoluzione e dimensione automaticamente adattate ad importare tutti i file nella cartella; restituisce in output l'identificativo del GBR creato e i bounding box delle coverage caricate;
 * '''richiesta di informazione''': data un identificativo di GBR, questa funzione restituisce informazioni relative all'immagine quali proiezione, scala, bounding box.
 * '''distruzione''': un GBR si compone di un insieme di files e folders; questa funzionalita' consente di eliminare dal filesystem tutto l'insieme di files e folders di un gbr desiderato.

Nel tipico caso d'uso, l'importazione di più coverage puo' avvenire indicando la cartella dove sono presenti i coverage, che dovranno essere coerenti in proiezione e scala, senza la necessità di ciclare esternamente sui file di coverage. E' compito del chiamante salvare le informazioni relative ai bounding box delle immagini caricate nella propria base dati, poiché il formato raster GBR non prevede il salvataggio di informazioni vettoriali.
Tali informazioni verranno restituite al chiamante tramite una opportuna struttura. Il chiamante puo' unire, dissolvendo, tali geometrie in un unico poligono che indica il quadro di unione coperto dall'unico GBR.

=== ImportLib API ===

La documentazione delle API esposte da ImportLib e' reperibile a:

[http://www.geoflyer.it/abaco/3drasterserver/doc/ImportLib/html/_import_lib__c_8h.html ImportLib C API]

[http://www.geoflyer.it/abaco/3drasterserver/doc/ImportLib/html/class_u_import_lib.html ImportLib C++ API]


** Note **
ImportLibSdk viene fornito con plugin gdal_ECW_JP2ECW per Win32/Win64/Linux64 al fine di supportare le immagini ECW.
Il plugin gdal_ECW_JP2ECW, linkato verso ECW SDK ecw_sdk_5.2.1 (licenza Desktop Read Only), va posto nella cartella ''gdal_plugins'' che deve essere contenuto nella stessa directory che contiene la libreria dinamica ImportLib.

== Caricamento delle coverage (GeoGbrTool) ==

'''GeoGbrTools''' e' un programma  per chiamare da linea di comando le API definite sopra.
Viene fornito con il suddetto plugin gdal_ECW_JP2ECW che consente l'apertura di immagini ECW.

=== Parametri === 

GeoGbrToools usage:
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
     - GeoreferencedTiles : indica se le tiles in formato tiff sono tiff o geotiff;
     - tileFormat=[Tiff,Jpeg] :indica se le tiles sono in formato Tiff o Jpeg;
     - jpegQuality=[xx%] :indica la qualita' in caso di tiles di tipo jpeg;
 * res e' la risoluzione da usare nella creazione di un'immagine
 * bbox e' il bounding box da usare nella creazione di un'immagine.
 * filterExt (opzionale) consente di specificare l'estensione dei files da considerare nel caso il parametro source indichi una directory; tale parametro e' significativo nei casi :
   * cmd=info
   * cmd=copy
   * cmd=import

** Nota **
 I path relativi vengono resi assoluti rispetto alla posizione dell'eseguibile GeoGbrtools.

=== Esempi ===

 * Creazione di un Gbr di caratteristiche specificate:

{{{
GbrTools.exe -cmd=create -bbox=1609315.25,5050642.75,1731743.25,5159134.75 -srid
=3003 -res=8 -dest=f:/prova.gbr
}}}

Log
{{{
GeoGbrTools v1.0.0
Using for CSV : D:/DEVEL/BUILDER/ComputingServer_18.06.12/app/GeoGbrTools/exe/wi
n32-msvc2008//csv
Using for PROJ4 : D:/DEVEL/BUILDER/ComputingServer_18.06.12/app/GeoGbrTools/exe/
win32-msvc2008//csv
 * GeoRasterLib loading :D:/DEVEL/BUILDER/ComputingServer_18.06.12/app/GeoGbrToo
ls/exe/win32-msvc2008/drivers/3drfDriver.dll
Setting GDAL_DRIVER_PATH=D:/DEVEL/BUILDER/ComputingServer_18.06.12/app/GeoGbrToo
ls/exe/win32-msvc2008/gdal_plugins/
 * GeoRasterLib loading :D:/DEVEL/BUILDER/ComputingServer_18.06.12/app/GeoGbrToo
ls/exe/win32-msvc2008/drivers/GdalDriver.dll
 * GeoRasterLib loading :D:/DEVEL/BUILDER/ComputingServer_18.06.12/app/GeoGbrToo
ls/exe/win32-msvc2008/drivers/GeoGbrDriver.dll
 * GeoRasterLib loading :D:/DEVEL/BUILDER/ComputingServer_18.06.12/app/GeoGbrToo
ls/exe/win32-msvc2008/drivers/GeoTiffDriver.dll
}}}

 * Importazione di un ecw in un gbr con tiles di tipo jpeg e quality=95%:
{{{
GeoGbrTools -cmd=import -source=.\testdata\ecw1\026100w.ecw -dest=.\testdata\test1_95.gbr -srid=3003 -options=tileFormat=jpeg;jpegQuality=95
}}}

 * Importazione di un folder contenente ecw multipli in un solo gbr con tiles di tipo jpeg e quality=95%:

{{{
GeoGbrTools -cmd=import -source=.\testdata\ecw3\ -dest=.\testdata\test1_95.gbr -srid=3003 -options=tileFormat=jpeg;jpegQuality=95
}}}
