[[TOC]]

== Parametri Generali di configurazione ==

Nel file config.xml sono presenti i parametri di configurazione :

 * RequestMgrConcurrency
 * RequestMgrQueueDepth
 * RasterLibMemCacheMB
 * RasterLibDiskCacheMB
 * RasterLibCacheDir
 * CS_REQUEST_LOG_FILE

== Parametri specifici della visualizzazion procedurale ==

Nel file config.xml possono essere impostati i parametri pertinenti a ProcViewAlgos:

 * PROCEDURAL_POOL_LIMIT
 * PROCEDURAL_NUM_THREAD

== Parametri specifici di Grass ==

Nel file grasscalculations_config.xml contenuta in algos sono impostabili.

 * ConcurrentTasks
 * BaseOutputDir
 * DisableCleanup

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

