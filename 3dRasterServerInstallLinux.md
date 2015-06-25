= Installare 3D Raster Server su Linux =
[[TOC(heading="Table of Contents")]]

In questa pagina e' illustrata l'installazione per la versione Linux Centos 6.5 a 64 bit.

Per la versione windows, [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/3dRasterServerInstall si veda qui]

**ATTENZIONE** e' richiesto che il ''locale'' sia tale per cui i separatori decimali sono i punti (locale en/us), non le virgole (locale it).
Per far cio' e' sufficiente settare la variabile  di ambiente
{{{
export LANG=en_US.UTF-8
}}}
all'atto dell'avvio di Tomcat.

[[BR]]

== Pacchetti da Scaricare ==

=== Librerie ===
 * DLL 3D Raster Server (1.3.6) Versioni Linux 64, Win 64/32:
   * supporto per immagini gbr RGB e grayscale 8 bit nel ComputingServer;
   * nuove funzioni per il calcolo del footprint di immagini aeree a partire dalla DEM;
   * [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/ImportLibAndGeoGbrTools GeoGbrTools] applicativo da riga di comando per la creazione di gbr l'importazione da singolo file o da folder
   * [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/ImportLibAndGeoGbrTools ImportLibSdk] libreria per la creazione e l'importazione programmatica di immagini gbr
   * [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/GeoImageLib GeoImageLibSdk] libreria per l' accesso in lettura di immagini gbr
   Per una lista completa della features si veda [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/3dRasterServerChangeLog ChangeLog]

  [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.3.6_linux64.rar DLL 3D Raster Server (1.3.6) Linux 64 bit] 
 

 * IPP (ATTENZIONE! E' necessaria una licenza per l'uso della libreria IPP)

   [http://www.geoflyer.it/abaco/3drasterserver/ipp7_linux64_redist.rar  ipp7 linux64 redist]

 * Altre librerie : Postgresql, cairo ( da installare con yum install )
  
=== Servlet ===

versione 1.3.6 ( la 1.2.1 e' la minima versione da impiegare su linux ):
 * [http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.3.6.rar 3D Raster Servlet ] : aggiunto supporto piattaforma per linux.
 * [http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.3.6.rar Applicativo client web 1.3.6] : per le feature presenti [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/3dRasterServerInstall#Servlet si veda qui.]

=== Dati di esempio ===

 * [source:/branches/ComputingServer_18.06.12/formats/DbMAPRaster/db/Raster_Format-postgis-1.5.backup "Prototipo di Database di tipo "Raster Format""] ([source:/branches/ComputingServer_18.06.12/formats/DbMAPRaster/doc/ "Documentazione formato"])
 * Dem di esempio [http://www.geoflyer.it/abaco/3drasterserver/test/input/dem_toscana_32m.rar "DEM Toscana 32m"] (dati riservati)
 * [http://www.geoflyer.it/abaco/3drasterserver/procedural_txt_sample.rar "Dati vettoriali classificati del territorio del comune di Empoli"]. Utili per la visualizzazione procedurale. Per l'importazione dei dati in un database si veda [wiki:ProcTxt generazione procedurale delle textures]
 
[[BR]]

== Installazione Pacchetti == 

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

Si dovra' garantire che tali dll siano nel LD_LIBRARY_PATH o nella stessa directory dell'eseguibile che carichera' le shared libraries .so del !ComputingServer.

=== Nota circa dipendenze dei programmi GRASS GIS 7.1===
Se si utilizza la versione GRASS GIS 7.1 fornita insieme al ComputingServer, per il corretto funzionamento dei programmi sottosistema GRASS GIS sono necessarie le seguenti librerie shared :

{{{
libgeos-3.2.0.so
libgdal1.6.0.so.1
libtiff.so.4
}}}
Queste NON sono state fornite con la suddetta versione GRASS 7.1.
Pertanto ci sono le seguenti possibilita':
 * vengono ottenute a parte e installate nella cartella $CS_DLL_DIR/GRASS_7.1/lib/, dove si suppone (vedi sezione successiva) che la variabile di ambiente CS_DLL_DIR contenga la  cartella che contiene le librerie dinamiche .so del Computing Server (es: /Servers/ComputingServer/lib ): 
 * si utilizza una altra versione di GRASS 7.xxx
 * si effettua un relink che si e' visto efficace:
{{{
ln -sf $CS_DLL_DIR/GRASS_GIS_7.1/lib/libgeos-3.2.2.so libgeos-3.2.0.so
ln -sf $CS_DLL_DIR/libgdal.so   libgdal1.6.0.so.1
ln -sf $CS_DLL_DIR/GRASS_GIS_7.1/lib/libtiff.so.3   libtiff.so.4
}}}

=== Installazione Tomcat ===
Prerequisiti
 * '''Java jdk1.6.0_26'''
 * '''Tomcat''' >= 7.0.11 

Se necessario, impostare la variabile d'ambiente JAVA_HOME (oppure JRE_HOME).

[[BR]]


== Variabili d'ambiente ==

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
export LD_PRELOAD==$CS_DLL_DIR/algos/libVistaAlgos.so:/opt/ComputingServer/lib/libopencv_core.so:/opt/ComputingServer/lib/libopencv_imgproc.so:$CS_DLL_DIR/libRasterEdit.so
}}}

* La variabile d'ambiente AFFINITY deve essere impostata come segue:
 {{{
KMP_AFFINITY=none
}}}

[[BR]]
In definitiva e' opportuno effettuare l'impostazioni di tali variabili d'ambiente in un opportuno script di avvio , come si vedra' nella sezione seguente.
Tale script d iavvio puo' benissimo essere setenv.sh situatio in $CATALINA_HOM/bin, accanto a catalina.sh. Un esempio funzionante e':
{{{
export JAVA_HOME=/usr/lib/jvm/jre-1.7.0-openjdk.x86_64
export CS_DLL_DIR=/Servers/ComputingServer/lib/
export LD_LIBRARY_PATH=$CS_DLL_DIR:/Servers/ComputingServer/lib/ipp/:"$CS_DLL_DIR"algos:/usr/lib64
export LD_PRELOAD=$CS_DLL_DIR/algos/libVistaAlgos.so:/Servers/ComputingServer/lib/libopencv_core.so:/Servers/ComputingServer/lib/libopencv_imgproc.so:$CS_DLL_DIR/libRasterEdit.so
export CATALINA_HOME=/Servers/ComputingServer/apache-tomcat-6.0.44
export LANG=en_US.UTF-8
}}}

== Avviare Tomcat ==
=== Script di esempio per far partire Tomcat + !ComputingServer ===

Facendo l'ipotesi che la directory del !ComputingServer sia /opt/ComputingServer e che IPP sia installata in /opt/intel/, uno script che puo' essere usato per far partire Tomcat+!ComputingServer si trova [source:"/branches/ComputingServer_18.06.12/docs/Sample scripts/linux64-gcc4.4/400 EXEC_Tomcat.sh" "qui"].

Si noti che il computing server correntemente ha necessita' di almeno 256 MB per cache in memoria, e circa 200 MB per il procedurale.
 
[[BR]][[BR]]

Un template di script di avvio del computing server e' il seguente:

{{{
#!/bin/sh
#for core dumps
ulimit -c unlimited

export KMP_AFFINITY=none
export CS_BASE_DIR=/opt/ComputingServer

export CS_DLL_DIR=$CS_BASE_DIR/lib/

#logging
export CS_REQUEST_LOG_FILE=/home/devel/cs.log

export LD_LIBRARY_PATH=$CS_DLL_DIR:/opt/intel/lib/intel64/:/opt/intel/ipp/lib/intel64/:"$CS_DLL_DIR"algos:/usr/lib64

#start di tomcat
cd /home/devel/Tomcat_7.0.11_x64/bin/

export LD_PRELOAD=$CS_DLL_DIR/algos/libVistaAlgos.so:/opt/ComputingServer/lib/libopencv_core.so:/opt/ComputingServer/lib/libopencv_imgproc.so:$CS_DLL_DIR/libRasterEdit.so

echo $PATH
echo $LD_LIBRARY_PATH

./catalina.sh run


}}}

== Deploy su Tomcat ==

=== Deploy della 3D Raster Servlet ===

 * Effettuare il deploy dalla pagina "Manager" di Tomcat, i.e.: {{{http://localhost:8080/manager/html}}}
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