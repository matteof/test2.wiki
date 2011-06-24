== Legacy Geowerks diagrams ==

* IplTileMgr , IplTileInfo , TileBuffer  relactions described by class diagram: [raw-attachment:tilebuffer.edg diagrams]


=== IplTileMgr ===

* IplTileMgr::CheckFreeMemory() flowchart: [raw-attachment:checkfreememory.edg CheckFreeMemory()]

[[Image(checkfreememory.png)]]

* IplTileMgr::MxGetBuffer() flowchart: [raw-attachment:mxgetbuffer.edg MxGetBuffer()]


=== IplTileInfo ===

* IplTileInfo::LoadTile() flowchart: [raw-attachment:gettilebuffer.edg gettilebuffer()]

* IplTileInfo::MxTilecallback flowchart with mutex/locks shown in evidence: [raw-attachment:tilecallback_very_exploded.edg MxTileCallBack()]

* IplTileInfo::SaveTileBuffer() flowchart: [raw-attachment:savetilebuffer.edg savetilebuffer()]



==SDK Architecture ==

[[Image(sdk.png)]] 

== Study for new RasterLib ==

* Proposed flowchart with mutex/locks shown in evidence for new MxTilecallback, capable of concurrent tile loading: [raw-attachment:new_tilecallback_veryexploded.edg Proposed MxTileCallBack]

[[Image(new_tilecallback_veryexploded.png)]] 

* DataAccess class diagram (proposal with two different driver managers): [raw-attachment:DataAccess.edg DataAccess]

* Driver manager class diagram: [raw-attachment:drivermanager.edg drivermanager]

[[Image(drivermanager.png)]]

* RasterLib::Open flowchart: [raw-attachment:rasterlib_open.edg RasterLib::Open]

[[Image(rasterlib_open.png)]]

== Study for unified architecture wms-like/ wps-like / desktop-client oriented Computing Server SDK ==

In the following discussion, we will make use of the concept of '''LayerList''', i.e: a collection of layers.

The purpose is to make a core that could be employed to give a unified basis for the construction of following applications:

* Gis desktop application (Geowerks-like) client for CsSdk, based on a project-based workspace;
* WMS/WCS/WFS-like OGC web server, based on a concept of workspace defined at configuration time.

[[Image(gwclient_processing.png)]]
[[Image(wmslike-processing.png)]]
