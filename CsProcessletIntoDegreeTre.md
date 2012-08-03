= Installare e debuggare le CS Processlet nel WPS di Degree 3 =
[[TOC(heading="Table of Contents")]]
[[BR]]

== Installazione == 

=== Prerequisiti generali ===
* Definire una cartella per le DLL del computing server.[[BR]] 
[[Image(Cattura2.PNG)]]

Gli script copieranno le DLL compiate nella cartella indicata dalla variabile di ambiente: '''CS_LIB_DLL''' [[BR]] Supponiamo sia {{{C:\ComputingServer\}}}

* Installare [file://dati/PcInstaller/DEVEL\IPP/w_ipp_7.0.2.154_ia32.exe IPP]
* Installare i [http://www.geoflyer.it/navionics/3dus/runtime/vcredist_x86.exe "Runtime Microsoft"] 

=== Installazione di Degree in Tomcat ===
Prerequisiti:
 * Java jdk1.6.0_26 ''Attenzione'' deve essere 32-bit
 * Tomcat 7.0.11 a 32 bit
 * Installazione WAR [attachment:deegree-wps-demo-3.0.4.war]

Modifiche effettuate su Tomcat per il deploy:
 * Cartella "bin": aggiunto uno start.bat con indicazione delle cartelle JAVA_HOME (oppure JRE_HOME) e CS_LIB_DLL: [attachment:start.bat]
 * Modificati gli attributi delle cartelle "work" e "webapps": tolto solo lettura, e acconsentito accesso/controllo a tutti gli utenti.
 * Effettuato deploy dal [http://localhost:8080/manager/html "Manager"]

Con %CATALINA_HOME% indichiamo la directory di installazione di Tomcat

=== Installazione nostre Processlet in Degree ===
 * Lanciare il bat (trovi i batch in DEVEL/Builder/!ComputingServer/installer/) per copiare le DLL compilate in '''CS_LIB_DLL'''

(I seguenti passi saranno automatizzati in futuro)
 * Copiare dal build di !NetBeans le classi: !CsReqListener.class, !CsReqListener$CsRequestProcessor.class in[[BR]]
   ''%CATALINA_HOME%\webapps\deegree-wps-demo-3.0.4\WEB-INF\classes\org\deegree\wps\''

 * Copiare la descrizione dei servizi (ad esempio [attachment:GetZ.xml] e [attachment:GetSlope.xml] ) in [[BR]]
   ''%CATALINA_HOME%\\webapps\deegree-wps-demo-3.0.4\WEB-INF\workspace\processes\''

 * Copiare la pagina di esempio test [attachment:wpsTest.html] in [[BR]]
   ''%CATALINA_HOME%\webapps\deegree-wps-demo-3.0.4'' ed accedervi al [http://localhost:8080/deegree-wps-demo-3.0.4/wpsTest.html link]

 * Lanciare Tomcat nuovamente.

[[BR]]
== Configurare == 

=== Configurare un workspace ===
Copiate un [attachment:workspace.xml] in '''CS_DLL_DIR'''.[[BR]]
Configurare il workspace con i layer e i path corretti.


=== Parametro opzionale nel web.xml processorDllName in Degree ===

Parametro '''processorDllName''' di context della servlet deegree nel '''web.xml'''.

Consente di selezionare il nome della dll del Processor da caricare nel '''CsReqListener''' in modo da poter caricare la versione di debug.
Esempio:
{{{#!xml
<context-param>
        <param-name>processorDllName</param-name>
        <param-value>Processor_dbg</param-value>
</context-param>
}}}


[[BR]]
== Debug ==

Installare le DLL di debug.

=== Processor C++ ===
Per debuggare gli algoritmi e le librerie C++ è possibile lanciare Tomcat dove è installato "degree" con le processlet, in debug, direttemente da VisualStudio.

[[Image(Cattura.PNG)]]

I parametri vanno da impostare nella dialog di !VisualStudio  sono, fate attenzione hai PATH:
 * Command :[[BR]]
  {{{ 
   "C:\Program Files (x86)\Java\jdk1.6.0_26\bin\java.exe" 
   }}}
 * Command Arguments (senza a capo):[[BR]]
  {{{ 
-Djava.util.logging.config.file="C:\apache_software_foundation\Tomcat_7.0.11\conf\logging.properties" -Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager  -agentlib:jdwp=transport=dt_shmem,address=tomcat_shared_memory_id,server=y,suspend=n  -Djava.endorsed.dirs="C:\apache_software_foundation\Tomcat_7.0.11\endorsed" -classpath "C:\apache_software_foundation\Tomcat_7.0.11\bin\bootstrap.jar;C:\apache_software_foundation\Tomcat_7.0.11\bin\tomcat-juli.jar" -Dcatalina.base="C:\apache_software_foundation\Tomcat_7.0.11" -Dcatalina.home="C:\apache_software_foundation\Tomcat_7.0.11" -Djava.io.tmpdir="C:\apache_software_foundation\Tomcat_7.0.11\temp" org.apache.catalina.startup.Bootstrap  start 
   }}}
 * Environment:[[BR]]
  {{{
    CS_LIB_DLL=C:\ComputingServer\ 
    PATH=%CS_DLL_DIR%;%PATH% 
  }}}

In alternativa ci si può attaccare al processo Tomcat già avviato da Visual Studio.

