
(XXX macro: "TOC")

= Upload e copia : DbMAP CsWps=

Per le API WEB/WPS si veda: [Upload e copia WEB/WPS](http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/GcpCopyMap2)


## Copia su DEM con e senza Ground Control Point

E' stata esposta l'interfaccia web per accedere alle funzionalita' di copia diretta e tramite Ground Control Point sulla DEM.

### Copia diretta sulla DEM
Con riferimento alla funzionalita' di upload presente nel client [[DbMap]] [[CsWps]], se il flag "Use GCP" e' non checkato, la copia sara' diretta. Pertanto:
* verra' uploadato il file scelto tiff, dem, zip ... sul server in una opportuna cartella temporanea; l'archivio zip ha senso se la dem da copiare consiste di piu' files : ad esempio .tfw , tif e .prj nel caso di TIFF non  GEOTIFF, oppure adf e cosi' via;
* se di tipo .zip, l'archivio zip verra' scompattato nella suddetta cartella temporanea;
* verra' invocata la funzione di copia da dem temporanea a dem destinazione del Computing Server;
* Le sopraviste fasi sono visibili tramite una opportuna finestra di log che da' lo stato corrente dell'operazione.
Al termine, in caso di successo, la pagina con la view della dem destinazione verra' refreshata, la finestra di log viene chiusa, la directory temporanea viene cancellata.

I formati supportati da specifica sono i seguenti:

||# **Formato file*'||# '*Estensione**||
|| GeoTiff ||  .tif  ||
|| ArcInfo ASCII Grid ||  .asc  ||
|| ArcInfo ASCII Grid ||  .grd  ||
|| ArcInfo Binary Grid ||  .adf  ||
|| USGS ASCII DEM/CDED ||  .dem  ||
|| SRTM DEM ||  .hgt  ||
|| Floating point File ||  .flt  ||

In pratica risulteranno importabili tutti i file supportati da GDAL.

[[attachments/GcpCopyMap/upload1.jpg]]

## Copia sulla DEM tramite Ground Control Point

[[attachments/GcpCopyMap/gcp1.jpg]]

Con riferimento alla funzionalita' di upload presente nel client [[DbMap]] [[CsWps]], se il flag "Use GCP" e' checkato, la copia necessitera' della definizione dei Ground Conrol Point. Pertanto:
* verra' uploadato il file scelto tiff, dem, zip ... sul server in una opportuna cartella temporanea; l'archivio zip ha senso se la dem da copiare consiste di piu' files : ad esempio .tfw , tif e .prj nel caso di TIFF non  GEOTIFF, oppure adf e cosi' via;
* se l'archivio e' di tipo zip, verra' scompattato nella suddetta cartella temporanea;
* verra' invocata la funzione di conversione da dem temporanea a dem in formato GBR con costruzione della piramide per scopi di visualizzazone nel Computing Server; tale dem intermedia e' contenuta nell directory temporanea;
* le sopraviste fasi sono visibili tramite una opportuna finestra di log che da' lo stato corrente dell'operazione.
*Al termine della conversione, in caso di successo, la finestra di log carica una nuova view visualizzante la dem sorgente; questa view e' una versione customizzata della view standard del Computing Server al fine di inserire i Ground Control Point;
* quando i Ground Control Point sono stati inseriti (vedi sezione successiva) si puo' effettuare la copia con tali GCP;
* Al termine dell copia con GCP la view destinazione viene refreshata, la view GCP viene chiusa, la directory temporanea viene cancellata.

### Definizione dei Ground Control Point

All'apertura, la view GCP notifica alla view destinazione che l'ha caricata la sua esistenza.
Questo significa che i picking effettuati con il marker sulla view destinazione vengono notificati alla view GCP. 
Inoltre su tale view e' presente, oltre lo stato del pick effettutato sulla view destinazione, anche il pick effettutato sulla GCP stessa.
In tal modo la view GCP ha a disposizione una coppia di punti, uno sulla view destinazione e uno sulla view GCP che puo' essere aggiunta alla lista delle coppie Ground Control Point che definiscono la trasformazione tra dem destinazione e sorgente.

[[attachments/GcpCopyMap/gcp3.jpg]]

Tale coppia e' mostrata sopra la mappa sorgente; accanto e' disponibile il comando per l'inserimento esplicito **Add Gcp** di tale coppia nella lista delle coppie GCP.
La lista puo' essere cancellata con l' opportuno comando *Clear'' o editata a mano, tramite il comando ''View CSV Gcps* che apre una text-area con il contenuto della lista.

[[attachments/GcpCopyMap/gcp2.jpg]]

Si puo' usare la suddetta text-area per salvare su file o impostare da file la lista delle coppie GCP.
Quando la lista delle coppie GPCe e' ritenuta soddisfacente si puo' effettuare la copia tramite la funzione WPS [GcpCopyMap](http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/GcpCopyMap2#APIWPSGcpCopyMap).
* [upload1.jpg](attachments/GcpCopyMap/upload1.jpg)
* [gcp3.jpg](attachments/GcpCopyMap/gcp3.jpg)
* [gcp1.jpg](attachments/GcpCopyMap/gcp1.jpg)
* [gcp2.jpg](attachments/GcpCopyMap/gcp2.jpg)