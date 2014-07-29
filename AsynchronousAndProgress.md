[[TOC]]

== Progress feedback ==

=== Stato di progresso WPS ===

=== Stato di progresso ComputingServer ===

== Richieste asincrone WPS ==


== Cancellazione di richieste pendenti ==

== Processo CS TalkWithMgr ==


=== msg=GetRequestList ===

=== msg=Abort xxx ===

=== msg=GetVersionInfo ===




== Esempi ==

- richiesta asincrona (flood asincrono): 

{{{
http://localhost:8084/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=ComputeFloodPolygon&&srid=EPSG:3003&DataInputs=x=1633872.5;y=4765744.5;h=11;source=toscana3drf_32m;dateTime=2012,9,20,0,0,0;format=json;zmin=-10000&storeExecuteResponse=true&status=true
}}}
- richiesta di status WPS per richiesta asincrona:

{{{
http://localhost:8084/3draster_deegree-wps//services?service=WPS&version=1.0.0&request=GetResponseDocument&identifier=1477dc85659
}}}

- richiesta di output per richiesta asincrona completata: 
{{{
http://localhost:8084/3draster_deegree-wps//services?service=WPS&version=1.0.0&request=GetOutput&identifier=1477dc85659
}}}
- abort di richiesta asincrona: 
{{{
http://localhost:8084/3draster_deegree-wps//services?service=WPS&version=1.0.0&request=execute&identifier=TalkWithMgr&DataInputs=msg=Abort%201477dc85659
}}}
