[[TOC]]

== Richieste asincrone WPS e sincrone ==

Le richieste al computing server possono essere :

*  sincrone: la risposta HTTP contiene la risposta alla richiesta WPS;
* asincrone: la risposta HTTP contiene un identificativo per il reperimento della risposta effettiva alla richiesta WPS; la risposta effettiva e' disponibile quando il calcolo viene notificato come completato. E' necessario quindi effettuare un polling da parte del richiedenete sullo stato di esecuzione della richiesta per sapere quando il calcolo e' terminato o se ci sono stati errori.

Per poter identificare una richiesta e distinguirla da altre eventualmente in corso, ad ogni richiesta e' associato un identificativo unico.

Tipicamente nella presente implementazione le richieste sincrone hanno un identificativo del tipo : <numero decimale>syn (es: 11syn , 10236syn, ...), mentre le richieste asicrone hanno un identificativo del tipo  <numero-esadecimale> (es: 1477cbdef7a, 1477cbdabc, ... ). Con tale convenzione si puo' a colpo d'occhio capire a partire dall' id se la richiesta e' sincrona oppure no.

Il protocollo WPS stabilisce che la richiesta sia asinrona quando sono vere tutte le seguenti condizioni:

* il parametro HTTP &storeExecuteResponse=true : impone il salvataggio della risposta resa persistente nella cartella tmp di tomcat per futuri riutilizzi;
* il parametro HTTP &status=true : impone che la richiesta abbia uno stato richiedibile a partire da opportuno id restituito dal server;
* non e' richiesta la risposta immediata, ad esempio con il parametro HTTP &RawDataOutput=...

In presenza di richiesta asincrona, il server ritorna un documento XML dove viene specificato l'indirizzo a cui richiedere lo stato di progresso della richiesta.

== Esempio ==

- richiesta asincrona (flood asincrono): 

{{{
http://localhost:8084/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=ComputeFloodPolygon&&srid=EPSG:3003&DataInputs=x=1633872.5;y=4765744.5;h=11;source=toscana3drf_32m;dateTime=2012,9,20,0,0,0;format=json;zmin=-10000&storeExecuteResponse=true&status=true
}}}

a cui seguira' la risposta:
{{{

<wps:ExecuteResponse service="WPS" version="1.0.0" xml:lang="en" xsi:schemaLocation="http://www.opengis.net/wps/1.0.0 http://schemas.opengis.net/wps/1.0.0/wpsExecute_response.xsd" serviceInstance="http://localhost:8084/3draster_deegree-wps//services?service=WPS&request=GetCapabilities&version=1.0.0" statusLocation="http://localhost:8084/3draster_deegree-wps//services?service=WPS&version=1.0.0&request=GetResponseDocument&identifier=147824686cf"><wps:Process wps:processVersion="1.0.0"><ows:Identifier>ComputeFloodPolygon</ows:Identifier><ows:Title>Computing Server Processlet wrapper.</ows:Title><ows:Abstract>The Computing Server Processlet wrapper.</ows:Abstract></wps:Process><wps:Status creationTime="2014-07-29T13:20:18.359Z"><wps:ProcessStarted percentCompleted="0">Process execution started@2014-07-29T13:20:18.184Z</wps:ProcessStarted></wps:Status></wps:ExecuteResponse>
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



== Progress feedback ==

Durante l'esecuzione di una richiesta, essa ha la capacita' di aggiornare lo stato di esecuzione monitorato dal ComputingServer.
Lo stato di progresso di esecuzione di una richiesta puo' essere pertanto ottenuto con una opportuna richiesta.


=== Stato di progresso WPS ===


=== Stato di progresso ComputingServer ===




== Cancellazione di richieste pendenti ==

== Processo CS TalkWithMgr ==

=== msg=GetRequestList ===

=== msg=Abort xxx ===

=== msg=GetVersionInfo ===
