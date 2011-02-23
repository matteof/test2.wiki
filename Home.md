'''''Copyright Notice'''. 
All information contained in this site is privileged, confidential, reserved and subject to copyright. [[BR]]
If you have reached this site in error, please notify the webadmin immediately and leave the site.[[BR]]
Any unauthorized use of the contents of this site is prohibited.''[[BR]][[BR]]

= Computing Server Project =
[[TOC(heading="Table of Contents")]]

Questa e' la pagina ufficiale del progetto '''Computing Server'''. [[BR]]

[wiki:MinutesOfMeetings "> Minutes of Meetings"]

[wiki:PixImage "> CPixImage class documentation"]

[wiki:IppDocumentation "> Ipp documentation"]

== Old Geowerks diagrams ==

* IplTileMgr , IplTileInfo , TileBuffer  relactions described by class diagram: [raw-attachment:tilebuffer.edg diagrams]

=== IplTileMgr ===

* IplTileMgr::CheckFreeMemory() flowchart: [raw-attachment:checkfreememory.edg CheckFreeMemory()]

* IplTileMgr::MxGetBuffer() flowchart: [raw-attachment:mxgetbuffer.edg MxGetBuffer()]

=== IplTileInfo ===

* IplTileInfo::LoadTile() flowchart: [raw-attachment:gettilebuffer.edg gettilebuffer()]

* IplTileInfo::MxTilecallback flowchart with mutex/locks shown in evidence: [raw-attachment:tilecallback_very_exploded.edg MxTileCallBack()]

* IplTileInfo::SaveTileBuffer() flowchart: [raw-attachment:savetilebuffer.edg savetilebuffer()]


== Study for new RasterIO ==

* Proposed flowchart with mutex/locks shown in evidence for new MxTilecallback, capable of concurrent tile loading: [raw-attachment:new_tilecallback_veryexploded.edg Proposed MxTileCallBack]

* DataAccess class diagram (proposal with two different driver managers): [raw-attachment:DataAccess.edg DataAccess]

* Driver manager class diagram: [raw-attachment:drivermanager.edg drivermanager]

* RasterLib::Open flowchart: [raw-attachment:rasterlib_open.edg RasterLib::Open]

* Hybrid diagram (flow/class) [raw-attachment:ccprocessing.edg Computing Server Sdk]

== Study for unified architecture wms-like/ wps-like / desktop-client oriented Computing Server SDK ==

In the following discussion, we will make use of the concept of '''Workspace''', i.e: the context for operations, constituted by a collection of layers, their settings and general metadata.

The purpose is to make a core that could be employed to give a unified basis for the construction of following applications:

* Gis desktop application (Geowerks-like) client for CsSdk, based on a project-based workspace;
* WMS/WCS/WFS-like OGC web server, based on a concept of workspace defined at configuration time;
* WPS OGC web server, based on a concept of workspace mainly with the scope of the WPS request life;
[[Image(ccprocessing.png)]]
[[Image(gwclient_processing.png)]]
[[Image(wmslike-processing.png)]]
