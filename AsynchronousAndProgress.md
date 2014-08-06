[[TOC]]

== Richieste !ComputingServer/Deegree WPS ==

Le richieste al !ComputingServer/Deegree WPS possono essere :

* sincrone: la risposta HTTP contiene la risposta alla richiesta WPS;
* asincrone: la risposta HTTP contiene un identificativo per il reperimento della risposta effettiva alla richiesta WPS; la risposta effettiva e' disponibile quando il calcolo viene notificato come completato. E' necessario quindi effettuare un polling da parte del richiedente sullo stato di esecuzione della richiesta per sapere quando il calcolo e' terminato o se ci sono stati errori.

Per poter identificare una richiesta e distinguerla da altre eventualmente in corso, ad ogni richiesta e' associato un identificativo unico.

== Richieste asincrone secondo OGC WPS e implementazione Deegree WPS ==

Il protocollo OGC WPS stabilisce che la richiesta sia asinrona quando sono vere tutte le seguenti condizioni:

* il parametro HTTP &storeExecuteResponse=true : impone il salvataggio della risposta resa persistente nella cartella tmp di tomcat per futuri riutilizzi;
* il parametro HTTP &status=true : impone che la richiesta abbia uno stato richiedibile a partire da opportuno id restituito dal server;
* non e' richiesta la risposta immediata, ad esempio con il parametro HTTP &RawDataOutput=...

In presenza di richiesta asincrona, il server ritorna un documento XML dove viene specificato l'indirizzo a cui richiedere lo stato di progresso della richiesta.
Il formato esatto dell'indirizzo e di fatto dell'esatto protocollo asincrono non e' specificato dallo standard OGC WPS 1.0.0; nel seguito si descrivera' l'implementazione Deegree su cui poggia ComputingServer.

=== Esempi ===

==== Richiesta asincrona (flood asincrono) ====

{{{
http://localhost:8084/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=ComputeFloodPolygon&DataInputs=x=1633872.5;y=4765744.5;h=11;source=toscana3drf_32m;dateTime=2012,9,20,0,0,0;format=json;zmin=-10000&storeExecuteResponse=true&status=true
}}}

