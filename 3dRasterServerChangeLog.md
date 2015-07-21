= Changelog =
[[TOC(heading="Table of Contents")]]
[[BR]]

=== Librerie .dll/.so ===
 * DLL 3D Raster Server (1.4.1) Versioni Win 64/32:
   * supporto per sorgenti di dati vettoriali Abaco DbGis per la visualizzazione procedurale

   [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.4.1_win64.rar DLL 3D Raster Server (1.3.6) Windows 64 bit].

   [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.4.1_win32.rar DLL 3D Raster Server (1.3.6) Windows 32 bit].

 * DLL 3D Raster Server (1.3.6) Versioni Linux 64, Win 64/32:
   * supporto per immagini gbr RGB e grayscale 8 bit nel ComputingServer;
   * nuove funzioni per il calcolo del footprint di immagini aeree a partire dalla DEM;
   * [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/ImportLibAndGeoGbrTools GeoGbrTools] applicativo da riga di comando per la creazione di gbr l'importazione da singolo file o da folder
   * [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/ImportLibAndGeoGbrTools ImportLibSdk] libreria per la creazione e l'importazione programmatica di immagini gbr
   * [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/GeoImageLib GeoImageLibSdk] libreria per l' accesso in lettura di immagini gbr

  [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.3.6_win64.rar DLL 3D Raster Server (1.3.6) Windows 64 bit].

  [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.3.6_win32.rar DLL 3D Raster Server (1.3.6) Windows 32 bit].

  [http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.3.6_linux64.rar DLL 3D Raster Server (1.3.6) Linux 64 bit].

  [http://www.geoflyer.it/abaco/3drasterserver/GeoGbrTools_1.3.6_win64.rar GeoGbrTools applicativo da riga di comando 64 bit (Windows) per l'importazione e la creazione di gbr]

  [http://www.geoflyer.it/abaco/3drasterserver/ImportLibSdk_1.3.6.rar ImportLib libreria per Windows 32 bit/64bit e Linux 64 bit per  l'importazione e la manipolazione di gbr]

  [http://www.geoflyer.it/abaco/3drasterserver/GeoImageLibSdk_1.3.6.rar GeoImageLib libreria per Windows 32 bit/64bit e Linux 64 bit per la lettura di di gbr]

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


=== Servlet e applicazione client web di test ===

versione 1.3.6
 * [http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.4.1.rar 3D Raster Servlet ] : amministrazione supporto procedurale Abaco DbGis

 * [http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.4.1.rar Applicativo client web 1.4.1]

versione 1.3.6
 * [http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.3.6.rar 3D Raster Servlet ] : supporto per gbr RGB e grayscale

 * [http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.3.6.rar Applicativo client web 1.3.6] : supporto per gbr RGB e grayscale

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
[[BR]][[BR]]