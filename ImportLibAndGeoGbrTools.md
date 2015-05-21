== Caricamento delle coverage (API) ==
La libreria ImportLib fornisce le API per creare un GBR e caricare le coverage all'interno di un unico file GBR.

Le seguenti API sono esposte come funzioni DLL, richiamabili direttamente da C++:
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



== Caricamento delle coverage (GeoGbrTool) ==

GeoGbrTools e' un programma a linea di comando per chiamare le API definite sopra.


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
 * interpolation (opzionale, biolinear per default) rappresenta il modo di interpolazione da usare nella copia, valido per:
     * cmd=import 
     * cmd=copy;
   possibili valori sono:
     * nearestneighbour
     * bilinear
     * bicubic
 * options sono le opzioni di importazione, sono separate ";" (punto-e-virgola).
   Sono specifiche del driver impiegato in scrittura.
   Per un Gbr possibili opzioni sono:
     - GeoreferencedTiles : indica se le tiles in formato tiff sono tiff o geotiff;
     - tileFormat=[Tiff,Jpeg] :indicat se le tiles sono in formato Tiff o Jpeg
     - jpegQuality=[xx%] :indicates the quality if tileFormat
* res ie' la risoluzione da usare nella creaziobn di un'immagine
* bbox e' il bounding box da usare nella creaziobn di un'immagine.

