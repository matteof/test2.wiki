= Installare 3D Raster Server =
[[TOC(heading="Table of Contents")]]
[[BR]]

== Pacchetti da scaricare ==
Componenti in alpha testing:
 * [http://www.geoflyer.it DLL 3D Raster Server]
 * [http://www.geoflyer.it 3D Raster Servlet]
 
[[BR]][[BR]]


== Prerequisiti di sistema == 
* Definire una cartella per le DLL del computing server.[[BR]] 
[[Image(Cattura2.PNG)]]

Gli script copieranno le DLL compiate nella cartella indicata dalla variabile di ambiente: '''CS_LIB_DLL''' [[BR]] Supponiamo sia {{{C:\ComputingServer\}}}

* Installare [file://dati/PcInstaller/DEVEL\IPP/w_ipp_7.0.2.154_ia32.exe IPP]
* Installare i [http://www.geoflyer.it/navionics/3dus/runtime/vcredist_x86.exe "Runtime Microsoft"] 

== Installazione Tomcat ==
Prerequisiti:
 * '''Java jdk1.6.0_26''', ''Attenzione'' deve essere '''32-bit'''
 * '''Tomcat''' >= 7.0.11 a ''32 bit''
 * Installazione WAR "3D Raster Servlet" [attachment:deegree-wps-demo-3.0.4.war]

=== Configurazione Tomcat ===
Modifiche effettuate su Tomcat per il deploy:
 * Cartella "bin": aggiunto uno start.bat con indicazione delle cartelle JAVA_HOME (oppure JRE_HOME) e CS_LIB_DLL: [attachment:start.bat]
 * Modificati gli attributi delle cartelle "work" e "webapps": tolto solo lettura, e acconsentito accesso/controllo a tutti gli utenti.
 * Effettuato deploy dal [http://localhost:8080/manager/html "Manager"]

Con %CATALINA_HOME% indichiamo la directory di installazione di Tomcat