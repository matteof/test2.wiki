= Librerie del 3D Raster Server =
Questa pagina contiene una sommaria descrizione delle varie librerie che compongono il 3D Raster Server.
[[TOC]]

[[BR]]
== Introduzione ==
Il 3D Raster Server si inserisce in un contesto ampio. Nasce per la gestione storicizzata di DEM (ossia dei raster 3D) e per la loro modifica con procedure server; questo ha portato alla definizione di un formato su DB.

Il formato è accessibile direttamente tramite una DLL di formato, e tramite la !GeoRasterLib, che permette 'varie operazioni' sui raster.[[BR]]
Utilizzando queste operazioni sono state implementate alcune DLL (Algos) di modifica/aggiornamento/interrogazione delle DEM, che rispettano un protocollo C++ che ne permette la registrazione in una libreria di gestione multithreaded (Processor).
Il Processor, ossia tutte gli algoritmi a lui collegati, sono esposti tramite WPS, implementato a partire da un server opensource Degree; in pratica abbiamo scritto due classi di bridge tra protocollo WPS e DLL ed inserite in Degree.[[BR]]
Per caricare i dati, operazione possibile anche tramite server, ma "inefficiente", abbiamo realizzato un programma DbMAPImporter.

Inoltre una libreria permette di generare "al volo" la mesh a partire dal raster della DEM e da uno degli "errori"; tale libreria è il ponte per 3dToolkit aggiornato che riesce quindi ad accedere ai nuovi dati 3D. 
In futuro sarà possibile restituire la mesh anche in formato standard OGC.

Le librerie di base sono solide, testate e verificate in progetti che lavorano da un anno anche su ingenti quantità di dati (20TB).
Le librerie di elaborazione (algos) sono adattamenti di algoritmi che abbiamo sviluppato negli anni (alcune presenti nel GeoBuilder dal 2006).
La libreria di generazione "al volo" della mesh è di nuova concezione, ma utilizza algoritmi sviluppati nel 2004 internamente e per Navionics.
Le librerie di gestione, instradamento dei processi alcune sono dell'anno scorso, altre nascono nell'integrazione con il WPS.
Il 3dToolkit è una libreria matura (3 anni) a cui sono state aggiunte poche nuove funzioni per interfacciarsi con il nuovo formato.


----
Segue una breve descrizione delle librerie a partire dal basso livello per arrivare al server.


== Formato DbMAPRaster ==

Cominciando dal basso livello è possibile trovare la libreria (DLL) del nuovo formato in
[source:/branches/ComputingServer_18.06.12/formats/DbMAPRaster <repo>\formats\DbMAPRaster\]

Tale libreria è ben documentata oltre ai documenti inviati da te inviati per definire i requisiti (vedi email e trac) ci sono:
- documentazione delle API in Doxygen (generata automaticamente con la configurazione [source:/branches/ComputingServer_18.06.12/formats/DbMAPRaster/doc/Doxyfile <repo>\formats\DbMAPRaster\doc\Doxyfile] )
- documentazione del formato DB ( [source:/branches/ComputingServer_18.06.12/formats/DbMAPRaster/doc <repo>\formats\DbMAPRaster\doc\FormatoRaster_3DRasterServer_vXXX.doc] ).

== !GeoRasterLib == 

