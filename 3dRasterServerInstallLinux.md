= Installare 3D Raster Server =
[[TOC(heading="Table of Contents")]]
[[BR]]

Le istruzioni in questa pagina si riferiscono alla versione Windows 32 bit.
Per l'installazione della versione Linux Centos a 64 bit, [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/3dRasterServerInstallLinux si veda qui]

== Pacchetti da scaricare ==

 I pacchetti non sono ancora nel nostro sistema di rilasci con versionamento (apprelease), perché la versione è preliminare. In futuro saranno spostati.

=== Librerie ===
 * 3D Raster Server (1.2.1) Versione Linux 64:

  [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_linux64_1.2.1.rar DLL 3D Raster Server (1.2.1) Linux 64 bit] 

  
=== Servlet ===

versione 1.2.1 ( e' la minima versione da impiegare su linux ):
 * [http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.2.1.rar 3D Raster Servlet ] : aggiunto supporto piattaforma per linux.
 * [http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.2.1.rar Applicativo client web 1.2.1] : linea di vista, calcolo statistiche.

=== Database ===
 * [source:/branches/ComputingServer_18.06.12/formats/DbMAPRaster/db/Raster_Format.backup "Dal repository SVN"]
 * [source:/branches/ComputingServer_18.06.12/formats/DbMAPRaster/doc/ "Documentazione formato"]

=== Dati di esempio ===
 * [http://www.geoflyer.it/abaco/3drasterserver/Dem_Toscana_32m.rar "DEM Toscana 32m"] (dati riservati)
 * [http://www.geoflyer.it/abaco/3drasterserver/procedural_txt_sample.rar "Visualizzazione procedurale: dati vettoriali classificati del territorio del comune di Empoli"] Per l'importazione si veda [wiki:ProcTxt generazione procedurale delle textures]
 
[[BR]][[BR]]

== Prerequisiti di sistema == 


=== Cartella CS_DLL_DIR ===
 * Definire una cartella home che ospiti le DLL  e i file di configurazione del 3D Raster Server.[[BR]]
 Supponiamo sia {{{/opt/ComputingServer/}}}

 * Aggiungere una variabile di ambiente che punti a tale cartella.
[[Image(Cattura2.PNG)]]

 * Scompattare in tale cartella il pacchetto " DLL 3D Raster Server"

=== Variabile LD_LIBRARY_PATH ===

La variabile d'ambiente LD_LIBRARY_PATH deve contenere il percorso della cartella home $CS_DLL_DIR.
Ad esempio l'avvio del server puo' essere effettuato come segue:

{{{

export CS_DLL_DIR=/opt/ComputingServer/

set LD_LIBRARY_PATH=$CS_DLL_DIR:$LD_LIBRARY_PATH
	 
set JAVA_HOME=/opt/jav/jdk1.6.0_26

catalina start

}}}

Nelle prossime releases ( > 1.0.0) del ComputingServer (Processor.dll > 1.0.0.2) questo requisito verra' rimosso.

Inoltre le DLL ausiliarie potranno trovarsi indifferentemente oltre che nelle directory del PATH anche in:

* ComputingServer
* ComputingServer\algos
* ComputingServer\drivers

=== Librerie di terze parti ===

* Installare [http://www.postgresql.org/download/ "Postgres 9.x 32bit"] con estensione PostGIS [http://postgis.refractions.net/download/windows/pg91/postgis-pg91-setup-1.5.4-2.exe "PostGIS 32bit"]
NOTA: Nel caso si installi Postgres  9.2 occorre l'estensione PostGIS 2, e occorre eseguire lo script legacy.sql che si trova nella directory
C:\Program Files\PostgresPlus\9.xxx\share\contrib\postgis-2.1
* Installare IPP.

Ci si aspetta che dopo l'installazione di IPP la variabile LD_LIBRARY_PATH contenga anche le directory delle dll di IPP, del tipo : 

 * /opt/intel/composerxe-2011/lib/intel64
 * /opt/intel/ipp/lib/intel64

Alternativamente, se si vuole evitare di installare IPP, un pacchetto rar contenente soltanto i .so di IPP per linux puo' essere scaricato [http://www.geoflyer.it/abaco/3drasterserver/IPP_myRedist_linux.rar qui.]

Di nuovo, si dovra' garantire che tali dll siano nel LD_LIBRARY_PATH o nella stessa directory dell'eseguibile che carichera' i .so del ComputingServer.

[[BR]][[BR]]

== Installazione Tomcat ==
Prerequisiti
 * '''Java jdk1.6.0_26'''
 * '''Tomcat''' >= 7.0.11 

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

Per l'importazione dei Rasters si veda [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/3dRasterServerInstallLinux qui].


== Importazione dei dati per la generazione procedurale ==

Per il caricamento dei dati vettoriali si veda [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/ProcTxt#Caricamentodeidativettoriali >qui].

Per la configurazione del processo !GetProcViewMap si veda [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/ProcTxt#ConfigurazionedelprocessoGetProcViewMap >qui],

[[BR]][[BR]]

== Programma di test ==
 * Accedere all'applicativo web di test [http://localhost:8080/DbMAP_CsWps/]  


[[BR]][[BR]]