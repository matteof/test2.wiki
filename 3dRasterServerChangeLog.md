# Changelog
[[TOC(heading="Table of Contents")]]
(XXX macro: "BR")

### Librerie .dll/.so
* DLL 3D Raster Server (1.4.1) Versioni Win 64/32:
   * supporto per sorgenti di dati vettoriali Abaco [[DbGis]] per la visualizzazione procedurale

   [DLL 3D Raster Server (1.3.6) Windows 64 bit](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.4.1_win64.rar).

   [DLL 3D Raster Server (1.3.6) Windows 32 bit](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.4.1_win32.rar).

* DLL 3D Raster Server (1.3.6) Versioni Linux 64, Win 64/32:
   * supporto per immagini gbr RGB e grayscale 8 bit nel [[ComputingServer]];
   * nuove funzioni per il calcolo del footprint di immagini aeree a partire dalla DEM;
   * [GeoGbrTools](http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/ImportLibAndGeoGbrTools) applicativo da riga di comando per la creazione di gbr l'importazione da singolo file o da folder
   * [ImportLibSdk](http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/ImportLibAndGeoGbrTools) libreria per la creazione e l'importazione programmatica di immagini gbr
   * [GeoImageLibSdk](http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/GeoImageLib) libreria per l' accesso in lettura di immagini gbr

  [DLL 3D Raster Server (1.3.6) Windows 64 bit](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.3.6_win64.rar).

  [DLL 3D Raster Server (1.3.6) Windows 32 bit](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.3.6_win32.rar).

  [DLL 3D Raster Server (1.3.6) Linux 64 bit](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.3.6_linux64.rar).

  [GeoGbrTools applicativo da riga di comando 64 bit (Windows) per l'importazione e la creazione di gbr](http://www.geoflyer.it/abaco/3drasterserver/GeoGbrTools_1.3.6_win64.rar)

  [ImportLib libreria per Windows 32 bit/64bit e Linux 64 bit per  l'importazione e la manipolazione di gbr](http://www.geoflyer.it/abaco/3drasterserver/ImportLibSdk_1.3.6.rar)

  [GeoImageLib libreria per Windows 32 bit/64bit e Linux 64 bit per la lettura di di gbr](http://www.geoflyer.it/abaco/3drasterserver/GeoImageLibSdk_1.3.6.rar)

* DLL 3D Raster Server (1.3.5) Versioni Linux 64, Win 64/32:
   * riorganizzazione e razionalizzione dell'albero di deployment del [[ComputingServer]] (Win32, Win64, Linux64), conformemente al nuovo assetto delle librerie richiesto per la configurabilita' ; sono stati migliorati il sistema di script per la compilazione e deployment; e' stato migliorato l'insieme di dipendenze delle librerie dinamiche in particolare per linux 64;
   * sviluppo pool di connessioni per raster 3drf su postgres e oracle;
   * sviluppo pool di connessioni per il sottosistema procedurale su postgres e oracle;
   * sviluppo dei [[RasterSource]] di tipo shared: cache delle tile condivisa tra differenti richieste e accessibile in modo concorrente;
   * migliore supporto delle ferrovie nel sottosistema di visualizzazione procedurale.
 
  [DLL 3D Raster Server (1.3.5) Windows 64 bit](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.3.5_win64.rar).

  [DLL 3D Raster Server (1.3.5) Windows 32 bit](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.3.5_win32.rar).

  [DLL 3D Raster Server (1.3.5) Linux 64 bit](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.3.5_linux64.rar).

* DLL 3D Raster Server (1.3.0) Versioni Linux 64, Win 64/32. Nuove funzioni: curve di livello; calcolo area compresa in un range di altezze; calcolo area con pendenza compresa in un range di pendenze; disegno dello shading della DEM nella visualizzazione procedurale; API per l'amministrazione del Computing Server e del sottosistema procedurale.

  [DLL 3D Raster Server (1.3.0) Windows 32 bit](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.3.0_win32.rar).


* DLL 3D Raster Server (1.2.1) Versioni Linux 64, Win 64/32. Nuove funzioni: test di linea di vista e calcolo statistiche; disegno procedurale delle ferrovie:

  [DLL 3D Raster Server (1.2.1) Windows 64 bit](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.2.1_win64.rar) 

  [DLL 3D Raster Server (1.2.1) Windows 32 bit](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.2.1_win32.rar).

  [DLL 3D Raster Server (1.2.1) Linux 64 bit](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.2.1_linux64.rar) 

* [DLL 3D Raster Server (1.2.0)](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.2.0.rar) Funzione per il calcolo del bacino di drenaggio; Funzione per il calcolo della mappa di visibilita'; Funzione per il calcolo del processo di versamento a volume definito e nuova implementazione del calcolo della linea di flusso; Possibilita' di avere processi asincroni : Interrompibilita' di processi lunghi, feedback di processo ; gestione migliorata del carico di richieste. Migliorato driver Oracle 3drf.
* [DLL 3D Raster Server (1.1.8)](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.1.8.rar) Fixes : fixes concernenti la funzione [[MergeDem]] per Raster a Risoluzione Varibile, la funzione calcflowline e la gestione di alcuni sistemi di coordinate;
* [DLL 3D Raster Server (1.1.7)](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.1.7.rar) Fixes nella dll [[RasterEdit]] del 3dRasterServer (funzioni coinvolte: mergedem e calcolo bacino diga);
* [DLL 3D Raster Server (1.1.6)](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.1.6.rar) upload/rasterizzazione di una mesh (.shp, .gml, ...) su DEM con e senza punti di controllo, funzione di differenze di volume su DEM tra istanti diversi, funzione di merging tra DEM con smoothing sui bordi; supporto per le strade nella generazione procedurale delle texture; 
* [DLL 3D Raster Server (1.1.5)](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.1.6.rar) Fixes [[MeshAlgos]].dll (connessioni perse in [[GetFullMeshAlgo]]) e [[RasterEdit]].dll (anomalie in [[CalcFlowLine]] ) 
* [DLL 3D Raster Server (1.1.4)](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.1.6.rar) Fixes supporto a db Oracle (date);
* [DLL 3D Raster Server (1.1.3)](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.1.3.rar) Fixes, nuove API di upload DEM temporanee .
* [DLL 3D Raster Server (1.1.2)](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.1.2.rar) Nuovi processi WPS per: misurazione mediata su poligono di altezza, pendenza, esposizione; calcolo linea di deflusso, e bacino della diga; Copia con upload su dem con e senza GCP.
* [DLL 3D Raster Server (1.1.1)](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.1.1.rar) Migliorata importazione e gestione raster RVR Oracle. Fixes.
* [DLL 3D Raster Server (1.1.0)](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.1.0.rar) Supporto Raster a Risoluzione Variabile; Nuovi processi WPS per: generazione di mesh dalla DEM senza semplificazione; Estesa Visualizzazione procedurale [generazione procedurale delle textures](ProcTxt).
* [DLL 3D Raster Server (1.0.0)](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_1.0.0.rar) Nuovi processi WPS per: [generazione procedurale delle textures](ProcTxt); generazione di mesh dal raster degli errori precalcolati dalla DEM; calcolo area di esondazione su DEM.
* [DLL 3D Raster Server (0.9.5)](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_0.9.5.rar) Nuova feature: integrazione 3dtk/builder3d (generazione di mesh dal raster degli errori precalcolati dalla DEM)
* [DLL 3D Raster Server (0.9.0)](http://www.geoflyer.it/abaco/3drasterserver/CsDllDir_0.9.0.rar)


### Servlet e applicazione client web di test

versione 1.3.6
* [3D Raster Servlet ](http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.4.1.rar) : amministrazione supporto procedurale Abaco [[DbGis]]

* [Applicativo client web 1.4.1](http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.4.1.rar)

versione 1.3.6
* [3D Raster Servlet ](http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.3.6.rar) : supporto per gbr RGB e grayscale

* [Applicativo client web 1.3.6](http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.3.6.rar) : supporto per gbr RGB e grayscale

versione 1.3.5
* [3D Raster Servlet ](http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.3.5.rar) : migliore supporto upload : e' possibile uploadare files direttamente nelle richieste WPS di tipo POST multipart, senza necessita' di appoggiarsi a servizi esterni.
* [Applicativo client web 1.3.5](http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.3.5.rar) : fixes

versione 1.3.0
* [3D Raster Servlet ](http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.3.0.rar) : applicazione Web per l'amministrazione del Computing Server e del sottosistema procedurale. 
* [Applicativo client web 1.3.0](http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.3.0.rar) : area della porzione della DEM a quota compresa in intervallo; area della porzione della DEM a pendenza compresa in intervallo; curve di livello.

versione 1.2.1
* [3D Raster Servlet ](http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.2.1.rar) : aggiunto supporto piattaforma per linux.
* [Applicativo client web 1.2.1](http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.2.1.rar) : linea di vista, calcolo statistiche.

versione 1.2.0
* [3D Raster Servlet ](http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.2.0.rar) : errori WPS sono tornati come errori http 400
* [Applicativo client web 1.2.0](http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.2.0.rar) : Bacino di drenaggio, mappa di visibilita', sversamento a volume limitato, richieste asincrone.

versione 1.1.8
* [Applicativo client web di test 1.1.8](http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.1.8.rar)

versione 1.1.6
* [3D Raster Servlet ](http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.1.6.rar) 
* [Applicativo client web di test 1.1.6](http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.1.6.rar)

versione 1.1.4
* [3D Raster Servlet ](http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.1.4.rar) 
* [Applicativo client web di test 1.1.4](http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.1.6.rar)

versione 1.1.3
* [3D Raster Servlet ](http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.1.3.rar) : nuove API upload in 3d [[RasterServer]], [vedi qui](http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/GcpCopyMap2)
* [Applicativo client web 1.1.3](http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.1.3.rar)

versione 1.1.2
* [3D Raster Servlet](http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.1.2.rar)
* [Applicativo client web di test 1.1.2](http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.1.2.rar) : upload DEM temporanee [vedi qui](http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/GcpCopyMap)

versione 1.1.1
* [3D Raster Servlet](http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.1.1.rar)

versione 1.1.0
* [3D Raster Servlet](http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.1.0.rar)
* [Applicativo web di test](http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.1.0.rar)

versione 1.0.0
* [3D Raster Servlet](http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_1.0.0.rar)
* [Applicativo web di test](http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_1.0.0.rar)
 
versione 0.9.0
* [3D Raster Servlet](http://www.geoflyer.it/abaco/3drasterserver/3draster_deegree-wps_0.9.0.rar)
* [Applicativo web di test](http://www.geoflyer.it/abaco/3drasterserver/DbMAP_CsWps_0.9.0.rar)
(XXX macro: "BR")(XXX macro: "BR")
