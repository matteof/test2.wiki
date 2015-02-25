= Installare 3D Raster Server =
[[TOC(heading="Table of Contents")]]
[[BR]]

Le istruzioni in questa pagina si riferiscono alla versione Windows 32 bit.
=== Linux ===
Per l'installazione della versione Linux Centos a 64 bit, [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/3dRasterServerInstallLinux si veda qui]

== Pacchetti da scaricare ==

 I pacchetti non sono ancora nel nostro sistema di rilasci con versionamento (apprelease), perché la versione è preliminare. In futuro saranno spostati.

=== Librerie ===
 * DLL 3D Raster Server (1.3.5) Versioni Linux 64, Win 64/32:
   * riorganizzazione e razionalizzione dell'albero di deployment del ComputingServer (Win32, Win64, Linux64), conformemente al nuovo assetto delle librerie richiesto per la configurabilita' ; sono stati migliorati il sistema di script per la compilazione e deployment; e' stato migliorato l'insieme di dipendenze delle librerie dinamiche in particolare per linux 64;
   * sviluppo pool di connessioni per raster 3drf su postgres e oracle;
   * sviluppo pool di connessioni per il sottosistema procedurale su postgres e oracle;
   * sviluppo dei RasterSource di tipo shared: cache delle tile condivisa tra differenti richieste e accessibile in modo concorrente;
   * migliore supporto delle ferrovie nel sottosistema di visualizzazione procedurale.
 
  [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.3.5_win64.rar DLL 3D Raster Server (1.3.5) Windows 64 bit].

  [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.3.5_win32.rar DLL 3D Raster Server (1.3.5) Windows 32 bit].

  [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.3.5_linux64.rar DLL 3D Raster Server (1.3.5) Linux 64 bit].

 * DLL 3D Raster Server (1.3.0) Versioni Linux 64, Win 64/32. Nuove funzioni: curve di livello; calcolo area compresa in un range di altezze; calcolo area con pendenza compresa in un range di pendenze; disegno dello shading della DEM nella visualizzazione procedurale; API per l'amministrazione del Computing Server e del sottosistema procedurale.

  [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.3.0_win32.rar DLL 3D Raster Server (1.3.0) Windows 32 bit].


 * DLL 3D Raster Server (1.2.1) Versioni Linux 64, Win 64/32. Nuove funzioni: test di linea di vista e calcolo statistiche; disegno procedurale delle ferrovie:

  [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.2.1_win64.rar DLL 3D Raster Server (1.2.1) Windows 64 bit] 

  [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.2.1_win32.rar DLL 3D Raster Server (1.2.1) Windows 32 bit].

  [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.2.1_linux64.rar DLL 3D Raster Server (1.2.1) Linux 64 bit] 

 * [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.2.0.rar DLL 3D Raster Server (1.2.0)] Funzione per il calcolo del bacino di drenaggio; Funzione per il calcolo della mappa di visibilita'; Funzione per il calcolo del processo di versamento a volume definito e nuova implementazione del calcolo della linea di flusso; Possibilita' di avere processi asincroni : Interrompibilita' di processi lunghi, feedback di processo ; gestione migliorata del carico di richieste. Migliorato driver Oracle 3drf.
 * [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.1.8.rar DLL 3D Raster Server (1.1.8)] Fixes : fixes concernenti la funzione MergeDem per Raster a Risoluzione Varibile, la funzione calcflowline e la gestione di alcuni sistemi di coordinate;
 * [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.1.7.rar DLL 3D Raster Server (1.1.7)] Fixes nella dll RasterEdit del 3dRasterServer (funzioni coinvolte: mergedem e calcolo bacino diga);
 * [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.1.6.rar DLL 3D Raster Server (1.1.6)] upload/rasterizzazione di una mesh (.shp, .gml, ...) su DEM con e senza punti di controllo, funzione di differenze di volume su DEM tra istanti diversi, funzione di merging tra DEM con smoothing sui bordi; supporto per le strade nella generazione procedurale delle texture; 
 * [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.1.6.rar DLL 3D Raster Server (1.1.5)] Fixes MeshAlgos.dll (connessioni perse in GetFullMeshAlgo) e RasterEdit.dll (anomalie in CalcFlowLine ) 
 * [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.1.6.rar DLL 3D Raster Server (1.1.4)] Fixes supporto a db Oracle (date);
 * [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.1.3.rar DLL 3D Raster Server (1.1.3)] Fixes, nuove API di upload DEM temporanee .
 * [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.1.2.rar DLL 3D Raster Server (1.1.2)] Nuovi processi WPS per: misurazione mediata su poligono di altezza, pendenza, esposizione; calcolo linea di deflusso, e bacino della diga; Copia con upload su dem con e senza GCP.
 * [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.1.1.rar DLL 3D Raster Server (1.1.1)] Migliorata importazione e gestione raster RVR Oracle. Fixes.
 * [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.1.0.rar DLL 3D Raster Server (1.1.0)] Supporto Raster a Risoluzione Variabile; Nuovi processi WPS per: generazione di mesh dalla DEM senza semplificazione; Estesa Visualizzazione procedurale [wiki:ProcTxt generazione procedurale delle textures].
 * [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.0.0.rar DLL 3D Raster Server (1.0.0)] Nuovi processi WPS per: [wiki:ProcTxt generazione procedurale delle textures]; generazione di mesh dal raster degli errori precalcolati dalla DEM; calcolo area di esondazione su DEM.
 * [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_0.9.5.rar DLL 3D Raster Server (0.9.5)] Nuova feature: integrazione 3dtk/builder3d (generazione di mesh dal raster degli errori precalcolati dalla DEM)
 * [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_0.9.0.rar DLL 3D Raster Server (0.9.0)]


