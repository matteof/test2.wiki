== Caricamento delle coverage (API) ==
La libreria ImportLib fornisce le API per creare un GBR e caricare le coverage all'interno di un unico file GBR.

Le seguenti API sono esposte come funzioni DLL, richiamabili direttamente da C++:
 * '''creazione GBR''', funzione che prende in input: la dimensione in pixel dell'immagine, il sistema di riferimento, le coordinate del punto in alto a sinistra e la risoluzione (m/pixel);
 * '''importazione di un coverage in un GBR''': funzione che prende in input il path di un coverage locale (raggiungibile tramite SMB) al GBR e alla DLL e copia il coverage in una GBR esistente; restituisce il bounding box, in proiezione del GBR, del coverage appena caricato;
 * '''caricamento di una cartella''': questa funzione prende in input un path locale di una cartella, esamina i coverage contenuti in questa cartella, crea un GBR con proiezione, risoluzione e dimensione automaticamente adattate ad importare tutti i file nella cartella; restituisce in output l'identificativo del GBR creato e i bounding box delle coverage caricate;
 * ''' richiesta di informazione''': data un identificativo di GBR, questa funzione restituisce informazioni relative all'immagine quali proiezione, scala, bounding box.
Quindi, nel tipico caso d'uso, l'importazione di più coverage puo' avvenire indicando la cartella dove sono presenti i coverage, che dovranno essere coerenti in proiezione e scala, senza la necessità di ciclare sui file di coverage. E' quindi compito del chiamante salvare le informazioni relative ai bounding box delle immagini caricate nella propria base dati, poiché il formato raster GBR non prevede il salvataggio di informazioni vettoriali; il chiamante puo' unire, dissolvendo, tali geometrie in un unico poligono che indica il quadro di unione coperto dall'unico GBR.
Dissolvere i bounding box ha l'effetto benifico di fare in modo che il server DBMap_WMS non richiami più volte il caricamento della stessa immagine per ingombri separati in fase di importazione, ma in realtà uniti nella stessa GBR.


=== ImportLib API ===

La documentazione delle API esposte da ImportLib e' reperibile a:

[http://www.geoflyer.it/abaco/3drasterserver/doc/ImportLib/html/_import_lib__c_8h.html ImportLib C API]

[http://www.geoflyer.it/abaco/3drasterserver/doc/ImportLib/html/class_u_import_lib.html ImportLib C++ API]



== Caricamento delle coverage (GeoGbrTool) ==

GeoGbrTools e' un programma a linea di comando per chiamare le API precedentemente definite, e un documento di riferimento per le API.

