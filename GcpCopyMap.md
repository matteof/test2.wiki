= Copia su DEM con e senza Ground Control Point =

E' stata esposta l'interfaccia web per accedere alle funzionalita' di copia diretta e tramite Ground Control Point sulla DEM.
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


[[TOC]]

== Copia diretta sulla DEM ==
Se il flag "Use GCP" e' non checkato, la copia sara' diretta. Pertanto:
* verra' uploadato il file scelto tiff, dem, zip ... sul server in una opportuna cartella temporanea; l'archivio zip ha senso se la dem da copiare consiste di piu' files : ad esempio .tfw , tif e .prj nel caso di TIFF non  GEOTIFF, oppure adf e cosi' via;
* se di tipo .zip, l'archivio zip verra' scompattato nella suddetta cartella temporanea;
* verra' invocata la funzione di copia da dem temporanea a dem destinazione del Computing Server;
* Le sopraviste fasi sono visibili tramite una opportuna finestra di log che da' lo stato corrente dell'operazione.
Al termine, in caso di successo, la pagina con la view della dem destinazione verra' refreshata, la finestra di log viene chiusa, la directory temporanea viene cancellata.

[[Image(upload1.jpg)]]

=== !CopyMap ===
La copia diretta puo' essere effettuta programmaticamente tramite la funzione WPS !CopyMap 

==== Parametri ====

* source : path assoluto o ID del raster sorgente;
* destination : path assoluto o ID del raster dem destinazione;
* dstBox: area di interesse sul raster destinazione;
* upradeRes (opzionale) : se = 1 e la destinazione e' di tipo RVR, prima della copia essa viene upgradata nella area di interesse alla risoluzione della dem sorgente;

Ritorna "ok" se non ci sono stati errori.

== Copia sulla DEM tramite Ground Control Point==

Se il flag "Use GCP" e' checkato, la copia necessitera' della definizione dei round Conrol Point. Pertanto:
* verra' uploadato il file scelto tiff, dem, zip ... sul server in una opportuna cartella temporanea; l'archivio zip ha senso se la dem da copiare consiste di piu' files : ad esempio .tfw , tif e .prj nel caso di TIFF non  GEOTIFF, oppure adf e cosi' via;
* se l'archivio zip verra' scompattato nella suddetta cartella temporanea;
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

=== !GcpCopyMap ===
La copia tramite CP puo' essere effettuta programmaticamente tramite la funzione WPS !GcpCopyMap 

==== Parametri ====

* source : path assoluto o ID del raster sorgente;
* destination : path assoluto o ID del raster dem destinazione;
* dstBox: area di interesse sul raster destinazione;
* upradeRes (opzionale) : se =1 e la destinazione e' di tipo RVR, prima della copia essa viene upgradata nella area di interesse alla risoluzione della dem sorgente;
* gcpInputFile (opzionale): path assoluto ad un  documento testuale delle coppie GCP;
* gcpInputCsv  (opzionale): documento testuale delle coppie GCP;
* srcX, srcY, dstX, dstY (opzionale): lista delle coordinate dei punti GCP sorgente e destinazione;

Almeno uno dei casi tra gcpInputFile , gcpInputCsv, parametri srcX, srcY, dstX, dstY deve essere presente altrimenti sara' impossibile costruire la trasformazione tra le mappe.

=== Formato CSV ===
Il formato del documento per le coppie dei GCPs e' di tipo CSV e precisamente:
{{{
srcX1,srcY1 dstX1,dstY1
srcX1,srcY1 dstX1,dstY1
srcX1,srcY1 dstX1,dstY1
...
...
srcXn,srcYn dstXn,dstYn
}}}


== Funzioni di Utilita' ==

=== !CreateGbr ===

La funzione !CreateGbr consente di creare un rastersource di tipo gbr dotato di piramide, copiandoci il contenuto di un rastersource sorgente.
Un rastersource gbr con piramide e' utile se risulta necessario visualizzare ampie porzioni a bassa risoluzione di rastersource di grandi dimensioni, non e' necessario per : 

* visualizzare piccoli rastersource;
* visualizzare piccole porzioni di grandi rastersource al massimo livello di risoluzione;
* copiare direattamente da un rastersource sorgente a rastersource destinazione;
* copiare con Ground Control Points da un rastersource sorgente a rastersource destinazione;

==== Parametri ====

* source : path assoluto o ID del raster sorgente;
* destination (opzionale): path assoluto o ID del raster dem destinazione.

Se destination non e' specificato, e il sorgente e' specificato tramite path assoluto, il path al file .gbr viene creato nella stessa directory del sorgente, con lo stesso nome ed estenionse cambiata in .gbr.
