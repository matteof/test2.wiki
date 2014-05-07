[[TOC]]

= Upload e copia : API WEB/WPS =

Per le interfaccia client Web DbMap CsWps si veda: [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/GcpCopyMap DbMAP CsWps: Upload e copia]



== Servizio di caricamento DEM temporanee !TempDemMgr ==

E' stata aggiunto al pacchetto 3d raster server il servizio !TempDemMgr che implementa:
* caricamento dell' archivio contenente la dem: esso puo' essere un file singolo oppure un archivio in formato zip (nel qual caso viene effettuato unzip nella directory temporanea di upload); permette opzionalmente inoltre di convertire la dem nel formato gbr con piramide, piu' comodo per scopi di visualizzazione (vedi sotto); la conversione in formato gbr e' disabilitabile; ritorna il path del rastersource temporaneo (dem originale, o convertita in gbr) da impiegare per ulteriori operazioni con il Computing Server;
* cancellazione di directory temporanea;

Se si e' vericato un errore, viene ritornato un documento xml con la descrizione dell'errore, altrimenti la risposta e' di tipo plain/text, il contenuto e' specifico della richiesta.
Tutte le operazioni su server vengono fatte in una directory temporanea di tomcat.

=== ''function=!UploadTempFile'' ===

==== Parametri ====

* ''inputMap'' : ''input'' di tipo ''file'' contenente il binario del file da uploadare;
* ''wantGbr'' : (default=1) se uguale a 0 la conversione verso DEM in formato gbr e' disabilitata.

Ritorna il path del rastersource temporaneo (dem originale uploadata, o sua conversione in gbr) da impiegare per ulteriori operazioni con il Computing Server.

=== ''function=!CleanupTempDir'' ===

==== Parametri ====

* ''tempFile'' : path assoluto di file temporaneo, la cartella che lo contiene viene cancellata. Deve essere contenuto dentro una cartella temporanea di Tomcat, altrimenti la cancellazione non viene effettuata.

=== Nota sul formato Gbr con piramide ===

Per completezza segue una breve descrizione del formato raster gbr.
Un raster gbr dotato di piramide si compone dei seguenti files:

* <raster_name>.gbr : e' una tiff che contiene i metadati per le georeferenze e proiezione del raster;
* directory <raster_name>_DATA : si compone di folders che contengono tanti files quanti sono le tiles del livello piu risolto;
* directory <raster_name>_FILES: contiene i livelli di piramide; analogamente al caso del sopravisto livello piu' risolto, per ciascun livello <k> di piramide esistente del raster sono presenti: il file <raster_name>_<k>.tif e la directory  <raster_name>_pyr_<k>_DATA.

Un raster gbr con piramide e' utile se risulta necessario visualizzare ampie porzioni a bassa risoluzione di rastersource di grandi dimensioni, non e' necessario per : 

* visualizzare piccoli rastersource;
* visualizzare piccole porzioni di grandi rastersource al massimo livello di risoluzione;
* copiare direattamente da un rastersource sorgente a rastersource destinazione;
* copiare con Ground Control Points da un rastersource sorgente a rastersource destinazione;

== API WPS di Utilita' !CreateGbr ==

L' API !CreateGbr consente di creare un rastersource di tipo gbr dotato di piramide, copiandovi il contenuto di un rastersource sorgente.

=== Parametri ===

* source : path assoluto o ID del raster sorgente;
* destination (opzionale): path assoluto o ID del raster dem destinazione.

Se destination non e' specificato, e il sorgente e' specificato tramite path assoluto, il path al file .gbr viene creato nella stessa directory del sorgente, con lo stesso nome ed estensione cambiata in .gbr.
Ritorna in formato plain/text "ok", se non ci sono stati errori.

== API WPS !CopyMap ==
La copia diretta puo' essere effettuta programmaticamente tramite la API WPS !CopyMap.
Non e' necessario che i raster sorgente e destinazione siano nello stesso sistema di coordinate.

=== Parametri ===

* source : path assoluto o ID del raster sorgente;
* destination : path assoluto o ID del raster dem destinazione;
* dstBox: area di interesse sul raster destinazione;
* upradeRes (opzionale) : se = 1 e la destinazione e' di tipo RVR, prima della copia essa viene upgradata nella area di interesse alla risoluzione della dem sorgente;

Ritorna in formato plain/text "ok", se non ci sono stati errori.

== API WPS !GcpCopyMap ==
La copia tramite GCP da un raster sorgente ad un raster destinazione puo' essere effettuta programmaticamente tramite la API WPS !GcpCopyMap 
Non e' necessario che i raster sorgente e destinazione siano nello stesso sistema di coordinate.

=== Parametri ===

* source : path assoluto o ID del raster sorgente;
* destination : path assoluto o ID del raster dem destinazione;
* dstBox: area di interesse sul raster destinazione;
* upradeRes (opzionale) : se =1 e la destinazione e' di tipo RVR, prima della copia essa viene upgradata nella area di interesse alla risoluzione della dem sorgente;
* gcpInputFile (opzionale): path assoluto ad un  documento testuale delle coppie GCP;
* gcpInputCsv  (opzionale): documento testuale delle coppie GCP;
* srcX, srcY, dstX, dstY (opzionale): lista delle coordinate dei punti GCP sorgente e destinazione;

Almeno uno dei casi tra gcpInputFile, gcpInputCsv, parametri srcX, srcY, dstX, dstY deve essere presente altrimenti sara' impossibile costruire la trasformazione tra le mappe.

Ritorna in formato plain/text "ok", se non ci sono stati errori.

=== Nota sul formato CSV ===
Il formato del documento per le coppie dei GCPs e' di tipo CSV e precisamente:
{{{
srcX1,srcY1 dstX1,dstY1
srcX1,srcY1 dstX1,dstY1
srcX1,srcY1 dstX1,dstY1
...
...
srcXn,srcYn dstXn,dstYn
}}}