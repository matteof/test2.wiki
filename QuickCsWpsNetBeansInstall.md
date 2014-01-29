 * Disinstallare Apache Tomcat di NetBeans[[BR]]
   (Francesco ti consiglierei di disinstallare tutti Tomcat e di usarne uno solo)

 * Installare Tomcat 7.0.50 [[BR]]
   {{{\\192.168.211.224\PcInstallerNew\JAVA\ }}} [[BR]]
   in [[BR]]
  {{{ C:\apache-tomcat-7.0.50 }}} [[BR]]

 * Configurare utente (copia file allegato nella directory "conf")[[BR]]

 * Copiare degree da Venus:[[BR]]
  {{{ \\venus\E\apache_software_foundation\Tomcat_7.0.11\webapps\stoc3#3draster_deegree-wps }}} [[BR]]
  in [[BR]]
   {{{ C:\apache-tomcat-7.0.50\webapps\3draster_deegree-wps }}}  [[BR]]

 * Lanciare !NetBeans[[BR]]
 
 * Configurare nuovo server per il progeto DbMAP_CsWps

 * Aggiungere progetto "proc_degree3"[[BR]]
   Modificare build.xml (2 volte) al posto di
    {{{ <copy todir="D:\\DEVEL\\apache_software_foundation\\Tomcat_7.0.11\\webapps\\3draster_deegree-wps\\WEB-INF\\classes\\"> }}} [[BR]]
    mettere[[BR]]
    {{{ <copy todir="c:\\apache-tomcat-7.0.50\\webapps\\3draster_deegree-wps\\WEB-INF\\classes\\"> }}} [[BR]]

 * Aggiornare tutti gli SVN[[BR]]

 * VS - Compilare !ComputingServer, verificare con in output compaia la copia dei file senza errori.[[BR]]

 * !NetBeans - Compilare (build) "proc_degree3"[[BR]]

 * !NetBeans - Lanciare "DbMAP_CsWps" [[BR]]