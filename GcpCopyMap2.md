[[TOC]]

= Upload e copia : API WEB/WPS =

Per le interfaccia client Web DbMap CsWps si veda: [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/GcpCopyMap DbMAP CsWps?: Upload e copia]

== Funzione WPS !CopyMap ==
La copia diretta puo' essere effettuta programmaticamente tramite la funzione WPS !CopyMap 

=== Parametri ===

* source : path assoluto o ID del raster sorgente;
* destination : path assoluto o ID del raster dem destinazione;
* dstBox: area di interesse sul raster destinazione;
* upradeRes (opzionale) : se = 1 e la destinazione e' di tipo RVR, prima della copia essa viene upgradata nella area di interesse alla risoluzione della dem sorgente;

Ritorna "ok" se non ci sono stati errori.

== Funzione WPS !GcpCopyMap ==
La copia tramite GCP puo' essere effettuta programmaticamente tramite la funzione WPS !GcpCopyMap 

=== Parametri ===

* source : path assoluto o ID del raster sorgente;
* destination : path assoluto o ID del raster dem destinazione;
* dstBox: area di interesse sul raster destinazione;
* upradeRes (opzionale) : se =1 e la destinazione e' di tipo RVR, prima della copia essa viene upgradata nella area di interesse alla risoluzione della dem sorgente;
* gcpInputFile (opzionale): path assoluto ad un  documento testuale delle coppie GCP;
* gcpInputCsv  (opzionale): documento testuale delle coppie GCP;
* srcX, srcY, dstX, dstY (opzionale): lista delle coordinate dei punti GCP sorgente e destinazione;

Almeno uno dei casi tra gcpInputFile, gcpInputCsv, parametri srcX, srcY, dstX, dstY deve essere presente altrimenti sara' impossibile costruire la trasformazione tra le mappe.

==== Formato CSV ====
Il formato del documento per le coppie dei GCPs e' di tipo CSV e precisamente:
{{{
srcX1,srcY1 dstX1,dstY1
srcX1,srcY1 dstX1,dstY1
srcX1,srcY1 dstX1,dstY1
...
...
srcXn,srcYn dstXn,dstYn
}}}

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
* directory <raster_name>_FILES: contiene i livelli di piramide; analogamente al caso del sopravisto livello piu' risolto, per ciascun livello <k> di piramide esistente del raster sono presenti: il file <raster_name>_n.tif e la directory  <raster_name>_pyr_<k>_DATA.

Un raster gbr con piramide e' utile se risulta necessario visualizzare ampie porzioni a bassa risoluzione di rastersource di grandi dimensioni, non e' necessario per : 

* visualizzare piccoli rastersource;
* visualizzare piccole porzioni di grandi rastersource al massimo livello di risoluzione;
* copiare direattamente da un rastersource sorgente a rastersource destinazione;
* copiare con Ground Control Points da un rastersource sorgente a rastersource destinazione;

== Funzione WPS di Utilita' !CreateGbr ==

La funzione !CreateGbr consente di creare un rastersource di tipo gbr dotato di piramide, copiandovi il contenuto di un rastersource sorgente.

=== Parametri ===

* source : path assoluto o ID del raster sorgente;
* destination (opzionale): path assoluto o ID del raster dem destinazione.

Se destination non e' specificato, e il sorgente e' specificato tramite path assoluto, il path al file .gbr viene creato nella stessa directory del sorgente, con lo stesso nome ed estensione cambiata in .gbr.

== Jsp di upload !DoUpload.jsp ==

E' stata aggiunta al client DbMap CsWPs la pagina DoUpload.jsp che ha lo scopo di gestire l'upload sul server dell' archivio contenente la dem.
Tutte le operazioni su server vengono fatte in una directory temporanea di tomcat.

=== ''function=!GenerateGcp'' === 

Effettua l'upload della dem sorgente in una cartella temporanea di tomcat (effettua l' unzip se necessario). 
Dopo l'upload, produce un rastersource gbr a partire dalla dem uploadata in modo da poter permetter il settings delle coppie GCPs.

==== Parametri ====

* ''inputMap'' : ''input'' di tipo ''file'' contenente il binario del file da uploadare;
* ''redirect'' : se diverso da 0 al termine dell' upload effettua la redirezione sulla view_gcp.jsp aperta al fine di visualizzare il rastersource gbr prodotto dal sorgente e poter cosi' settare i Ground Control Points;
* ''destMap'' :  path assoluto o id del rastersource destinazione.

=== ''function=!SetMap'' ===

La richiesta ''function=!SetMap'', effettua l'upload della dem su server, eventuale unzip e la copia (con o senza GCP) della dem sorgente sul destinazione.

==== Parametri ====

* ''upgradeRes'' (opzionale) se ="1" il destinazione viene upgradato alla risoluzione del sorgente prima di effettuare la copia;
* ''gcpCsvFile'' (opzionale) ''input'' di tipo ''file'' contenente il documento csv dei Ground Control Point;
* ''gcpCsvInput'' (opzionale) testo contenente il documento csv dei Ground Control Point;
* ''inputMap'' : ''input'' di tipo ''file'' contenente il binario del file da uploadare; dopo l'upload se si tratta di uno zip esso viene unzippato;
* ''destMap'' :  path assoluto o id del rastersource destinazione.
* ''redirect'' : se diverso da 0 al termine della copia effettua la redirezione sulla view.jsp aperta sul destinazione;

Se almeno uno tra i parametri ''gcpCsvFile'' e ''gcpCsvInput'' e' presente, viene effettuata la copia con GCP sul destinazione, altrimenti la copia diretta.
Al termine della copia sul destinazione la directory temporanea viene cancellata.

=== ''function=!CleanupTempDir'' ===

La richiesta ''function=!cleanupTempDir'', effettua la cancellazione della directory temporanea contenente il file di cui viene fornito il path.
Se tale directory non e' una directory temporanea di tomcat, la cancellazione non viene effettuata.

==== Parametri ====
* ''tempFile'' indica il path assoluto del file temporaneo da cancellare. La directory temporanea che lo contiene viene distrutta.
