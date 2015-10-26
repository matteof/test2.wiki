[[TOC(heading="Table of Contents")]]

## Legacy Geowerks diagrams
* [[IplTileMgr]] , [[IplTileInfo]] , [[TileBuffer]]  relactions described by class diagram: [diagrams](http://www.geoflyer.it/trac/gmd/ComputingServer/raw-attachment/wiki/WikiStart/tilebuffer.edg)


### [[IplTileMgr]]
* [[IplTileMgr]]::CheckFreeMemory() flowchart: [CheckFreeMemory()](http://www.geoflyer.it/trac/gmd/ComputingServer/raw-attachment/wiki/WikiStart/checkfreememory.edg)

[[attachments/Diagrams/WikiStart:checkfreememory.png]]
* [[IplTileMgr]]::MxGetBuffer() flowchart: [MxGetBuffer()](http://www.geoflyer.it/trac/gmd/ComputingServer/raw-attachment/wiki/WikiStart/mxgetbuffer.edg)


### [[IplTileInfo]]
* [[IplTileInfo]]::LoadTile() flowchart: [gettilebuffer()](http://www.geoflyer.it/trac/gmd/ComputingServer/raw-attachment/wiki/WikiStart/WikiStart:gettilebuffer.edg)
* [[IplTileInfo]]::MxTilecallback flowchart with mutex/locks shown in evidence: [MxTileCallBack()](http://www.geoflyer.it/trac/gmd/ComputingServer/raw-attachment/wiki/WikiStart/tilecallback_very_exploded.edg)
* [[IplTileInfo]]::SaveTileBuffer() flowchart: [savetilebuffer()](http://www.geoflyer.it/trac/gmd/ComputingServer/raw-attachment/wiki/WikiStart/savetilebuffer.edg)

## SDK Architecture

[[attachments/Diagrams/WikiStart:sdk.png]] 

### Study for new [[RasterLib]]
* Proposed flowchart with mutex/locks shown in evidence for new [[MxTilecallback]], capable of concurrent tile loading: [Proposed [[MxTileCallBack]]](http://www.geoflyer.it/trac/gmd/ComputingServer/raw-attachment/wiki/WikiStart/new_tilecallback_veryexploded.edg)

[[attachments/Diagrams/WikiStart:new_tilecallback_veryexploded.png]] 
* [[DataAccess]] class diagram (proposal with two different driver managers): [DataAccess](raw-attachment:WikiStart:DataAccess.edg)
* Driver manager class diagram: [drivermanager](http://www.geoflyer.it/trac/gmd/ComputingServer/raw-attachment/wiki/WikiStart/drivermanager.edg)

[[attachments/Diagrams/WikiStart:drivermanager.png]]
* [[RasterLib]]::Open flowchart: [RasterLib::Open](http://www.geoflyer.it/trac/gmd/ComputingServer/raw-attachment/wiki/WikiStart/rasterlib_open.edg)

[[attachments/Diagrams/WikiStart:rasterlib_open.png]]

### Study for unified architecture wms-like/ wps-like / desktop-client oriented Computing Server SDK

In the following discussion, we will make use of the concept of **LayerList**, i.e: a collection of layers.

The purpose is to make a core that could be employed to give a unified basis for the construction of following applications:
* Gis desktop application (Geowerks-like) client for [[CsSdk]], based on a project-based workspace;
* WMS/WCS/WFS-like OGC web server, based on a concept of workspace defined at configuration time.

[[[attachments/Diagrams/WikiStart:wmslike-processing.png)]([Image(WikiStart:gwclient_processing.png]])]