La libreria di base per l'accesso, la copia, la modifica delle immagini georeferenziatesi chiama '''!GeoRasterLib''', è composta da un insieme di DLL.

Le funzionalità che lavorano direttamente sulle immagini sono definite nella libreria base '''!RasterLib'''.
Le immagini nelle !RasterLib sono tilate ed hanno le piramidi, per efficienza di visualizzazione e per poter supportare dimensioni di lavoro che non entrano in memoria.
La libreria gestisce la cache delle immagini in memoria, caricamento e rilascio di tile, il caricamento e la cre!azione delle piramidi.
La RasterLib fornisce accesso diretto ai pixel delle immagini, la copia delle immagini, operazioni di maschera e di filtro sulle immagini, operazioni di ridimensionamento (anche con trasformazioni arbitrarie, Remap) con interpolazione (nearest neighbour, bilineare, bicubica), operazioni matematiche su immagini (somma, differenza, moltiplicazione, media, ecc. pixel a pixel), operazione di trasformazione su intere immagini (semplici shift, lineari e affini).
Inoltre la !RasterLib mette a disposizioni strutture e classi di utilità fondamentali per scrivere algoritmi che elaborano le immagini: CImageRectizer, CImageBuffer.

L'accesso ai formati supportati direttamente avviene tramite '''!GeoDrivers'''; tali driver sono plugin estendibili, caricati a runtime (quindi possono essere distribuiti a seconda delle esigenze), per l'accesso ai dati di immagini georiferite. In questo momento nel repository sono presenti, il driver per il formato !DbMAPRaster, !GeoTiff e GBR (quello del DbMAP/GeoBuilder). Questo non significa che non si possono importare altri formati (cfr. ImportLib).

Fa inoltre parte del pacchetto !GeoRasterLib, la libreria '''!ProjectionLib''', che consente la trasformazione di coordinate tra tutte le proiezioni supportate da proj4 (lista).

La libreria !GeoRasterLib unisce le librerie sopra descritte e fornisce ulteriori funzionalità per lavorare su immagini georeferenziate.

La documentazione di questa importante libreria non è disponibile.

== !RasterEdit == 
Libreria basata sulla !GeoRasterLib, è una DLL che fornisce funzioni di alto livello per modificare le DEM.

== !ImportLib == 
Libreria basata sulla !GeoRasterLib e GDAL, è una DLL che fornisce funzioni  di alto livello per importare raster nei formati nativi della !GeoRasterLib a partire da tutti i formati supportati dalla libreria GDAL (e.g. GeoTiff, Oracle Georaster, Ascii Grid, Surfer Grid, ecc....).


== 3dToolKit == 
Libreria che fornisce l'acceso e semplici funzionalita' di analisi delle mesh provenienti da dataset prodotti dal DbMapBuilder e dai nuovi dataset prodotti al volo dalla DEM basati su Database.


== DbMAPRasterImporter == 
Un applicativo C++, con interfaccia grafica sviluppata in Qt, che utilizza direttamente la libreria di formato DbMAPRaster per accedere ai raster nel DB e la DLL ''!ImportLib'' per importare DEM da altri formati al nostro proprietario.

Le immagini attualmente supportate e importate nel DB sono solo DEM, anche se il formato prevede la possibilità di inserire immagini di altro tipo.


== Processor == 
Questa libreria (DLL) è alla base del sistema delle richieste e degli algoritmi plugin.
Definisce un workspace, ossia l'insieme di risorse su cui gli algoritmi possono lavorare (attualmente le risorse sono DEM), definisce un modello estendibile per le richieste (classe base RequestContext), definisce la classe base da cui devono derivare tutti gli algoritmi (plugin con capacità di processing che possono essere caricati runtime) e implementa un sistema di registrazione degli  algoritmi e di arbitraggio (CAlgoAuthority).
I parametri in input e output alle richieste possono essere di vario tipo (ad esempio stringhe, interi, vettoriali, ecc.) e la libreria fornisce delle utility per il parsing delle richieste.

Le librerie che effettuano il processing sono chiamate Algos e vengono caricate runtime, in pratica tali algoritmi sono disponibili e ben descritti dagli XML del WPS;
riportiamo brevemente le librerie plugin e gli algoritmi che implementano:

 * '''!DemAlgos''', implementa gli algoritmi di elaborazione delle DEM, utilizza tra l'altro la libreria RasterEdit:
    - SetZRect
    - SetZOnPolygon
    - SetZOnLine
    - SetProfileOnLineAlgo
    - RewindToTime
    - SetDateTime
    - GetZ
    - GetSlope
    - GetMap : effettua la rasterizzazione. Esiste uno strato web che maschera l'interfaccia WPS e mostra una interfaccia di tipo WMS.
    - GetProfile
    - ComputeFloodPolygon : consente di trovare la regione connessa di esondazione a partire da un punto selezionato.

 * '''!MetaDataAlgos''', implementa gli algoritmi per ottenere i metadati delle risorse nel workspace:
    - GetLayers
    - GetDateTime

 * '''!MeshDataAlgos''', implementa gli algoritmi per ottenere il reperimento di mesh a partire da un raster dem e dal raster degli errori.
    - GetMesh : ritorna porzioni di mesh calcolate al volo a partire dal raster precalcolato degli errori;
    - GetMeshInfo
    - UpdateMesh
    - BuildMesh
    - GetFullMesh : ritorna porzioni di mesh calcolate al volo direttamente a partire dal raster DEM anche a risoluzione variabile tramite triangolazione di Delaunay.


 * '''!ProcTxtAlgos''', implementa gli algoritmi per la generazione di texture procedurali a partire da dati vettoriali:
    - GetProcViewMap : ritorna texture generate proceduralmente sul bounding box richiesto;
    - GetProcViewBounds : ritorna l' area su cui e 'possibile generare proceduralmente le textures.

