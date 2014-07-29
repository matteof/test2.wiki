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
<wps:ExecuteResponse service="WPS" version="1.0.0" xml:lang="en" xsi:schemaLocation="http://www.opengis.net/wps/1.0.0 http://schemas.opengis.net/wps/1.0.0/wpsExecute_response.xsd" serviceInstance="http://localhost:8084/3draster_deegree-wps//services?service=WPS&request=GetCapabilities&version=1.0.0" statusLocation="http://localhost:8084/3draster_deegree-wps//services?service=WPS&version=1.0.0&request=GetResponseDocument&identifier=147824686cf">
   <wps:Process wps:processVersion="1.0.0">
      <ows:Identifier>ComputeFloodPolygon</ows:Identifier>
      <ows:Title>Computing Server Processlet wrapper.</ows:Title>
      <ows:Abstract>The Computing Server Processlet wrapper.</ows:Abstract>
   </wps:Process>
   <wps:Status creationTime="2014-07-29T13:20:18.359Z">
   <wps:ProcessStarted percentCompleted="0">
   Process execution started@2014-07-29T13:20:18.184Z</wps:ProcessStarted>
   </wps:Status>
</wps:ExecuteResponse>
}}}

Come si vede, tale risposta definisce l' url per il reperimento dello stato di tale richiesta:

{{{
http://localhost:8084/3draster_deegree-wps//services?service=WPS&version=1.0.0&request=GetResponseDocument&identifier=147824686cf
}}} 

dove si specifica che l' identificativo della richiesta, in tal esempio, e': '''147824686cf'''.

- richiesta di status WPS per richiesta asincrona:

Lo stato di progresso della richiesta asincrona puo' essere ottenuto tramite la richiesta:

{{{
http://localhost:8084/3draster_deegree-wps//services?service=WPS&version=1.0.0&request=GetResponseDocument&identifier=147824686cf
}}}

che ritorna un documento dela tipo:

{{{
<wps:ExecuteResponse service="WPS" version="1.0.0" xml:lang="en" xsi:schemaLocation="http://www.opengis.net/wps/1.0.0 http://schemas.opengis.net/wps/1.0.0/wpsExecute_response.xsd" serviceInstance="http://localhost:8084/3draster_deegree-wps//services?service=WPS&request=GetCapabilities&version=1.0.0" statusLocation="http://localhost:8084/3draster_deegree-wps//services?service=WPS&version=1.0.0&request=GetResponseDocument&identifier=147824686d0">
   <wps:Process wps:processVersion="1.0.0">
      <ows:Identifier>ComputeFloodPolygon</ows:Identifier>
      <ows:Title>Computing Server Processlet wrapper.</ows:Title>
      <ows:Abstract>The Computing Server Processlet wrapper.</ows:Abstract>
   </wps:Process>
   <wps:Status creationTime="2014-07-29T13:29:21.871Z">
      <wps:ProcessStarted percentCompleted="0">Tile: ( 0 -2 ) num tiles :15</wps:ProcessStarted>
   </wps:Status>
</wps:ExecuteResponse>
}}}

Oltre al preambolo di descrizione del processo WPS della richiesta e' specificato lo stato nel nodo {{{<wps:Status>}}}
La percentuale, definita dall'esecuzione del processo, e' data dall'attributo : {{{percentCompleted}}}.
Il messaggio di testo associato allo stato e' il testo contenuto  dal nodo : "{{{<wps:ProcessStarted>}}}, in questo esempio: 
{{{
Tile: ( 0 -2 ) num tiles :15
}}}

Quando la richiesta viene completata, nello stato compare il nodo {{{ProcessSucceeded}}} come ad esempio:

{{{
<wps:ProcessSucceeded>Process execution finished@2014-07-29T13:36:28.207Z</wps:ProcessSucceeded>
}}}

Inoltre nel nodo <wps:ProcessOutputs> comparira' il "payload" della risposta tipicamente in encoding base64 :

{{{
<wps:ProcessOutputs>
   <wps:Output>
      <ows:Identifier>wktgeometry</ows:Identifier>
      <ows:Title>the OGC wkt polygon or multipolygon geometry in wkt format</ows:Title>
      <wps:Data>
         <wps:ComplexData mimeType="text/plain" encoding="base64">
....
....
....
         </wps:ComplexData>
      </wps:Data>
   </wps:Output>
</wps:ProcessOutputs>
}}}

In tal modo il payload puo' essere di qualsiasi tipo: plain text, binario, xml ...
In definitiva al richiesta completata la risposta allo staro sara' del tipo:

{{{
<wps:ExecuteResponse service="WPS" version="1.0.0" xml:lang="en" xsi:schemaLocation="http://www.opengis.net/wps/1.0.0 http://schemas.opengis.net/wps/1.0.0/wpsExecute_response.xsd" serviceInstance="http://localhost:8084/3draster_deegree-wps//services?service=WPS&request=GetCapabilities&version=1.0.0" statusLocation="http://localhost:8084/3draster_deegree-wps//services?service=WPS&version=1.0.0&request=GetResponseDocument&identifier=147824686d4">
	<wps:Process wps:processVersion="1.0.0">
		<ows:Identifier>ComputeFloodPolygon</ows:Identifier>
		<ows:Title>Computing Server Processlet wrapper.</ows:Title>
		<ows:Abstract>The Computing Server Processlet wrapper.</ows:Abstract>
	</wps:Process>
	<wps:Status creationTime="2014-07-29T13:36:28.207Z">
		<wps:ProcessSucceeded>
			Process execution finished@2014-07-29T13:36:28.207Z
		</wps:ProcessSucceeded>
	</wps:Status>
	<wps:ProcessOutputs>
		<wps:Output>
			<ows:Identifier>wktgeometry</ows:Identifier>
			<ows:Title>the OGC wkt polygon or multipolygon geometry in wkt format</ows:Title>
		<wps:Data>
			<wps:ComplexData mimeType="text/plain" encoding="base64">
			....
			....
			</wps:ComplexData>
		</wps:Data>
		</wps:Output>
	</wps:ProcessOutputs>
</wps:ExecuteResponse>
}}}

- richiesta di output per richiesta asincrona completata: 

A richiesta completata e' anche possibile ottenere il payload della risposta nel formato nativo (ossia, binario, xml, text ... ) e non encodatio bas64 come nel caso precedenete. Questo si puo' ottenere con {{{&request=GetOutput}}} e spcificando l'id della richiesta ad esempio:

{{{
http://localhost:8084/3draster_deegree-wps//services?service=WPS&version=1.0.0&request=GetOutput&identifier=147824686cf
}}}


che fornirebbe, nel caso della sopravista richiesta :
{{{ http://localhost:8084/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=ComputeFloodPolygon&&srid=EPSG:3003&DataInputs=x=1633872.5;y=4765744.5;h=11;source=toscana3drf_32m;dateTime=2012,9,20,0,0,0;format=json;zmin=-10000&storeExecuteResponse=true&status=true }}}

la seguente risposta in formato json:

{{{
{"geom": "MULTIPOLYGON (((1554032.5 4887504.5 0,1554288.5 4887216.5 0,1554768.5 4887056.5 0,1554832.5 4886800.5 0,1555184.5 4886640.5 0,1555408.5 4886320.5 0,1555792.5
 ...
 ...
4678480.5 0,1736848.5 4678352.5 0,1736880.5 4678480.5 0,1737136.5 4678480.5 0,1737392.5 4678224.5 0,1737456.5 4678320.5 0,1737616.5 4678160.5 0)))"}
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