=== Servlet ===

versione 1.3.5
 * [http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.3.5.rar 3D Raster Servlet ] : migliore supporto upload : e' possibile uploadare files direttamente nelle richieste WPS di tipo POST multipart, senza necessita' di appoggiarsi a servizi esterni.
 * [http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.3.5.rar Applicativo client web 1.3.5] : fixes

versione 1.3.0
 * [http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.3.0.rar 3D Raster Servlet ] : applicazione Web per l'amministrazione del Computing Server e del sottosistema procedurale. 
 * [http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.3.0.rar Applicativo client web 1.3.0] : area della porzione della DEM a quota compresa in intervallo; area della porzione della DEM a pendenza compresa in intervallo; curve di livello.

versione 1.2.1
 * [http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.2.1.rar 3D Raster Servlet ] : aggiunto supporto piattaforma per linux.
 * [http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.2.1.rar Applicativo client web 1.2.1] : linea di vista, calcolo statistiche.

versione 1.2.0
 * [http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.2.0.rar 3D Raster Servlet ] : errori WPS sono tornati come errori http 400
 * [http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.2.0.rar Applicativo client web 1.2.0] : Bacino di drenaggio, mappa di visibilita', sversamento a volume limitato, richieste asincrone.

versione 1.1.8
 * [http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.1.8.rar Applicativo client web di test 1.1.8]

versione 1.1.6
 * [http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.1.6.rar 3D Raster Servlet ] 
 * [http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.1.6.rar Applicativo client web di test 1.1.6]

versione 1.1.4
 * [http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.1.4.rar 3D Raster Servlet ] 
 * [http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.1.6.rar Applicativo client web di test 1.1.4]

versione 1.1.3
 * [http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.1.3.rar 3D Raster Servlet ] : nuove API upload in 3d RasterServer, [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/GcpCopyMap2 vedi qui]
 * [http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.1.3.rar Applicativo client web 1.1.3]

versione 1.1.2
 * [http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.1.2.rar 3D Raster Servlet]
 * [http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.1.2.rar Applicativo client web di test 1.1.2] : upload DEM temporanee [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/GcpCopyMap vedi qui]

versione 1.1.1
 * [http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.1.1.rar 3D Raster Servlet]

versione 1.1.0
 * [http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.1.0.rar 3D Raster Servlet]
 * [http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.1.0.rar Applicativo web di test]

