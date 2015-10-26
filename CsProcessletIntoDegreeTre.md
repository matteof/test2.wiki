# Installare e debuggare le CS Processlet nel WPS di Degree 3
[[TOC(heading="Table of Contents")]]
(XXX macro: "BR")

## Installazione 

[Istruzioni rapide per [[NetBeans]] interne a [[GeoMind]]](QuickCsWpsNetBeansInstall)(XXX macro: "BR")
(XXX macro: "BR")

### Prerequisiti generali
* Definire, a livello di environment, una cartella per le DLL del computing server.(XXX macro: "BR") 
L'utente DEVE essere lo stesso su cui Tomcat dovra' girare.

[[attachments/CsProcessletIntoDegreeTre/Cattura2.PNG]]

Gli script copieranno le DLL compiate nella cartella indicata dalla variabile di ambiente: **CS_LIB_DLL** (XXX macro: "BR") Supponiamo sia `C:\ComputingServer\`
* Installare [IPP](file://dati/PcInstaller/DEVEL\IPP/w_ipp_7.0.2.154_ia32.exe)
* Installare i ["Runtime Microsoft"](http://www.geoflyer.it/navionics/3dus/runtime/vcredist_x86.exe) 

### Installazione di Degree in Tomcat
Prerequisiti:
* Java jdk1.6.0_26 *Attenzione* deve essere 32-bit
* Tomcat 7.0.11 a 32 bit
* Installazione WAR [attachment:deegree-wps-demo-3.0.4.war]

Modifiche effettuate su Tomcat per il deploy:
* Cartella "bin": aggiunto uno start.bat con indicazione delle cartelle JAVA_HOME (oppure JRE_HOME) e CS_LIB_DLL: [attachment:start.bat]
* Modificati gli attributi delle cartelle "work" e "webapps": tolto solo lettura, e acconsentito accesso/controllo a tutti gli utenti.
* Effettuato deploy dal ["Manager"](http://localhost:8080/manager/html)

Con %CATALINA_HOME% indichiamo la directory di installazione di Tomcat

### Compilazione delle nostre Processlet ([[ComputingServer]])

* Scaricare da SVN il progetto:
  http://www.geoflyer.it/svn_repos/ComputingServer/branches/ComputingServer_18.06.12

* Apri la soluzione "testprocessor":
   D:\DEVEL\BUILDER\ComputingServer_18.06.12\components\Processor\test\testprocessor.sln

* Compilare "Processor" oppure "testprocessor".
 
* Automaticamente nel Custom Build Step, installa le DLL per il server DLLs in %CS_DLL_DIR%, controllare gli errori di copia e di compilazione. 

### Installazione nostre Processlet in Degree

#### Progetto 3draster_deegree-wps
* Compilare in NetBeanss il progetto: **3draster_deegree-wps**

* Compilare in NetBeanss il progetto: **DbMAP_CsWps**

* Lanciare Tomcat nuovamente.

* Test l'URL, la [[GetCapabilities]] e la [[DescribeProcess]] dall'index.jsp.

#### Progetto proc_deegree3 (obsoleto)
(I seguenti passi sono stati automatizzati, come descritto nel punto precedente)
* Compilare in NetBeanss il progetto: **proc_degree3**

* Copiare dal build di **proc_degree3** le classi: CsReqListener.class, CsReqListener$CsRequestProcessor.class in(XXX macro: "BR")
   *%CATALINA_HOME%\webapps\deegree-wps-demo-3.0.4\WEB-INF\classes\org\deegree\wps\*

* Eliminare (per pulizia e chiarezza) i servizi già definiti in Degree, spostando/eliminando gli .xml presenti in(XXX macro: "BR"):
   *%CATALINA_HOME%\\webapps\deegree-wps-demo-3.0.4\WEB-INF\workspace\processes\*

* Copiare la descrizione dei servizi da noi generati dalla cartella principale del progetto **proc_degree3** (ad esempio i file !GetZ.xml e GetSlope.xml] ) in:(XXX macro: "BR")
   *%CATALINA_HOME%\\webapps\deegree-wps-demo-3.0.4\WEB-INF\workspace\processes\*

* Lanciare Tomcat nuovamente.

* Impostare il filtro CORS (vedi paragrafo successivo).

* Compilare in NetBeanss il progetto: **DbMAP_CsWps**

* Test l'URL, la [[GetCapabilities]] e la [[DescribeProcess]] dall'index.jsp.


### Problemi di Cross domain scripting 

Per evitare problemi di Cross domain scripting si può installare il [cors-filter-1.2.1.jar "CORS Filter"](attachment:) configurando il web.xml di Degree in maniera opportuna, aggiungere i seguenti nodi:


    		<filter>
    		<!-- The CORS filter with parameters -->
    		<filter-name>CORS</filter-name>
    		<filter-class>com.thetransactioncompany.cors.CORSFilter</filter-class>
    		
    		<!-- Note: All parameters are options, if ommitted CORS Filter
    		     will fall back to the respective default values.
    		  -->
    		<init-param>
    			<param-name>cors.allowGenericHttpRequests</param-name>
    			<param-value>true</param-value>
    		</init-param>
    		
    		<init-param>
    			<param-name>cors.allowOrigin</param-name>
    			<param-value>*</param-value>
    		</init-param>
    		
    		<init-param>
    			<param-name>cors.supportedMethods</param-name>
    			<param-value>GET, HEAD, POST, OPTIONS</param-value>
    		</init-param>
    		
    		<init-param>
    			<param-name>cors.supportedHeaders</param-name>
    			<param-value>Content-Type, soapaction, X-Requested-With, Origin, Accept</param-value>
    		</init-param>
    		
    		<init-param>
    			<param-name>cors.exposedHeaders</param-name>
    			<param-value>X-Test-1, X-Test-2</param-value>
    		</init-param>
    		
    		<init-param>
    			<param-name>cors.supportsCredentials</param-name>
    			<param-value>true</param-value>
    		</init-param>
    		
    		<init-param>
    			<param-name>cors.maxAge</param-name>
    			<param-value>3600</param-value>
    		</init-param>
    
    	</filter>
    
    	<filter-mapping>
    		<!-- CORS Filter mapping -->
    		<filter-name>CORS</filter-name>
    		<url-pattern>/*</url-pattern>
    	</filter-mapping>
    	


(XXX macro: "BR")
## Configurare 

### Configurare un workspace
Copiate un [attachment:workspace.xml] in **CS_DLL_DIR**.(XXX macro: "BR")
Configurare il workspace con i layer e i path corretti.



### Parametro opzionale nel web.xml processorDllName in Degree

Parametro **processorDllName*' di context della servlet deegree nel '*web.xml**.

Consente di selezionare il nome della dll del Processor da caricare nel **CsReqListener** in modo da poter caricare la versione di debug.
Esempio:
{{{#!xml
<context-param>
        <param-name>processorDllName</param-name>
        <param-value>Processor_dbg</param-value>
</context-param>
}}}


(XXX macro: "BR")
## Debug

Installare le DLL di debug.

## testprocessor
Nell'environment aggiungere (vedi immagine successiva): 

        CS_DLL_DIR=C:\ComputingServer\ 
        PATH=%CS_DLL_DIR%;%PATH% 



### [[DeployCs]]
Il progetto (vcproj) [[DeployCs]] nella soluzione "testprocessor" si occupa di:
- compilare tutte le librerie per il 3D Image Server (Cs)
- copiare le librerie in CS_DLL_DIR
- se configurato oppurtunamente permette di debuggare gli algoritmi e le librerie C++, lanciando il server Tomcat contenente "degree" e le processlet, in debug, direttemente da [[VisualStudio]].

[[attachments/CsProcessletIntoDegreeTre/Cattura.PNG]]

I parametri vanno da impostare nella dialog di VisualStudio sono ( attenzione ad i PATH ):
* Command :(XXX macro: "BR")

       "C:\Program Files (x86)\Java\jdk1.6.0_26\bin\java.exe" 

* Command Arguments (senza a capo):(XXX macro: "BR")

    -Djava.util.logging.config.file="C:\apache_software_foundation\Tomcat_7.0.11\conf\logging.properties" -Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager  -agentlib:jdwp=transport=dt_shmem,address=tomcat_shared_memory_id,server=y,suspend=n  -Djava.endorsed.dirs="C:\apache_software_foundation\Tomcat_7.0.11\endorsed" -classpath "C:\apache_software_foundation\Tomcat_7.0.11\bin\bootstrap.jar;C:\apache_software_foundation\Tomcat_7.0.11\bin\tomcat-juli.jar" -Dcatalina.base="C:\apache_software_foundation\Tomcat_7.0.11" -Dcatalina.home="C:\apache_software_foundation\Tomcat_7.0.11" -Djava.io.tmpdir="C:\apache_software_foundation\Tomcat_7.0.11\temp" org.apache.catalina.startup.Bootstrap  start 

* Environment:(XXX macro: "BR")

        CS_DLL_DIR=C:\ComputingServer\ 
        PATH=%CS_DLL_DIR%;%PATH% 


In alternativa ci si può attaccare al processo Tomcat già avviato da Visual Studio.

## Troubleshooting
* Se deegree 3.0.4 non parte dopo il deployment verificare che la directory *temp'' sia presente allo stesso livello di ''bin* nella directory di Tomcat. Essa e' richiesta nelle operazioni di compilazione al volo. Riferimento :

http://stackoverflow.com/questions/11370855/failed-to-process-jar-jarjndi-localhost-ttsvr-web-inf-lib-activation-jar-nul
* [Degree 3.0.4](attachments/CsProcessletIntoDegreeTre/deegree-wps-demo-3.0.4.war)
* [start.bat](attachments/CsProcessletIntoDegreeTre/start.bat)
* [GetSlope.xml](attachments/CsProcessletIntoDegreeTre/GetSlope.xml)
* [GetZ.xml](attachments/CsProcessletIntoDegreeTre/GetZ.xml)
* [Sample workspace](attachments/CsProcessletIntoDegreeTre/workspace.xml)
* [Sample test page](attachments/CsProcessletIntoDegreeTre/wpsTest.html)
* [Cattura.PNG](attachments/CsProcessletIntoDegreeTre/Cattura.PNG)
* [Cattura2.PNG](attachments/CsProcessletIntoDegreeTre/Cattura2.PNG)
* [CORS Filter](attachments/CsProcessletIntoDegreeTre/cors-filter-1.2.1.jar)