a cui seguira' la risposta:
{{{
<wps:ExecuteResponse service="WPS" version="1.0.0" xml:lang="en" xsi:schemaLocation="http://www.opengis.net/wps/1.0.0 http://schemas.opengis.net/wps/1.0.0
/wpsExecute_response.xsd" serviceInstance="http://localhost:8084/3draster_deegree-wps//services?service=WPS&request=GetCapabilities&version=1.0.0" 
statusLocation="http://localhost:8084/3draster_deegree-wps//services?service=WPS&version=1.0.0&request=GetResponseDocument&identifier=147824686cf">
   <wps:Process wps:processVersion="1.0.0">
      <ows:Identifier>ComputeFloodPolygon</ows:Identifier>
      <ows:Title>!ComputingServer Processlet wrapper.</ows:Title>
      <ows:Abstract>The !ComputingServer Processlet wrapper.</ows:Abstract>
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

==== richiesta di status WPS per richiesta asincrona {{{request=GetResponseDocument}}} ====

Lo stato di progresso della richiesta asincrona puo' essere ottenuto tramite la richiesta:

{{{
http://localhost:8084/3draster_deegree-wps//services?service=WPS&version=1.0.0&request=GetResponseDocument&identifier=147824686cf
}}}

che ritorna un documento del tipo:

{{{
<wps:ExecuteResponse service="WPS" version="1.0.0" xml:lang="en" xsi:schemaLocation="http://www.opengis.net/wps/1.0.0 http://schemas.opengis.net/wps/1.0.0/wpsExecute_response.xsd" serviceInstance="http://localhost:8084/3draster_deegree-wps//services?service=WPS&request=GetCapabilities&version=1.0.0" statusLocation="http://localhost:8084/3draster_deegree-wps//services?service=WPS&version=1.0.0&request=GetResponseDocument&identifier=147824686d0">
   <wps:Process wps:processVersion="1.0.0">
      <ows:Identifier>ComputeFloodPolygon</ows:Identifier>
      <ows:Title>!ComputingServer Processlet wrapper.</ows:Title>
      <ows:Abstract>The !ComputingServer Processlet wrapper.</ows:Abstract>
   </wps:Process>
   <wps:Status creationTime="2014-07-29T13:29:21.871Z">
      <wps:ProcessStarted percentCompleted="0">Tile: ( 0 -2 ) num tiles :15</wps:ProcessStarted>
   </wps:Status>
</wps:ExecuteResponse>
}}}

Oltre al preambolo di descrizione del processo WPS della richiesta e' specificato lo stato nel nodo {{{<wps:Status>}}}
la percentuale, definita dall'esecuzione del processo, e' data dall'attributo : {{{percentCompleted}}}.
Il messaggio di testo associato allo stato e' il testo contenuto  dal nodo : "{{{<wps:ProcessStarted>}}}, in questo esempio: 
{{{
Tile: ( 0 -2 ) num tiles :15
}}}

===== Reperimento dell' output =====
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
In definitiva al richiesta completata la risposta sara' del tipo:

{{{
<wps:ExecuteResponse service="WPS" version="1.0.0" xml:lang="en" xsi:schemaLocation="http://www.opengis.net/wps/1.0.0 http://schemas.opengis.net/wps/1.0.0/wpsExecute_response.xsd" serviceInstance="http://localhost:8084/3draster_deegree-wps//services?service=WPS&request=GetCapabilities&version=1.0.0" statusLocation="http://localhost:8084/3draster_deegree-wps//services?service=WPS&version=1.0.0&request=GetResponseDocument&identifier=147824686d4">
	<wps:Process wps:processVersion="1.0.0">
		<ows:Identifier>ComputeFloodPolygon</ows:Identifier>
		<ows:Title>!ComputingServer Processlet wrapper.</ows:Title>
		<ows:Abstract>The !ComputingServer Processlet wrapper.</ows:Abstract>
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

Per ottenere il paylod della risposta sara' ovviamente necessario decodificarlo con un decoder Base64 che supporti UTF-8 per i testi.

==== Richiesta di output per riferimento per richiesta asincrona completata {{{request=GetOutput}}} ====

Un modo alternativo conforme allo standard WPS per formulare la richiesta e' quello di richiedere la risposta desiderata PER RIFERIMENTO e non in-place e quindi encodata e incapsulata nel documento xml, come visto sopra. Questo si puo' ottenere specificando l'ulteriore parametro: {{responseDocument=NOME-DELL-OUTPUT-DESIDERATO=@asreference=true}}}

Ad esempio, richiesta di flood asincrono con risposta dell'oggetto '''wktgeometry''' ritornato per riferimento:

{{{
http://localhost:8084/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=ComputeFloodPolygon&&srid=EPSG:3003&DataInputs=x=1665872.5;y=4748848.5;h=.1;source=toscana3drf_32m;dateTime=2012,9,20,0,0,0;format=json&&storeExecuteResponse=true&status=true&responseDocument=wktgeometry=@asreference=true
}}}

Il response document ritornato sara' ancora del tipo sopravisto. A richiesta completata Deegree WPS non ritornera' l'intera riposta encodata, ma un ulteriore indirizzo a cui richiedere l'oggetto della risposta:

{{{
...
<wps:ProcessOutputs>
   <wps:Output>
      <ows:Identifier>wktgeometry</ows:Identifier>
      <ows:Title>the OGC wkt polygon or multipolygon geometry in wkt format</ows:Title>
      <wps:Reference href="http://localhost:8084/3draster_deegree-wps//services?service=WPS&version=1.0.0&request=GetOutput&identifier=147aaa6d9e7" mimeType="text/plain"/>
   </wps:Output>
</wps:ProcessOutputs>
...
}}}

dove si indica che l'indirizzo di reperimento dell'output effettivo e' {{{http://localhost:8084/3draster_deegree-wps//services?service=WPS&version=1.0.0&request=GetOutput&identifier=147aaa6d9e7}}}

che consente di ottenere il payload della risposta nel formato nativo (ossia, binario, xml, text ... ) e non encodato base64 come nel caso precedenete. 
Si noti che l'ID associato all'output richiesto NON NECESSARIAMENTE COINCIDE CON QUELLO DELLA RICHIESTA.

Si noti ad esempio:

{{{
http://localhost:8084/3draster_deegree-wps//services?service=WPS&version=1.0.0&request=GetOutput&identifier=147824686bb
}}}

che fornirebbe, nel caso della sopravista richiesta :
{{{ http://localhost:8084/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=ComputeFloodPolygon&&DataInputs=x=1633872.5;y=4765744.5;h=11;source=toscana3drf_32m;dateTime=2012,9,20,0,0,0;format=json;zmin=-10000&storeExecuteResponse=true&status=true }}}

la seguente risposta in formato json:

{{{
{"geom": "MULTIPOLYGON (((1554032.5 4887504.5 0,1554288.5 4887216.5 0,1554768.5 4887056.5 0,1554832.5 4886800.5 0,1555184.5 4886640.5 0,1555408.5 4886320.5 0,1555792.5
 ...
 ...
4678480.5 0,1736848.5 4678352.5 0,1736880.5 4678480.5 0,1737136.5 4678480.5 0,1737392.5 4678224.5 0,1737456.5 4678320.5 0,1737616.5 4678160.5 0)))"}
}}}

== Processo !ComputingServer !TalkWithMgr ==

Normalmente le richieste sincrone ritornano quando il calcolo e' completato ed il richiedente non ha bisogno di identificativo per ottenere lo stato della richiesta.
!ComputingServer associa un identificativo anche alle richieste sincrone. In tal modo e' possibile manipolare le richieste sincrone alla stessa stregua delle richieste asincrone.
Allo scopo di avere una panoramica dello stato di tutte le richieste in corso, siano sincrone o asincrone, ed in generale di monitorare l'attivita' del server, e' stato implementato il processo ''TalkWithMgr''.
Il messaggio effettivo della richiesta del processo e' specificato dal parametro WPS '''msg='''.
In tal modo e' possibile :

* fornire lo stato di progresso, l'identificativo, e i parametri di creazione di tutte le richieste in corso es: {{{&identifier=TalkWithMgr&DataInputs=msg=GetRequestList}}}
* fornire lo stato di progresso e i parametri di creazione di una richiesta in corso a partire dall'identificativo, es: {{{&identifier=TalkWithMgr&DataInputs=msg=GetStatus  101syn}}}
* richiedere l'abort di una richiesta in corso es: {{{identifier=TalkWithMgr&DataInputs=msg=Abort 101syn}}}
* avere informazioni diagnostiche sul !ComputingServer es: {{{&identifier=TalkWithMgr&DataInputs=msg=GetVersionInfo}}}

=== msg=GetRequestList ===
Tale richiesta ritorna la lista di tutte le richieste in corso:

{{{
http://localhost:8084/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=TalkWithMgr&DataInputs=msg=getRequestList&rawdataoutput=XMLOutput
}}}

Ogni richiesta e' contenuta in un nodo XML {{{<Request>}}} dove:
* l'attributo {{{id}}} designa l'identificativo della richiesta secondo le convenzioni definitive sopra pr richieste sincrone e asincrone;
* l'attributo {{{process}}} e' il nome del processo;
* l'attributo {{{lifeSpanInSeconds}}} fornisce la durata corrente di durata di esecuzione della richiesta in secondi;
* gli attributi {{{progressText}}} e {{{progressPerc}}} forniscono rispettivamente il messaggio corrente di progresso e la percentuale stimata rispetto alla durata totale dell'esecuzione della richiesta;
* il sottonodo {{{ProcessInput}}} definisce la lista dei parametri WPS con cui e' stata creata la richiesta;:
Esempio di risposta:

{{{
<RequestList>
	<Request id="147824686d6" process="GeomindComputeFloodPolygon" lifeSpanInSeconds="1" status="eOngoing" progressText="Tile: ( 0 -1 ) num tiles :4" 	progressPerc="0.000000">
		<ProcessInput>x=1633872.5;y=4765744.5;h=11;source=toscana3drf_32m;dateTime=2012,9,20,0,0,0;format=json;zmin=-10000</ProcessInput>
	</Request>
	<Request id="14syn" process="GeomindTalkWithMgr" lifeSpanInSeconds="0" status="eOngoing" progressText="" progressPerc="0.000000">
		<ProcessInput>msg=getRequestList/ProcessInput>
	</Request>
</RequestList>
}}}


=== msg=Abort xxx : abort di richiesta asincrone e sincrone in corso ===

Se ritenuto opportuno e' possibile richiedere l'interruzione dell'esecuzione di una richiesta tramite la richiesta !ComputingServer {{{TalkWithMgr}}}, specificando l'id della richiesta sincrona o asincrona, da interrompere:

{{{
http://localhost:8084/3draster_deegree-wps//services?service=WPS&version=1.0.0&request=execute&identifier=TalkWithMgr&DataInputs=msg=Abort%201477dc85659
}}}

E' responsabilita' di chi scrive il codice di esecuzione della richiesta gestire correttamente tale richiesta di interruzione dell'esecuzione. Questo a livello di codice nativo viene fatto esaminando periodicamente il valore di ritorno di una funzione progress callback associata al thread che esegue tale richiesta. 
Se il codice di esecuzione del processo decide di non gestire tale valore di ritorno ( dove: true significa che l'esecuzione puo' continuare, false altrimenti), l' esecuzione della richiesta risultera' "sorda" a richieste di interruzione.

=== msg=GetStatus xxx : status della richiesta specificata ===
Tale richiesta ritorna lo stato della richiesta specificata:

{{{
http://localhost:8084/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=TalkWithMgr&DataInputs=msg=getRequestList&rawdataoutput=XMLOutput
}}}

Come nella {{{GetRequestList}}}, lo stato della richiesta e' contenuta in un nodo XML {{{<Request>}}} dove:
* l'attributo {{{id}}} designa l'identificativo della richiesta secondo le convenzioni definitive sopra pr richieste sincrone e asincrone;
* l'attributo {{{process}}} e' il nome del processo;
* l'attributo {{{lifeSpanInSeconds}}} fornisce la durata corrente di durata di esecuzione della richiesta in secondi;
* gli attributi {{{progressText}}} e {{{progressPerc}}} forniscono rispettivamente il messaggio corrente di progresso e la percentuale stimata rispetto alla durata totale dell'esecuzione della richiesta;
* il sottonodo {{{ProcessInput}}} definisce la lista dei parametri WPS con cui e' stata creata la richiesta;:
Esempio di risposta:

{{{
<Request id="147824686d6" process="GeomindComputeFloodPolygon" lifeSpanInSeconds="1" status="eOngoing" progressText="Tile: ( 0 -1 ) num tiles :4" 	progressPerc="0.000000">
		<ProcessInput>x=1633872.5;y=4765744.5;h=11;source=toscana3drf_32m;dateTime=2012,9,20,0,0,0;format=json;zmin=-10000</ProcessInput>
</Request>
}}}

=== msg=GetVersionInfo ===
Ritorna un documento xml con la lista delle dll principale caricate e le loro versioni.

Esempio:
{{{
<VersionInfo>
   <Process name="java.exe" version="6.0.260r3"/>
   <Dll name="Processor.dll" version="1.1.0r6"/>
   <Dll name="RasterLib.dll" version="1.1.0r7"/>
   <Dll name="GeoRasterLib.dll" version="1.1.0r7"/>
   <Dll name="ProjectionLib.dll" version="1.1.0r1"/>
</VersionInfo>
}}}

=== Nota sugli indentificatori di richiesta in ComputingServer/Deegree WPS===

Tipicamente nella presente implementazione del !ComputingServer basata su Deegree WPS :
* le richieste sincrone hanno un identificativo del tipo : <numero decimale>syn (es: 11syn , 10236syn, ...), 
* le richieste asicrone hanno un identificativo del tipo  <numero-esadecimale> (es: 1477cbdef7a, 1477cbdabc, ... ). 

Con tale convenzione si puo' a colpo d'occhio capire a partire dall' id se la richiesta e' sincrona oppure no.