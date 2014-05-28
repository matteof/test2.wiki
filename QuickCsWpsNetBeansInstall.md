 * Impostare CS_DLL_DIR e PATH (vedi pagina precedente).

 * Installare JDK a 32bit 
   {{{\\dati\PcInstaller\DEVEL\JAVA\JDK\jdk-6u26-windows-i586.exe }}}  

 * Disinstallare Apache Tomcat di NetBeans[[BR]]
   (Francesco ti consiglierei di disinstallare tutti Tomcat e di usarne uno solo)

 * Installare Tomcat 7.0.50 [[BR]]
   {{{\\192.168.211.224\PcInstallerNew\JAVA\ }}} [[BR]]
   in [[BR]]
  {{{ C:\apache-tomcat-7.0.50 }}} [[BR]]

 * Configurare utente (copia file allegato nella directory "conf")[[BR]]

 * Modificare catalina.bat[[BR]]
  {{{
rem ----- Execute The Requested Command ---------------------------------------
set CS_DLL_DIR=C:\ComputingServer\
set PATH=%CS_DLL_DIR%:%PATH%
echo Using PATH:   "%PATH%"
echo Using CS_DLL_DIR:   "%CS_DLL_DIR%"
echo Using CATALINA_BASE:   "%CATALINA_BASE%"
echo Using CATALINA_HOME:   "%CATALINA_HOME%"
echo Using CATALINA_TMPDIR: "%CATALINA_TMPDIR%"
}}}

 * Copiare degree da Venus:[[BR]]
  {{{ \\venus\E\apache_software_foundation\Tomcat_7.0.11\webapps\stoc3#3draster_deegree-wps }}} [[BR]]
  in [[BR]]
   {{{ C:\apache-tomcat-7.0.50\webapps\3draster_deegree-wps }}}  [[BR]]

 * Lanciare !NetBeans[[BR]]
 [[Image(menu.png)]]

 * Aggiungere piattaforma 32bit a Java Platforms[[BR]]
 [[Image(jdk32_1.png)]]
 [[Image(jdk32_2.png)]]

 * Configurare Tomcat 7.0.50 con per usare piattaforma 32bit.[[BR]]
 [[Image(tomcat_use_jdk32.png)]]

 * Configurare nuovo server per il progeto DbMAP_CsWps[[BR]]
 * Configurare anche piattaforma:
 [[Image(properties.png)]]


 * Aggiungere progetto "3draster_deegree-wps"[[BR]]

 * OBSOLETO: Aggiungere progetto "proc_degree3"[[BR]]
   OBSOLETO: Modificare build.xml (2 volte) al posto di:[[BR]]
   OBSOLETO: {{{ <copy todir="D:\\DEVEL\\apache_software_foundation\\Tomcat_7.0.11\\webapps\\3draster_deegree-wps\\WEB-INF\\classes\\"> }}} [[BR]]
   OBSOLETO: mettere[[BR]]
   OBSOLETO: {{{ <copy todir="c:\\apache-tomcat-7.0.50\\webapps\\3draster_deegree-wps\\WEB-INF\\classes\\"> }}} [[BR]]

 * Aggiornare tutti gli SVN[[BR]]

 * VS - Compilare !ComputingServer, verificare con in output compaia la copia dei file senza errori.[[BR]]

 * !NetBeans - Compilare (build) "3draster_deegree-wps"[[BR]]

 * !NetBeans - Lanciare "DbMAP_CsWps" [[BR]]