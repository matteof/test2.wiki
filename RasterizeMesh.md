# API WEB/WPS per la copia su DEM di porzioni di mesh

(XXX macro: "TOC")

[[attachments/RasterizeMesh/mesh.jpg]]

Le funzioni *CreateGbr'' (creazione di gbr con piramide per la visualizzazione) , ''CopyMap* (copia su dem) e [[GcpCopyMap]] (copia su dem con GCP), documentate in:

http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/GcpCopyMap2

sono state estese a supportare la copia a partire di MESH come rappresentazioni di DEM.

I seguenti formati di mesh sono supportati:

||# **Formato file*'||# '*Estensione**||
|| ESRI shapefile ||  .shp  ||
|| GML ||  .gml  ||
|| xyz ||  .xyz  ||
|| Comma Separated Value ||  .csv  ||

Le mesh da rasterizzare devono essere dotate di georeferenze (ad esempio il file .prj per gli shapefiles).

## Esempio

Mesh di esempio in formato shapefile, fornita tramite archivio zip comprendenet (shp,prj,shx,dbf) viene utilizzata per la copia con GCP. Ne viene mostrata una rasterizzazione su DEM temporanea.

[[attachments/RasterizeMesh/mesh2.jpg]]
* [d:\mesh.jpg](attachments/RasterizeMesh/mesh.jpg)
* [mesh2.jpg](attachments/RasterizeMesh/mesh2.jpg)