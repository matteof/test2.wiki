== Informazione per inserire le CS Processlet nel WPS di Degree 3 ==

=== Definire una cartella per le DLL del computing server ===
Gli script copieranno le DLL compiate nella cartella indicata dalla variabile di ambiente: '''CS_LIB_DLL'''
Supponiamo sia C:\ComputingServer\

=== Prerequisiti generali ===
* Definire una cartella per le DLL del computing server.[[BR]] Gli script copieranno le DLL compiate nella cartella indicata dalla variabile di ambiente: '''CS_LIB_DLL''' [[BR]] Supponiamo sia C:\ComputingServer\

* Installare [\\dati\PcInstaller\DEVEL\IPP\w_ipp_7.0.2.154_ia32.exe IPP]
* Installare i [\\www.geoflyer.it\WebRoot_Apache\navionics\3dus\runtime\vcredist_x86.exe "Runtime Microsoft"] 


=== Prerequisiti generali ===
* Definire una cartella per le DLL del computing server
Gli script copieranno le DLL compiate nella cartella indicata dalla variabile di ambiente: '''CS_LIB_DLL'''
Supponiamo sia C:\ComputingServer\

* Installare [file:\\dati\PcInstaller\DEVEL\IPP\w_ipp_7.0.2.154_ia32.exe IPP]
* Installare [file:\\www.geoflyer.it\WebRoot_Apache\navionics\3dus\runtime\vcredist_x86.exe "Runtime Microsoft"] 

=== Installazione di Degree in Tomcat ===
Prerequisiti:
 * Java jdk1.6.0_26
 * Tomcat 7.0.11 a 32 bit
 * Installazione WAR [attachment:deegree-wps-demo-3.0.4.war]

Modifiche effettuate su Tomcat per il deploy:
 * Cartella "bin": aggiunto uno start.bat con indicazione delle cartelle JAVA_HOME (oppure JRE_HOME) e CS_LIB_DLL: [attachment:start.bat]
 * Modificati gli attributi delle cartelle "work" e "webapps": tolto solo lettura, e acconsentito accesso/controllo a tutti gli utenti.
 * Effettuato deploy dal [http://localhost:8080/manager/html "Manager"]

Con %CATALINA_HOME% indichiamo la directory di installazione di Tomcat

=== Installazione nostre Processlet in Degree ===
 * Lanciare il bat per copiare le DLL compilate in '''CS_LIB_DLL'''
 * Copiare da NetBeans le classi: CsReqListener.class, CsReqListener$CsRequestProcessor.class in
   ''%CATALINA_HOME%\webapps\deegree-wps-demo-3.0.4\WEB-INF\classes\org\deegree\wps\''
 * Copiare la descrizione dei servizi (ad esempio [attachment:GetZ.xml] e [attachment:GetSlope.xml] ) in 
   ''%CATALINA_HOME%\\webapps\deegree-wps-demo-3.0.4\WEB-INF\workspace\processes\''

Lanciare Tomcat nuovamente.

=== Parametro opzionale nel web.xml processorDllName in Degree ===

Parametro '''processorDllName''' di context della servlet deegree nel '''web.xml'''.
Consente di selezionare il nome della dll del Processor da caricare nel '''CsReqListener''' in modo da poter caricare la versione di debug.
Esempio:

<context-param>
        <param-name>processorDllName</param-name>
        <param-value>Processor_dbg</param-value>
</context-param>
