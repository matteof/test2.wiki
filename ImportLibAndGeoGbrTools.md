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
    * create : fornisce 
    * import
    * copy
    * delete
 * source e' il path del raster sorgente o del folder contenente i rasters , nei casi :
    * cmd=info,
    * cmd=import,
    * cmd=copy
 * dest 
 * options
 * srid 
 * interpolation=[nearestneighbour,bilinear,bicubic]


Parameters:
* cmd is mandatory and can be:
    info: to obtain the info on a GBR
    create: to create a new GBR
    import: to import a file or a folder into a newly created GBR
    copy: to copy a file or a folder into an existing GBR
    delete: to delete an existing GBR
* source is the path of the source file for info, or the source folder file in c
ase of -cmd=import
       (parameter ignored by create command)
* dest is the path of the destination file for import, create and delete command
s
       (parameter ignored by info command)
* srid is an optional parameter and it represents the destination EPSG code
       (parameter ignored by info and create command)
* interpolation is an optional parameter and it represents the interpolation mod
e to employ during copies
    possible values are nearest, bilinear, bicubic
       (parameter ignored by info and create command)
* options are the importing options for the ImportLibrary separated by semi-colo
ns (;)
       (parameter ignored by info)
                        for Gbr driver suitable options:
                        - GeoreferencedTiles : indicates if the tiles msut have
georeferences
                        - tileFormat=[Tiff,Jpeg] :indicates if the tiles are in
Tiff format or Jpeg format
                        - jpegQuality=[xx%] :indicates the quality if tileFormat
 is Jpeg
* res is the resolution in case of -cmd=create
       (parameter ignored by info and import)
* bbox is the bounding box of the newly create image
       (parameter ignored by info and import)