versione 1.0.0
 * [http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.0.0.rar 3D Raster Servlet]
 * [http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.0.0.rar Applicativo web di test]
 
versione 0.9.0
 * [http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_0.9.0.rar 3D Raster Servlet]
 * [http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_0.9.0.rar Applicativo web di test]
=== Database ===
 * versione Db postgis 1.5
   * [source:/branches/ComputingServer_18.06.12/formats/DbMAPRaster/db/Raster_Format-postgis-1.5.backup "Dal repository SVN"]
 * [source:/branches/ComputingServer_18.06.12/formats/DbMAPRaster/doc/ "Documentazione formato"]

=== Dati di esempio ===
 * [http://www.geoflyer.it/abaco/3drasterserver/Dem_Toscana_32m.rar "DEM Toscana 32m"] (dati riservati)
 * [http://www.geoflyer.it/abaco/3drasterserver/procedural_txt_sample.rar "Visualizzazione procedurale: dati vettoriali classificati del territorio del comune di Empoli"] Per l'importazione si veda [wiki:ProcTxt generazione procedurale delle textures]
 
[[BR]][[BR]]

== Prerequisiti di sistema == 


=== Cartella CS_DLL_DIR ===
 * Definire una cartella home che ospiti le DLL  e i file di configurazione del 3D Raster Server.[[BR]]
 Supponiamo sia {{{C:\ComputingServer\}}}

 * Aggiungere una variabile di ambiente che punti a tale cartella.
[[Image(Cattura2.PNG)]]

 * Scompattare in tale cartella il pacchetto " DLL 3D Raster Server"

=== Variabile PATH ===

La variabile d'ambiente PATH deve contenere il percorso della cartella home.
Ad esempio l'avvio del server puo' essere effettuato come segue:

{{{

set CS_DLL_DIR=C:\ComputingServer\

set PATH=%CS_DLL_DIR%;%PATH%;
	 
set JAVA_HOME=C:\apache_software_foundation\jdk1.6.0_26

catalina start

}}}

Nelle prossime releases ( > 1.0.0) del ComputingServer (Processor.dll > 1.0.0.2) questo requisito verra' rimosso.

Inoltre le DLL ausiliarie potranno trovarsi indifferentemente oltre che nelle directory del PATH anche in:

* ComputingServer
* ComputingServer\algos
* ComputingServer\drivers

=== DLL distribuite da terze parti ===

* Installare i [http://www.geoflyer.it/navionics/3dus/runtime/vcredist_x86.exe "Runtime Microsoft"] 
* Installare [http://www.postgresql.org/download/ "Postgres 9.x 32bit"] con estensione PostGIS [http://postgis.refractions.net/download/windows/pg91/postgis-pg91-setup-1.5.4-2.exe "PostGIS 32bit"]
NOTA: Nel caso si installi Postgres  9.2 occorre l'estensione PostGIS 2, e occorre eseguire lo script legacy.sql che si trova nella directory
C:\Program Files\PostgresPlus\9.xxx\share\contrib\postgis-2.1
* Installare [file://dati/PcInstaller/DEVEL\IPP/w_ipp_7.0.2.154_ia32.exe IPP] oppure da remoto [http://www.geoflyer.it/navionics/3dus/source/w_ipp_7.0.2.154_ia32.exe IPP].

Ci si aspetta che dopo l'installazione di IPP la variabile PATH contenga anche le directory delle dll di IPP, del tipo : 

 * C:\Program Files (x86)\Intel\ComposerXE-2011\redist\ia32\ipp
 * C:\Program Files (x86)\Intel\ComposerXE-2011\redist\ia32\ipp\1033

Alternativamente, se si vuole evitare di installare IPP, un pacchetto rar contenente soltanto le dll di IPP a 32 bit puo' essere scaricato [http://www.geoflyer.it/abaco/3drasterserver/IPP_myRedist.rar qui.]

Di nuovo, si dovra' garantire che tali dll siano nel PATH o nella stessa directory dell'eseguibile che carichera' le dll del ComputingServer.

[[BR]][[BR]]

== Installazione Tomcat ==
Prerequisiti
 * '''Java jdk1.6.0_26''', '''32-bit'''
 * '''Tomcat''' >= 7.0.11 a '''32 bit'''
 ''Attenzione deve essere 32-bit'' poiche' correntemente le dll del computing server sono compilate a 32 bit.

Si noti che il computing server correntemente ha necessita' di almeno 256 MB per cache in memoria, e circa 200 MB per il procedurale, per cui si dovra' limitare la max memoria disponibile alla java virtual machine per lo heap java, poiche' la memoria complessiva non puo' superare i 2GB.

=== Configurazione Tomcat ===
Modifiche effettuate su Tomcat per il deploy:
 * Cartella "bin": aggiunto uno start.bat con indicazione delle cartelle JAVA_HOME (oppure JRE_HOME) e CS_DLL_DIR: [attachment:start.bat]
 * Modificati gli attributi delle cartelle "work" e "webapps": tolto solo lettura, e acconsentito accesso/controllo a tutti gli utenti.

Con %CATALINA_HOME% indichiamo la directory di installazione di Tomcat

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

=== DB Raster_Format ===

Creare DB Raster_Format:
 * Lanciare pgAdmin (parte del bundle postgres)
 * Creare un database Postgres 9.1 (non da template PostGIS, che deve essere presente con versione 1.5)
 * Effettuare il restore di "Raster_Format.backup"
Aggiornare DB Raster_Format, solo in caso di nuove versioni
 * Update the database tables with the script: "updateTables_vX.X.X.sql"

=== Creare un workspace ===
 * Copiate un [attachment:workspace.xml] in '''CS_DLL_DIR'''.[[BR]]
 * Configurare il workspace con i layer e i path corretti. Si noti che non necessariamente il Computing Server 
 * Per caricare lo workspace occorre riavviare Tomcat.

=== DbMAPRasterImporter ===
 * Eseguire il programma DbMAPRasterImporter, in CS_DLL_DIR
 * L'interfaccia grafica serve a gestire i raster e importare nel DB ''Raster_Format''.
 * "File->Connect DB", connettersi al DB ''Raster_Format''
 * "Raster->Import", importare i dati di esempio
 * Controllare i dati già importati

=== Aggiornare il workspace con nuovi raster 3drf importati con DbMAPRasterImporter  ===
 * Editare il workspace al fine di aggiungere i layers di tipo 3drf importati con il DbMAPRasterImporter, come nell'esempio seguente:
{{{
...
<DataStore id="sardegna3drf" url="postgres/password@PG:127.0.0.1:5432/Raster_Format?name=sardegna;pkId=7" name="Sardegna 32m" format="3drf" />
...
}}}
dove l'url e' della forma seguente:
* per raster format su Postgres:

{{{
<utente>/<password>@PG:<host>:<port>/<nome-del-db>?name=<descrizione>;pkId=<pk_id>
}}}

* per raster format su Oracle :

{{{
<utente>/<password>@OCI:<host>:<port>/<nome-del-db>?name=<descrizione>;pkId=<pk_id>
}}}

 * Si ricorda che per ricaricare lo workspace occorre riavviare Tomcat.

La struttura dello workspace e' discussa [wiki:Workspace ">qui"]


== Importazione dei dati per la generazione procedurale ==

Per il caricamento dei dati vettoriali si veda [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/ProcTxt#Caricamentodeidativettoriali >qui].

Per la configurazione del processo !GetProcViewMap si veda [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/ProcTxt#ConfigurazionedelprocessoGetProcViewMap >qui],

[[BR]][[BR]]

== Programma di test ==
 * Accedere all'applicativo web di test [http://localhost:8080/DbMAP_CsWps/]  

Installazioni DbMAP !CsWps di esempio in funzione:
* Server Aruba (defunct)  : [http://95.110.188.243:8084/DbMAP_CsWps/]
* http://www.geoflyer.it/stoc3/DbMAP_CsWps/


[[BR]][[BR]]