[[TOC(heading="Table of Contents")]]

== Legacy Geowerks diagrams ==

* IplTileMgr , IplTileInfo , TileBuffer  relactions described by class diagram: [http://www.geoflyer.it/trac/gmd/ComputingServer/raw-attachment/wiki/WikiStart/tilebuffer.edg diagrams]


=== IplTileMgr ===

* IplTileMgr::CheckFreeMemory() flowchart: [http://www.geoflyer.it/trac/gmd/ComputingServer/raw-attachment/wiki/WikiStart/checkfreememory.edg CheckFreeMemory()]

[[Image(WikiStart:checkfreememory.png)]]

* IplTileMgr::MxGetBuffer() flowchart: [http://www.geoflyer.it/trac/gmd/ComputingServer/raw-attachment/wiki/WikiStart/mxgetbuffer.edg MxGetBuffer()]


=== IplTileInfo ===

* IplTileInfo::LoadTile() flowchart: [http://www.geoflyer.it/trac/gmd/ComputingServer/raw-attachment/wiki/WikiStart/WikiStart:gettilebuffer.edg gettilebuffer()]

* IplTileInfo::MxTilecallback flowchart with mutex/locks shown in evidence: [http://www.geoflyer.it/trac/gmd/ComputingServer/raw-attachment/wiki/WikiStart/tilecallback_very_exploded.edg MxTileCallBack()]

* IplTileInfo::SaveTileBuffer() flowchart: [http://www.geoflyer.it/trac/gmd/ComputingServer/raw-attachment/wiki/WikiStart/savetilebuffer.edg savetilebuffer()]

== SDK Architecture ==

[[Image(WikiStart:sdk.png)]] 

=== Study for new RasterLib ===

* Proposed flowchart with mutex/locks shown in evidence for new MxTilecallback, capable of concurrent tile loading: [http://www.geoflyer.it/trac/gmd/ComputingServer/raw-attachment/wiki/WikiStart/new_tilecallback_veryexploded.edg Proposed MxTileCallBack]

[[Image(WikiStart:new_tilecallback_veryexploded.png)]] 

* DataAccess class diagram (proposal with two different driver managers): [raw-attachment:WikiStart:DataAccess.edg DataAccess]

* Driver manager class diagram: [http://www.geoflyer.it/trac/gmd/ComputingServer/raw-attachment/wiki/WikiStart/drivermanager.edg drivermanager]

[[Image(WikiStart:drivermanager.png)]]

* RasterLib::Open flowchart: [http://www.geoflyer.it/trac/gmd/ComputingServer/raw-attachment/wiki/WikiStart/rasterlib_open.edg RasterLib::Open]

[[Image(WikiStart:rasterlib_open.png)]]

=== Study for unified architecture wms-like/ wps-like / desktop-client oriented Computing Server SDK ===

In the following discussion, we will make use of the concept of '''LayerList''', i.e: a collection of layers.

The purpose is to make a core that could be employed to give a unified basis for the construction of following applications:

* Gis desktop application (Geowerks-like) client for CsSdk, based on a project-based workspace;
* WMS/WCS/WFS-like OGC web server, based on a concept of workspace defined at configuration time.

[[Image(WikiStart:gwclient_processing.png)]]
[[Image(WikiStart:wmslike-processing.png)]]
