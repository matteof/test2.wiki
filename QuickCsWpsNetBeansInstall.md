* Impostare CS_DLL_DIR e PATH (vedi pagina precedente).

* Installare JDK a 32bit 
   `\\dati\PcInstaller\DEVEL\JAVA\JDK\jdk-6u26-windows-i586.exe `  

* Disinstallare Apache Tomcat di [[NetBeans]](XXX macro: "BR")
   (Francesco ti consiglierei di disinstallare tutti Tomcat e di usarne uno solo)

* Installare Tomcat 7.0.50 (XXX macro: "BR")
   `\\192.168.211.224\PcInstallerNew\JAVA\ ` (XXX macro: "BR")
   in (XXX macro: "BR")
  ` C:\apache-tomcat-7.0.50 ` (XXX macro: "BR")

* Configurare utente (copia file allegato nella directory "conf")(XXX macro: "BR")

* Modificare catalina.bat(XXX macro: "BR")

    rem ----- Execute The Requested Command ---------------------------------------
    set CS_DLL_DIR=C:\ComputingServer\
    set PATH=%CS_DLL_DIR%:%PATH%
    echo Using PATH:   "%PATH%"
    echo Using CS_DLL_DIR:   "%CS_DLL_DIR%"
    echo Using CATALINA_BASE:   "%CATALINA_BASE%"
    echo Using CATALINA_HOME:   "%CATALINA_HOME%"
    echo Using CATALINA_TMPDIR: "%CATALINA_TMPDIR%"


* Copiare degree da Venus:(XXX macro: "BR")
  ` \\venus\E\apache_software_foundation\Tomcat_7.0.11\webapps\stoc3#3draster_deegree-wps ` (XXX macro: "BR")
  in (XXX macro: "BR")
   ` C:\apache-tomcat-7.0.50\webapps\3draster_deegree-wps `  (XXX macro: "BR")

* Lanciare NetBeans(XXX macro: "BR")
 [[attachments/QuickCsWpsNetBeansInstall/menu.png]]

* Aggiungere piattaforma 32bit a Java Platforms(XXX macro: "BR")
 [ [[attachments/QuickCsWpsNetBeansInstall/jdk32_2.png)]([Image(jdk32_1.png]])]

* Configurare Tomcat 7.0.50 con per usare piattaforma 32bit.(XXX macro: "BR")
 [[attachments/QuickCsWpsNetBeansInstall/tomcat_use_jdk32.png]]

* Configurare nuovo server per il progeto DbMAP_CsWps(XXX macro: "BR")
* Configurare anche piattaforma:
 [[attachments/QuickCsWpsNetBeansInstall/properties.png]]


* Aggiungere progetto "3draster_deegree-wps"(XXX macro: "BR")

* OBSOLETO: Aggiungere progetto "proc_degree3"(XXX macro: "BR")
   OBSOLETO: Modificare build.xml (2 volte) al posto di:(XXX macro: "BR")
   OBSOLETO: ` <copy todir="D:\\DEVEL\\apache_software_foundation\\Tomcat_7.0.11\\webapps\\3draster_deegree-wps\\WEB-INF\\classes\\"> ` (XXX macro: "BR")
   OBSOLETO: mettere(XXX macro: "BR")
   OBSOLETO: ` <copy todir="c:\\apache-tomcat-7.0.50\\webapps\\3draster_deegree-wps\\WEB-INF\\classes\\"> ` (XXX macro: "BR")

* Aggiornare tutti gli SVN(XXX macro: "BR")

* VS - Compilare ComputingServer, verificare con in output compaia la copia dei file senza errori.(XXX macro: "BR")

* NetBeans - Compilare (build) "3draster_deegree-wps"(XXX macro: "BR")

* NetBeans - Lanciare "DbMAP_CsWps" (XXX macro: "BR")
* [tomcat-users.xml](attachments/QuickCsWpsNetBeansInstall/tomcat-users.xml)
* [menu.png](attachments/QuickCsWpsNetBeansInstall/menu.png)
* [properties.png](attachments/QuickCsWpsNetBeansInstall/properties.png)
* [tomcat_use_jdk32.png](attachments/QuickCsWpsNetBeansInstall/tomcat_use_jdk32.png)
* [jdk32_2.png](attachments/QuickCsWpsNetBeansInstall/jdk32_2.png)
* [jdk32_1.png](attachments/QuickCsWpsNetBeansInstall/jdk32_1.png)