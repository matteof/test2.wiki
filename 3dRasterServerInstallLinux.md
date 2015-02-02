= Installare 3D Raster Server su Linux =
[[TOC(heading="Table of Contents")]]
[[BR]]

In questa pagina e' illustrata l'installazione per la versione Linux Centos 6.5 a 64 bit.

Per la versione windows, [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/3dRasterServerInstall si veda qui]

== Pacchetti da Scaricare ==

=== Librerie ===
 * 3D Raster Server (1.X.0) Versione Linux 64:

  [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.X.0_linux64.rar DLL 3D Raster Server (1.X.0) Linux 64 bit] 

 * IPP

   [http://www.geoflyer.it/abaco/3drasterserver/ipp7_linux64_redist.rar  ipp7 linux64 redist]

 * Altre librerie : Postgresql, cairo ( da installare con yum install )
  
=== Servlet ===

versione 1.2.1 ( e' la minima versione da impiegare su linux ):
 * [http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.X.1.rar 3D Raster Servlet ] : aggiunto supporto piattaforma per linux.
 * [http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.X.1.rar Applicativo client web 1.X.1] : per le feature presenti [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/3dRasterServerInstall#Servlet si veda qui.]

=== Pacchetti Opzionali ===

 * [source:/branches/ComputingServer_18.06.12/formats/DbMAPRaster/db/Raster_Format_.backup "Prototipo di Database di tipo "Raster Format""]  - broken link ([source:/branches/ComputingServer_18.06.12/formats/DbMAPRaster/doc/ "Documentazione formato"])
 * Dem di esempio [http://www.geoflyer.it/abaco/3drasterserver/test/input/dem_toscana_32m.rar "DEM Toscana 32m"] (dati riservati)
 * [http://www.geoflyer.it/abaco/3drasterserver/procedural_txt_sample.rar "Dati vettoriali classificati del territorio del comune di Empoli"]. Utili per la visualizzazione procedurale. Per l'importazione dei dati in un database si veda [wiki:ProcTxt generazione procedurale delle textures]
 
[[BR]][[BR]]

== Installazione == 

=== Cartella del !ComputingServer ===
 * Definire una cartella home che ospiti il 3D Raster Server.[[BR]] 
 Supponiamo sia {{{/opt/ComputingServer/}}}[[BR]]

 * Scompattare in tale cartella il pacchetto "DLL 3D Raster Server". Al termine, l'albero delle cartelle sara' il seguente:
{{{
/opt/ComputingServer/
                    /cache
                    /conf
                         /grass
                         /procview
                    /csv
                    /import
                    /lib
                         /algos
                         /drivers
                         /gdal_plugins
                         /GRASS_GIS_7.1
}}}

=== IPP ===
Installare la libreria IPP. Alternativamente, se si vuole evitare di installare IPP, un pacchetto rar contenente soltanto i .so di IPP per linux puo' essere scaricato [http://www.geoflyer.it/abaco/3drasterserver/ipp7_linux64_redist.rar qui.]

Ci si aspetta che dopo l'installazione di IPP la variabile LD_LIBRARY_PATH contenga anche le directory delle dll di IPP, del tipo: 
 * /opt/intel/composerxe-2011/lib/intel64
 * /opt/intel/ipp/lib/intel64
Se necessario impostare manualmentte la variabile LD_LIBRARY_PATH (come descrito piu' avanti).

=== Librerie di terze parti ===

* Installare le librerie per la connessione a postgres : yum install postgres-devel

* Installare le librerie Cairo (per la visualizzazione procedurale) :yum install libcairo

Si dovra' garantire che tali dll siano nel LD_LIBRARY_PATH o nella stessa directory dell'eseguibile che carichera' i .so del !ComputingServer.

=== Installazione Tomcat ===
Prerequisiti
 * '''Java jdk1.6.0_26'''
 * '''Tomcat''' >= 7.0.11 



== Variabili di ambiente ==

* Impostare la variabile d'ambiente CS_DLL_DIR in modo che punti alla cartella che contiene le librerie dinamiche del Computing Server:
 {{{
export CS_DLL_DIR=/opt/ComputingServer/lib
}}}

* La variabile d'ambiente LD_LIBRARY_PATH deve contenere il percorso della cartella $CS_DLL_DIR, oltre alle  sue sottocartelle contenenti librerie dinamiche ausiliarie.
 Essa deve includere anche il path per raggiungere le librerie IPP.[[BR]] 
 Per esempio: 
 {{{
export LD_LIBRARY_PATH=$CS_DLL_DIR:$CS_DLL_DIR/drivers/:$CS_DLL_DIR/algos/:$CS_DLL_DIR/gdal_plugins/
:/opt/intel/composer_xe_2011_sp1/lib/intel64/:/opt/intel/ipp/lib/intel64/:/usr/lib64
}}}

* La variabile d'ambiente LD_PRELOAD deve essere impostata come segue:

 {{{
export LD_RUN_PATH=$CS_DLL_DIR:/opt/intel/ipp/lib/intel64/:/opt/intel/composer_xe_2011_sp1/lib/intel64/
}}}

* La variabile d'ambiente LD_PRELOAD deve essere impostata come segue:

 {{{
export LD_PRELOAD=$CS_DLL_DIR/libtiff.so:$CS_DLL_DIR/libgeotiff.so:$CS_DLL_DIR/libopencv_core.so
:$CS_DLL_DIR/libgdal.so:$CS_DLL_DIR/libopencv_imgproc.so:$CS_DLL_DIR/libRasterEdit_dbg.so
:$CS_DLL_DIR/gdal_plugins/ogr_OCI.so
}}}


* La variabile d'ambiente AFFINITY deve essere impostata come segue:

{{{
KMP_AFFINITY=none
}}}



==== Script di esempio per far partire Tomcat+ComputingServer ====

Si supporra' che la directory del ComputingServer sia
{{{
CS_DLL_DIR=/opt/ComputingServer
}}}
In questo esempio i .so (vanno scaricati a parte) di accesso a oracle sono stati posti in $CS_DLL_DIR/OCI/so

Inoltre si assumera' che IPP sia installata in /opt/intel/, pertanto andranno aggiunte le cartell:

{{{
/opt/intel/composer_xe_2011_sp1/lib/intel64/
/opt/intel/ipp/lib/intel64/
}}}

Uno script che puo' essere usato per far partire Tomcat+ComputingServer e' il seguente:
{{{
#!/bin/sh

export KMP_AFFINITY=none
export CS_BASE_DIR=/opt/ComputingServer

export CS_DLL_DIR=$CS_BASE_DIR/
#export CS_DisableCleanup=1

#logging
export CS_REQUEST_LOG_FILE=/home/devel/cs.log

#dylink
export LD_RUN_PATH=$CS_DLL_DIR/lib:/opt/intel/ipp/lib/intel64/:/opt/intel/composer_xe_2011_sp1/lib/intel64/
export LD_LIBRARY_PATH=$CS_DLL_DIR/lib:$CS_DLL_DIR:$CS_DLL_DIR/drivers/:$CS_DLL_DIR/OCI/so/:$CS_DLL_DIR/algos/:/opt/intel/composer_xe_2011_sp1/lib/intel64/:/opt/intel/ipp/lib/intel64/:/usr/lib64
export LD_PRELOAD=$CS_DLL_DIR/lib/libopencv_core.so:$CS_DLL_DIR/lib/libgdal.so:/$CS_DLL_DIR/lib/libopencv_imgproc.so:$CS_DLL_DIR/drivers/ogr_OCI.so:$CS_DLL_DIR/algos/libDemAlgos.so

#start di tomcat
cd /home/devel/Tomcat_7.0.11/bin/
./catalina.sh run

}}}

[[BR]][[BR]]



Si noti che il computing server correntemente ha necessita' di almeno 256 MB per cache in memoria, e circa 200 MB per il procedurale.

=== Configurazione Tomcat ===
Modifiche effettuate su Tomcat per il deploy:
 * Cartella "bin": aggiunto uno start.sh con indicazione delle cartelle JAVA_HOME (oppure JRE_HOME) e CS_DLL_DIR: [attachment:start.sh]
 * Modificati gli attributi delle cartelle "work" e "webapps": tolto solo lettura, e acconsentito accesso/controllo a tutti gli utenti.

Con $CATALINA_HOME indichiamo la directory di installazione di Tomcat

[[BR]][[BR]]

== Deploy su Tomcat ==

=== Deploy della 3D Raster Servlet ===

 * Effettuare il deploy dal [http://localhost:8080/manager/html "Manager"]
 * Installare WAR "3D Raster Servlet" (vedi link precedente)
 * In caso di problemi di Cross Domain Scripting vedi [wiki:CsProcessletIntoDegreeTre#ProblemidiCrossdomainscripting XDS]

=== Deploy dell'applicazione web di test ===
 * Installare  WAR "Applicativo web di test" (vedi link precedente)
 * Configurare oppurtunamente l'indirizzo di test.

[[BR]][[BR]]


== Importare 3D Rasters ==

Per l'importazione dei Rasters si veda [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/3dRasterServerInstall#Importare3DRasters qui].


== Importazione dei dati per la generazione procedurale ==

Per il caricamento dei dati vettoriali si veda [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/ProcTxt#Caricamentodeidativettoriali >qui].

Per la configurazione del processo !GetProcViewMap si veda [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/ProcTxt#ConfigurazionedelprocessoGetProcViewMap >qui],

[[BR]][[BR]]

== Programma di test ==
 * Accedere all'applicativo web di test [http://www.geoflyer.it/stoc3/DbMAP_CsWps/]  


[[BR]][[BR]]