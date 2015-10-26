**''Copyright Notice**. 
All information contained in this site is privileged, confidential, reserved and subject to copyright. (XXX macro: "BR")
If you have reached this site in error, please notify the webadmin immediately and leave the site.(XXX macro: "BR")
Any unauthorized use of the contents of this site is prohibited.''(XXX macro: "BR")(XXX macro: "BR")

(XXX macro: "TOC")
## 3D Raster Server

Questa è la pagina di ingresso al **3D Raster Server**. (XXX macro: "BR")

[" >[[ChangeLog]]"](3dRasterServerChangeLog)

["> Specifiche generali e documenti"](3dRasterServerSpec) di planning del progetto 3D Raster Server.

["> Le librerie"](3dRasterServerLibs) del 3D Raster Server.

["> Istruzioni di installazione windows"](3dRasterServerInstall) e [" linux"](3dRasterServerInstallLinux)

["> Ambiente per debug del codice"](CsProcessletIntoDegreeTre)

["> Parametri generali di configurazione ."](Config)

["> Configurazione dello workspace."](Workspace)

### Funzionalita' 3D Raster Server
["> Generazione procedurale di Coverage Textures."](ProcTxt)

["> Raster a risoluzione variabile."](Rvr) 

["> Generazione al volo di mesh da DEM senza semplificazione ([[GetFullMesh]]) ."](GetFullMesh) 

["> Funzioni di misurazione della dem mediate su poligono ([[GetAverageHeight]], [[GetAverageSlope]], [[GetAverageAzimuth]]) ."](DemAnalysis) 

["> Funzioni per l'idrografia esondazione, linea di deflusso, bacino della diga(ComputeFlood, [[CalcFlowLine]], [[CalcDikeBasin]]) ."](Hydrology) 

["> Interfaccia client Web DbMAP [[CsWps]] per la copia su DEM con e senza Ground Control Point ."](GcpCopyMap)

["> API WEB/WPS per la copia su DEM con e senza Ground Control Point ."](GcpCopyMap2)

["> API WEB/WPS per la copia su DEM di porzioni di mesh."](RasterizeMesh) 

[" > Differenza di volume su DEM tra istanti diversi."](VolumeDifference) 

["> Merging tra DEM con smoothing sui bordi."](DemMerge)

[" > Progress feedback, cancellazione, richieste asincrone. "](AsynchronousAndProgress)

[" > Calcolo del bacino di drenaggio. "](Hydrology#CalcOutletBasin) 

[" > Calcolo della mappa di visibilita'. "](DemAnalysis#CalcViewShedMap)

[" > Calcolo dei bacini generati da uno sversamento a volume fissato. "](Hydrology#CalcFlowFill) 

[" > Visibilita' tra due posizioni. "](DemAnalysis#LineOfSightTest)

[" > Calcolo delle curve di livello su DEM"](DemAnalysis#CalcContours)

[" > Calcolo della parte di DEM di altezza compresa in un intervallo. "](DemAnalysis#CalcHeightArea)

[" > Calcolo della parte di DEM di pendenza compresa in un intervallo. "](DemAnalysis#CalcSlopeArea)

[" > Calcolo di statistiche sulla DEM. "](DemAnalysis#CalcStats)

[" > Amministrazione "](Administrate)

[" > Amministrazione del sottosistema Visualizzazione Procedurale"](Administrate#identifierConfigProcView)

[" > Pool di connessioni 3drf "](3drfConnPool)

[" >Calcolo Footprint immagini con DEM "](VistaLib)

[" >API per accesso a formato GBR "](GeoImageLib)

[" >API e tool per caricamento coverage "](ImportLibAndGeoGbrTools)

[" > Driver procedurale verso servizi [[DbGis]] "](ProceduralDbGisService)

(XXX macro: "BR")
(XXX macro: "BR")

### Computing Server: Design

Questa sezione contiene documentazione di design del progetto **Computing Server** e di tutte le librerie che lo compongono. (XXX macro: "BR")

- ["> Minutes of Meetings"](MinutesOfMeetings)

- ["> [[GeoRasterLib]]"](GeoRasterLib): contiene documenti di design e altra documentazione utile per la libreria GeoRasterLib e le relative librerie di supporto (RasterLib, ProjectionLib). 

- ["> DbMAP3D Raster"](DbMAP3DRaster) format. 

- ["> Processor and Algos DLLs"](Processor).

- ["> Raster parallel editing"](ParallelEditing).
(XXX macro: "BR")

## [[RasterizerLib]]

* [DataAccess.edg](attachments/Home/DataAccess.edg)
* [rasterlib_open.edg](attachments/Home/rasterlib_open.edg)
* [tilecallback_exploded.edg](attachments/Home/tilecallback_exploded.edg)
* [tilecallback.edg](attachments/Home/tilecallback.edg)
* [mxgetbuffer.edg](attachments/Home/mxgetbuffer.edg)
* [tilebuffer.edg](attachments/Home/tilebuffer.edg)
* [tilecallback_very_exploded.edg](attachments/Home/tilecallback_very_exploded.edg)
* [new_tilecallback_exploded.edg](attachments/Home/new_tilecallback_exploded.edg)
* [new_tilecallback_veryexploded.edg](attachments/Home/new_tilecallback_veryexploded.edg)
* [checkfreememory.edg](attachments/Home/checkfreememory.edg)
* [savetilebuffer.edg](attachments/Home/savetilebuffer.edg)
* [gettilebuffer.edg](attachments/Home/gettilebuffer.edg)
* [drivermanager.edg](attachments/Home/drivermanager.edg)
* [gwclient_processing.png](attachments/Home/gwclient_processing.png)
* [wmslike-processing.png](attachments/Home/wmslike-processing.png)
* [wmslike-processing.edg](attachments/Home/wmslike-processing.edg)
* [gwclient_processing.edg](attachments/Home/gwclient_processing.edg)
* [checkfreememory.png](attachments/Home/checkfreememory.png)
* [drivermanager.png](attachments/Home/drivermanager.png)
* [rasterlib_open.png](attachments/Home/rasterlib_open.png)
* [new_tilecallback_veryexploded.png](attachments/Home/new_tilecallback_veryexploded.png)
* [sdk.png](attachments/Home/sdk.png)