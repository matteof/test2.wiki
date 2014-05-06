
[[TOC]]

= Upload e copia : DbMAP !CsWps=

Per le API WEB/WPS si veda: [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/GcpCopyMap2 Upload e copia WEB/WPS]


== Copia su DEM con e senza Ground Control Point ==

E' stata esposta l'interfaccia web per accedere alle funzionalita' di copia diretta e tramite Ground Control Point sulla DEM.

=== Copia diretta sulla DEM ===
Con riferimento alla funzionalita' di upload presente nel client DbMap CsWps, se il flag "Use GCP" e' non checkato, la copia sara' diretta. Pertanto:
* verra' uploadato il file scelto tiff, dem, zip ... sul server in una opportuna cartella temporanea; l'archivio zip ha senso se la dem da copiare consiste di piu' files : ad esempio .tfw , tif e .prj nel caso di TIFF non  GEOTIFF, oppure adf e cosi' via;
* se di tipo .zip, l'archivio zip verra' scompattato nella suddetta cartella temporanea;
* verra' invocata la funzione di copia da dem temporanea a dem destinazione del Computing Server;
* Le sopraviste fasi sono visibili tramite una opportuna finestra di log che da' lo stato corrente dell'operazione.
Al termine, in caso di successo, la pagina con la view della dem destinazione verra' refreshata, la finestra di log viene chiusa, la directory temporanea viene cancellata.

I formati supportati da specifica sono i seguenti:

||= '''Formato file''' =||= '''Estensione''' =||
|| !GeoTiff ||  .tif  ||
|| !ArcInfo ASCII Grid ||  .asc  ||
|| !ArcInfo ASCII Grid ||  .grd  ||
|| !ArcInfo Binary Grid ||  .adf  ||
|| USGS ASCII DEM/CDED ||  .dem  ||
|| SRTM DEM ||  .hgt  ||
|| Floating point File ||  .flt  ||

In pratica risulteranno importabili tutti i file supportati da GDAL.

[[Image(upload1.jpg)]]

== Copia sulla DEM tramite Ground Control Point ==

Con riferimento alla funzionalita' di upload presente nel client DbMap CsWps, se il flag "Use GCP" e' checkato, la copia necessitera' della definizione dei Ground Conrol Point. Pertanto:
* verra' uploadato il file scelto tiff, dem, zip ... sul server in una opportuna cartella temporanea; l'archivio zip ha senso se la dem da copiare consiste di piu' files : ad esempio .tfw , tif e .prj nel caso di TIFF non  GEOTIFF, oppure adf e cosi' via;
* se l'archivio e' di tipo zip, verra' scompattato nella suddetta cartella temporanea;
* verra' invocata la funzione di conversione da dem temporanea a dem in formato GBR con costruzione della piramide per scopi di visualizzazone nel Computing Server; tale dem intermedia e' contenuta nell directory temporanea;
* le sopraviste fasi sono visibili tramite una opportuna finestra di log che da' lo stato corrente dell'operazione.
*Al termine della conversione, in caso di successo, la finestra di log carica una nuova view visualizzante la dem sorgente; questa view e' una versione customizzata della view standard del Computing Server al fine di inserire i Ground Control Point;
* quando i Ground Control Point sono stati inseriti (vedi sezione successiva) si puo' effettuare la copia con tali GCP;
* Al termine dell copia con GCP la view destinazione viene refreshata, la view GCP viene chiusa, la directory temporanea viene cancellata.

=== Definizione dei Ground Control Point ===

All'apertura, la view GCP notifica alla view destinazione che l'ha caricata la sua esistenza.
Questo significa che i picking effettuati con il marker sulla view destinazione vengono notificati alla view GCP. 
Inoltre su tale view e' presente, oltre lo stato del pick effettutato sulla view destinazione, anche il pick effettutato sulla GCP stessa.
In tal modo la view GCP ha a disposizione una coppia di punti, uno sulla view destinazione e uno sulla view GCP che puo' essere aggiunta alla lista delle coppie Ground Control Point che definiscono la trasformazione tra dem destinazione e sorgente.

[[Image(gcp1.jpg)]]

Tale coppia e' mostrata sopra la mappa sorgente; accanto e' disponibile il comando per l'inserimento esplicito di tale coppia nella lista delle coppie GCP.
La lista puo' essere cancellata con opportuno comando o editata a mano, tramite comando che apre una text-area con il contenuto della lista.

[[Image(gcp2.jpg)]]
Si puo' pensare di usare la suddetta text-area per salvare su file o impostare da file la lista delle coppie GCP.
Quando la lista delle coppie GPCe e' ritenuta soddisfacente si puo' effettuare la copia tramite la funzione WPS GcpCopyMap.


== Appendice : Jsp di upload !DoUpload.jsp ==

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
