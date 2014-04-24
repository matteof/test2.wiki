= Tools per l'idrologia =

[[TOC]]

== Calcolo area di esondazione ==
{{{
http://www.geoflyer.it/stoc3/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=ComputeFloodPolygon&&srid=EPSG:3003&DataInputs=x=1625936.5;y=4831261.30078125;h=1;source=workspace:toscana3drf_32m;dateTime=2012,9,20,0,0,0;format=json&RawDataOutput=wktgeometry
}}}

{{{
{"geom": "MULTIPOLYGON (((1572432.5 4887472.5 0,1572624.5 4887440.5 0,1572720.5 4887312.5 0,1572880.5 4887376.5 0,1573040.5 4887024.5 0,1573200.5 4887184.5 0,
...
...
...
1721360.5 4680240.5 0)))"}
}}}

[[Image(flood.jpg)]]
== Calcolo della linea di deflusso ==

{{{
http://www.geoflyer.it/stoc3/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=CalcFlowLine&DataInputs=x=1711280.5;y=4750723.69921875;source=workspace:toscana3drf_32m;dateTime=2012,9,20,0,0,0;format=json&RawDataOutput=wktgeometry
}}}

{{{
{"geom": "LINESTRING (1711280.5 4750736.5 0,
...
...
...
1706352.5 4754576.5 0)"}
}}}

[[Image(downflow.jpg)]]

== Calcolo del bacino di una diga ==

{{{
http://www.geoflyer.it/stoc3/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=CalcDikeBasin&&DataInputs=points=LINESTRING%281644560.5%204756720.5009765625,%201649168.5%204751984.5009765625%29;source=workspace:toscana3drf_32m;dateTime=2012,9,20,0,0,0;format=json&RawDataOutput=wktgeometry
}}}

{{{
{"geom": "MULTIPOLYGON (((1646576.5 4763088.5 0,..
...
...,
1652304.5 4758320.5 0)))", "level": "0.000000"}
}}}
[[Image(dike1.jpg)]]

Definizione della diga

[[Image(dike2.jpg)]]

Calcolo del bacino della diga