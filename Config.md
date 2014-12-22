[[TOC]]

== Nota circa CS_DLL_DIR ==

La variabile di ambiente CS_DLL_DIR punta alla directory che contiene Processor(_dbg).dll.
Se non settata, in fase di caricamento Processor(_dbg).dll provvede a settarla facendola puntare alla directory che lo contiene.

== Parametri Generali di configurazione ==

Nel file config.xml sono presenti i parametri di configurazione :

 * CS_RequestMgrConcurrency :determina il grado di parallelismo del computing server;
 * CS_RequestMgrQueueDepth : determina la lunghezza della coda delle richieste del computing server; default: 80;
 * CS_RasterLibMemCacheMB : imposta il limite della tile cache in memoria della RasterLib; default: 256 MB;
 * CS_RasterLibDiskCacheMB : imposta il limite della tile cache su disco della RasterLib : 1024 MB;
 * CS_RasterLibTempDir : consente di ridefinire la directory dei file temporanei (usata anche per la cache su disco) del computing server; default: %CS_DDL_DIR%/cache;
 * CS_REQUEST_LOG_FILE : abilita il logging delle richieste, e' il path del file di log; default disabilitato.
 * CS_DisableCleanup: se definito, i processi possono evitare di cancellare i files temporanei eventualmente generati durante il calcolo.

== Parametri specifici della visualizzazion procedurale ==

Nel file config.xml possono essere impostati i parametri pertinenti a ProcViewAlgos:

 * PROCEDURAL_POOL_LIMIT : e' il numero di disegnatori procedurali disponibili;
 * PROCEDURAL_NUM_THREAD : e' il numero di thread di ciascun disegnatore procedurale;
 * PROCEDURAL_MAX_ACTIVE : e' il numero massimo di disegnatori procedurali contemporaneamente attivi;


== Parametri specifici di Grass ==

Nel file grasscalculations_config.xml contenuta in algos sono impostabili:

 * ConcurrentTasks : determina il numero massimo di processi GRASS concorrenti ammessi;
 * BaseOutputDir : consente di cambiare la directory dei files temporanei dei processi GRASS;
 * DisableCleanup : disabilita la distruzione dei files temporanei al termine del processo.

Altri parametri impostati in grasscalculations_config (si SCONSIGLIA di modificarli):

 * GDAL_FILENAME_IS_UTF8
 * PROJ_LIB
 * GDAL_DATA
 * GEOTIFF_CSV
 * GISBASE
 * GRASS_VERSION
 * GRASS_PROJSHARE
 * GRASS_GUI
 * GRASS_MESSAGE_FORMAT
 * GRASS_PAGER
 * PATH

Essi tipicamente sono adattati alla piattaforma in uso.