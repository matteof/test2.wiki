'''''Copyright Notice'''. 
All information contained in this site is privileged, confidential, reserved and subject to copyright. [[BR]]
If you have reached this site in error, please notify the webadmin immediately and leave the site.[[BR]]
Any unauthorized use of the contents of this site is prohibited.''[[BR]][[BR]]

[[TOC]]
== 3D Raster Server ==

Questa è la pagina di ingresso al '''3D Raster Server'''. [[BR]]

[wiki:3dRasterServerChangeLog " >ChangeLog"]

[wiki:3dRasterServerSpec "> Specifiche generali e documenti"] di planning del progetto 3D Raster Server.

[wiki:3dRasterServerLibs "> Le librerie"] del 3D Raster Server.

[wiki:3dRasterServerInstall "> Istruzioni di installazione windows"] e [wiki:3dRasterServerInstallLinux " linux"]

[wiki:CsProcessletIntoDegreeTre "> Ambiente per debug del codice"]

[wiki:Config "> Parametri generali di configurazione ."]

[wiki:Workspace "> Configurazione dello workspace."]

=== Funzionalita' 3D Raster Server ===
[wiki:ProcTxt "> Generazione procedurale di Coverage Textures."]

[wiki:Rvr "> Raster a risoluzione variabile."] 

[wiki:GetFullMesh "> Generazione al volo di mesh da DEM senza semplificazione (GetFullMesh) ."] 

[wiki:DemAnalysis "> Funzioni di misurazione della dem mediate su poligono (GetAverageHeight, GetAverageSlope, GetAverageAzimuth) ."] 

[wiki:Hydrology "> Funzioni per l'idrografia esondazione, linea di deflusso, bacino della diga(ComputeFlood, CalcFlowLine, CalcDikeBasin) ."] 

[wiki:GcpCopyMap "> Interfaccia client Web DbMAP CsWps per la copia su DEM con e senza Ground Control Point ."]

[wiki:GcpCopyMap2 "> API WEB/WPS per la copia su DEM con e senza Ground Control Point ."]

[wiki:RasterizeMesh "> API WEB/WPS per la copia su DEM di porzioni di mesh."] 

[wiki:VolumeDifference " > Differenza di volume su DEM tra istanti diversi."] 

[wiki:DemMerge "> Merging tra DEM con smoothing sui bordi."]

[wiki:AsynchronousAndProgress " > Progress feedback, cancellazione, richieste asincrone. "]

[wiki:Hydrology#CalcOutletBasin " > Calcolo del bacino di drenaggio. "] 

[wiki:DemAnalysis#CalcViewShedMap " > Calcolo della mappa di visibilita'. "]

[wiki:Hydrology#CalcFlowFill " > Calcolo dei bacini generati da uno sversamento a volume fissato. "] 

[wiki:DemAnalysis#LineOfSightTest " > Visibilita' tra due posizioni. "]

[wiki:DemAnalysis#CalcContours " > Calcolo delle curve di livello su DEM"]

[wiki:DemAnalysis#CalcHeightArea " > Calcolo della parte di DEM di altezza compresa in un intervallo. "]

[wiki:DemAnalysis#CalcSlopeArea " > Calcolo della parte di DEM di pendenza compresa in un intervallo. "]

[wiki:DemAnalysis#CalcStats " > Calcolo di statistiche sulla DEM. "]

[wiki:Administrate " > Amministrazione "]

[wiki:Administrate#identifierConfigProcView " > Amministrazione del sottosistema Visualizzazione Procedurale"]

[wiki:3drfConnPool " > Pool di connessioni 3drf "]

[wiki:VistaLib " >Calcolo Footprint immagini con DEM "]

[wiki:GeoImageLib " >API per accesso a formato GBR "]

[wiki:ImportLibAndGeoGbrTools " >API e tool per caricamento coverage "]

[wiki:ProceduralDbGisService " > Driver procedurale verso servizi DbGis "]

[[BR]]
[[BR]]

=== Computing Server: Design ===

Questa sezione contiene documentazione di design del progetto '''Computing Server''' e di tutte le librerie che lo compongono. [[BR]]

- [wiki:MinutesOfMeetings "> Minutes of Meetings"]

- [wiki:GeoRasterLib "> GeoRasterLib"]: contiene documenti di design e altra documentazione utile per la libreria !GeoRasterLib e le relative librerie di supporto (!RasterLib, !ProjectionLib). 

- [wiki:DbMAP3DRaster "> DbMAP3D Raster"] format. 

- [wiki:Processor "> Processor and Algos DLLs"].

- [wiki:ParallelElaboration "> Raster parallel elaboration"].
[[BR]]

== RasterizerLib ==

