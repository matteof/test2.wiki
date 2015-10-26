# Installare 3D Raster Server
[[TOC(heading="Table of Contents")]]
(XXX macro: "BR")

Le istruzioni in questa pagina si riferiscono alla versione Windows 32 bit.
### Linux
Per l'installazione della versione Linux Centos a 64 bit, [si veda qui](http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/3dRasterServerInstallLinux)

## Pacchetti da scaricare

 I pacchetti non sono ancora nel nostro sistema di rilasci con versionamento (apprelease), perché la versione è preliminare. In futuro saranno spostati.

### Librerie

* DLL 3D Raster Server (1.4.1) Versioni Win 64/32:
   * supporto visualizzazione procedurale verso sorgenti di dati vettoriali Abaco [[DbGis]];

  [DLL 3D Raster Server (1.3.6) Windows 64 bit](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.3.6_win64.rar).

  [DLL 3D Raster Server (1.3.6) Windows 32 bit](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.3.6_win32.rar).

Per una lista completa della features si veda [ChangeLog](http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/3dRasterServerChangeLog)

* DLL 3D Raster Server (1.3.6) Versioni Linux 64, Win 64/32:
   * supporto per immagini gbr RGB e grayscale 8 bit nel [[ComputingServer]];
   * nuove funzioni per il calcolo del footprint di immagini aeree a partire dalla DEM;
   * [GeoGbrTools](http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/ImportLibAndGeoGbrTools) applicativo da riga di comando per la creazione di gbr l'importazione da singolo file o da folder
   * [ImportLibSdk](http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/ImportLibAndGeoGbrTools) libreria per la creazione e l'importazione programmatica di immagini gbr
   * [GeoImageLibSdk](http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/GeoImageLib) libreria per l' accesso in lettura di immagini gbr

  [DLL 3D Raster Server (1.3.6) Windows 64 bit](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.3.6_win64.rar).

  [DLL 3D Raster Server (1.3.6) Windows 32 bit](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.3.6_win32.rar).

  [GeoGbrTools applicativo da riga di comando 64 bit (Windows) per l'importazione e la creazione di gbr](http://www.geoflyer.it/abaco/3drasterserver/GeoGbrTools_1.3.6_win64.rar)

  [ImportLib libreria per Windows 32 bit/64bit e Linux 64 bit per  l'importazione e la manipolazione di gbr](http://www.geoflyer.it/abaco/3drasterserver/ImportLibSdk_1.3.6.rar)

  [GeoImageLib libreria per Windows 32 bit/64bit e Linux 64 bit per la lettura di di gbr](http://www.geoflyer.it/abaco/3drasterserver/GeoImageLibSdk_1.3.6.rar)
 
### Servlet


versione 1.4.1
* [3D Raster Servlet ](http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.4.1.rar) : supporto Abaco [[DbGis]]
* [Applicativo client web 1.4.1](http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.4.1.rar)

versione 1.3.6
* [3D Raster Servlet ](http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.3.6.rar) : supporto GBR
* [Applicativo client web 1.3.6](http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.3.6.rar) : supporto GBR, fixes

### Database
* versione Db postgis 1.5
   * ["Dal repository SVN"](source:/branches/ComputingServer_18.06.12/formats/DbMAPRaster/db/Raster_Format-postgis-1.5.backup)
* ["Documentazione formato"](source:/branches/ComputingServer_18.06.12/formats/DbMAPRaster/doc/)

### Dati di esempio
* ["DEM Toscana 32m"](http://www.geoflyer.it/abaco/3drasterserver/Dem_Toscana_32m.rar) (dati riservati)
* ["Visualizzazione procedurale: dati vettoriali classificati del territorio del comune di Empoli"](http://www.geoflyer.it/abaco/3drasterserver/procedural_txt_sample.rar) Per l'importazione si veda [generazione procedurale delle textures](ProcTxt)
 
(XXX macro: "BR")(XXX macro: "BR")

## Prerequisiti di sistema 

### DLL distribuite da terze parti
* Installare i ["Runtime Microsoft 2008"](http://www.geoflyer.it/navionics/3dus/runtime/vcredist_x86.exe)  per la versione win32; analogamente : installare i runtime vs 2010 per la versione win64.
* Installare ["Postgres 9.x"](http://www.postgresql.org/download/) con estensione PostGIS ["PostGIS"](http://postgis.refractions.net/download/windows/pg91/postgis-pg91-setup-1.5.4-2.exe)
NOTA: Nel caso si installi Postgres  9.2 occorre l'estensione PostGIS 2, e occorre eseguire lo script legacy.sql che si trova nella directory
C:\Program Files\PostgresPlus\9.xxx\share\contrib\postgis-2.1
* Installare Instant clinet di Oracle per le librerir OCI.
* E' possibile che sul server non siano presenti dll dei runtime di visual studio 2010 32 bit (msvcr100.dll,msvcrp100.dll) necessarie ai programmi di GRASS GIS forniti, che implementano alcune delle funzionalita' del [[ComputingServer]] (calcolo dell outlet Basin, calcolo della mappa di visibilita'). Tali dll sono disponibili [qui](http://www.geoflyer.it/abaco/3drasterserver/msvcr100.rar) o alternativamente scaricabili dalla Microsoft.
* Installare [IPP](file://dati/PcInstaller/DEVEL\IPP/w_ipp_7.0.2.154_ia32.exe) oppure da remoto :
  * [IPP](http://www.geoflyer.it/navionics/3dus/source/w_ipp_7.0.2.154_ia32.exe) full install IPP (<-necessario numero seriale).
  * [redist 32bit](http://www.geoflyer.it/abaco/3drasterserver/IPP_myRedist.rar)
  * [redist 64 bit](http://www.geoflyer.it/abaco/3drasterserver/IPP_myRedist_win64.rar)
  * [redist linux 64 bit](http://www.geoflyer.it/abaco/3drasterserver/ipp7_linux64_redist.rar)

Ci si aspetta che dopo l'installazione di IPP la variabile PATH contenga anche le directory delle dll di IPP, del tipo : 

* C:\Program Files (x86)\Intel\ComposerXE-2011\redist\ia32\ipp
* C:\Program Files (x86)\Intel\ComposerXE-2011\redist\ia32\ipp\1033

Alternativamente, se si vuole evitare di installare IPP, un pacchetto rar contenente soltanto le dll di IPP a 32 bit puo' essere scaricato [qui.](http://www.geoflyer.it/abaco/3drasterserver/IPP_myRedist.rar)

Di nuovo, si dovra' garantire che tali dll siano nel PATH o nella stessa directory dell'eseguibile che carichera' le dll del [[ComputingServer]].
Puo' essere comodo mettere la cartella dei redistrebutable di IPP in %CS_DLL_DIR%/IPP e nel seguito si supporra' tale disposizione.

(XXX macro: "BR")(XXX macro: "BR")

### Folder del Computing Server e variabile Evironment CS_DLL_DIR
* Definire una cartella home che ospiti le DLL  e i file di configurazione del 3D Raster Server.(XXX macro: "BR")

 Supponiamo sia ad esempio `!D:\ComputingServer` la home del ComputingServer; allora il folder contenente le dll (ossia %CS_DLL_DIR% ) sara' `D:\ComputingServer\lib`.
In particolare il [[ComputingServer]] avra' la seguente alberatura:


       D:\ComputingServer\         <--- home del Computing Server
                         \lib      <--- CS_DLL_DIR
                         \conf     <--- folder dove risiedono i files di configurazioni generali e specifici degli algos.
                         \import   <--- folder dove vengono posti i files uploadati sul [[ComputingServer]]
                         \csv      <--- folder contenente i files .csv, e epsg di Gdal/Geotiff/Proj4
                         \cache    <--- folder contenente files temporanei prodotti a runtime dal Computing Server



* Aggiungere una variabile di ambiente che punti a tale cartella. Una possibilita' puo' essere quella di aggiungere tale variabile all'environment comune del sistema (questo approccio puo' essere sconsiglibile ad esempio qualora ci siano piu' installazioni del computing server sulla stessa macchina, o in genere se si vanno a modificare variabili d'ambiente utilizzate da altri processi/programmi; in tal caso e' preferibile modificare l'environment a runtime ad esempio tramite un batch ).

* Scompattare nella cartella home (ossia in questo caso D:\ComputingServer) il pacchetto " [[CsDllDir]]_xxx.rar ". Nel pacchetto e' presente l'insieme di directory lib,conf, cache, csv.

### Variabile Evironment PATH

La variabile d'ambiente PATH deve contenere il percorso della cartella home.
Ad esempio l'avvio del server puo' essere effettuato con il seguente batch:


    set CS_DLL_DIR=D:\ComputingServer\lib
    set PATH=%CS_DLL_DIR%;%CS_DLL_DIR%\IPP\;%PATH%;
    set JAVA_HOME=C:\apache_software_foundation\jdk1.6.0_26
    catalina start


Alternativamente e' possibile aggiungere alla cartella %CATALINA_HOME%/bin il file (opzionale) setenv.bat, che se presente viene eseguito da catalina.bat (si veda in proposito: https://tomcat.apache.org/tomcat-7.0-doc/RUNNING.txt):
***FILE setenv.bat***


    set CS_DLL_DIR=D:\ComputingServer\lib
    set PATH=%CS_DLL_DIR%;%CS_DLL_DIR%\IPP\;%PATH%;
    set JAVA_HOME=C:\apache_software_foundation\jdk1.6.0_26\
    
    exit /b 0


Inoltre le DLL ausiliarie potranno trovarsi indifferentemente oltre che nelle directory del PATH anche in:
* [[ComputingServer]]
* [[ComputingServer]]\algos
* [[ComputingServer]]\drivers

Oltre la cartella di home %CS_DLL_DIR%, PATH deve contenere anche la directory contenente la libreria IPP (vedi dopo). Ad esempio, supponendo che IPP sia installata in D:\ComputingServer\lib\IPP allora avremo :

    set CS_DLL_DIR=D:\ComputingServer\lib
    set PATH=D:\ComputingServer\lib;D:\ComputingServer\lib\IPP\;%PATH%;



## Installazione Tomcat
Prerequisiti per una installazione delle dll del [[ComputingServer]] 32 bit.
* **Java jdk1.6.0_26*', '*32-bit**
* **Tomcat*' >= 7.0.11 a '*32 bit**

Analogamente per una installazione delle dll [[ComputingServer]] a 64 bit si dovra ' fare uso di una Java virtual machine/ Tomcat a 64 bit. **Attenzione:, in caso di mismatch 32bit/64bit ( ossia [[ComputingServer]] 32 bit / Java JVM 64 bit o viceversa ) il Computing Server non potra' essere caricato e non entrera' in funzione! **

Si noti che il computing server correntemente ha necessita' di almeno 256 MB per cache in memoria, e circa 200 MB per il procedurale, per cui si dovra' limitare la max memoria disponibile alla java virtual machine per lo heap java, poiche' la memoria complessiva non puo' superare i 2GB.

### Configurazione Tomcat
Modifiche effettuate su Tomcat per il deploy:

* Aggiunto un file bin/setenv.bat con indicazione delle cartelle JAVA_HOME (oppure JRE_HOME) e CS_DLL_DIR, come discusso sopra.
* Modificato il file conf/server.xml per aggiustare le porte impiegate (8080, 8009, 8005), in modo da evitare conflitti con eventuali altri server web presenti sulla stessa macchina.

Con %CATALINA_HOME% indichiamo la directory di installazione di Tomcat

(XXX macro: "BR")(XXX macro: "BR")

## Deploy su Tomcat

### Deploy della 3D Raster Servlet

* Effettuare il deploy dal ["Manager"](http://localhost:8080/manager/html)
* Installare WAR "3D Raster Servlet" (vedi link precedente)
* In caso di problemi di Cross Domain Scripting vedi [XDS](CsProcessletIntoDegreeTre#ProblemidiCrossdomainscripting)

### Deploy dell'applicazione web di test
* Installare  WAR "Applicativo web di test" (vedi link precedente)
* Configurare oppurtunamente l'indirizzo di test.

(XXX macro: "BR")(XXX macro: "BR")


## Importare 3D Rasters

### DB Raster_Format

Creare DB Raster_Format:
* Lanciare pgAdmin (parte del bundle postgres)
* Creare un database Postgres 9.1 (non da template PostGIS, che deve essere presente con versione 1.5)
* Effettuare il restore di "Raster_Format.backup"
Aggiornare DB Raster_Format, solo in caso di nuove versioni
* Update the database tables with the script: "updateTables_vX.X.X.sql"

### Creare un workspace
* Copiate un [attachment:workspace.xml] in **%CS_DLL_DIR%/../conf/** .(XXX macro: "BR")
* Configurare il workspace con i layer e i path corretti. Si noti che non necessariamente il Computing Server 
* Per caricare lo workspace occorre riavviare Tomcat.

### DbMAPRasterImporter
* Eseguire il programma DbMAPRasterImporter, in CS_DLL_DIR
* L'interfaccia grafica serve a gestire i raster e importare nel DB *Raster_Format*.
* "File->Connect DB", connettersi al DB *Raster_Format*
* "Raster->Import", importare i dati di esempio
* Controllare i dati già importati

### Aggiornare il workspace con nuovi raster 3drf importati con DbMAPRasterImporter 
* Editare il workspace al fine di aggiungere i layers di tipo 3drf importati con il DbMAPRasterImporter, come nell'esempio seguente:

    ...
    <[[DataStore]] id="sardegna3drf" url="postgres/password@PG:127.0.0.1:5432/Raster_Format?name=sardegna;pkId=7" name="Sardegna 32m" format="3drf" />
    ...

dove l'url e' della forma seguente:
* per raster format su Postgres:


    <utente>/<password>@PG:<host>:<port>/<nome-del-db>?name=<descrizione>;pkId=<pk_id>

* per raster format su Oracle :


    <utente>/<password>@OCI:<host>:<port>/<nome-del-db>?name=<descrizione>;pkId=<pk_id>


* Si ricorda che per ricaricare lo workspace occorre riavviare Tomcat.

La struttura dello workspace e' discussa [">qui"](Workspace)


## Importazione dei dati per la generazione procedurale

Per il caricamento dei dati vettoriali si veda [>qui](http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/ProcTxt#Caricamentodeidativettoriali).

Per la configurazione del processo GetProcViewMap si veda [>qui](http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/ProcTxt#ConfigurazionedelprocessoGetProcViewMap),

(XXX macro: "BR")(XXX macro: "BR")

## Programma di test
* Accedere all'applicativo web di test [http://localhost:8080/DbMAP_CsWps/]  

Installazioni DbMAP CsWps di esempio in funzione:
* Server Aruba (defunct)  : [http://95.110.188.243:8084/DbMAP_CsWps/]
* http://www.geoflyer.it/stoc3/DbMAP_CsWps/


(XXX macro: "BR")(XXX macro: "BR")
* [Cattura.PNG](attachments/3dRasterServerInstall/Cattura.PNG)
* [start.bat](attachments/3dRasterServerInstall/start.bat)
* [workspace.xml](attachments/3dRasterServerInstall/workspace.xml)
* [Raster_Format.backup](attachments/3dRasterServerInstall/Raster_Format.backup)