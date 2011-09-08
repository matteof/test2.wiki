= Configurazione risorse di processo =

La discussione ha riguardato una sorta di "workspace" che rappresenti l'insieme delle risorse disponibili che possono essere utilizzate da un processo. Un processo per soddisfare una richiesta utilizza uno o più risorse ( raster source ) a cui accede via GeoRasterLib.

Inizialmente si è valutata la possibilità di utilizzare una struttura già esistente ( nostra o standard ), per vantaggi di compatibilità, disponibilità di strumenti di editing. La proposta è stata bocciata.

Sono stati individuati 3 gruppi ( livelli ) di informazioni relative a un processo. Questi 3 gruppi sono isolati in 3 strutture distinte [wiki:minute110208 "link ai formati"].

* lista risorse ( a livello di rasterlib )
* lista risorse da utilizzare per il singolo processo ( indicate per id )
* descrizione processo ( per degree )

La lista risorse elenca tutte le risorse (Geo)RasterSource disponibili. Per ogni risorsa ci sono le informazioni necessarie per il caricamento ( filename, formato,...) e un identificativo. Oltre alla lista delle risorse, possono essere indicate delle relazioni tra le varie risorse ( ad esempio, alpha di... ).

La lista risorse di un singolo processo ( dove le risorse sono indicate per id ) può ridefinire le relazioni, in base alle esigenze del processo






