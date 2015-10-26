## Pool di connessioni per il 3d Raster Format
(XXX macro: "TOC")

Il pool di connessioni consente di aumentare le performance nell'accesso ai dati 3drf, poiche' evita le inefficienze date dalle continue disconnessioni/riconnessioni.

Il comporatmento del pool e' governato dalle seguenti variabili di ambiente (pertanto la configurazione avviene tramite il file config.xml):

* CS_DBMAPCONN_POOL_SIZE : dimensione totale del pool di connessioni. All' inizio vengono creati tanti slot di connessioni "libere" (ossa non connesse ad alcun database ) quanto vale CS_DBMAPCONN_POOL_SIZE. Gli slot di connessione disponibili piu' vecchi sono riutilizzabili, nel senso che se viene richiesta una connessione ad un certo db, ma non esistono connessioni disponibili a tale db, viene presa la prima connessione disponibile (la piu' vecchia disponibile in quel momento), eventualmente sconnessa (se gia' connessa) e connessa secondo i parametri del db richiesto.
* CS_DBMAPCONN_AVOID_STARVATION :  se disabilitato, la richiesta di nuove connessioni e' bloccante, ossia finche' non sono disponibili connessioni del pool, il richiedente resta in attesa. Se abilitato (!=0) quando le connessioni nel pool sono tutte impegnate, le nuova connessioni richieste non fanno parte del pool (ossia sono "usa-e-getta"), e quindi al momento della restituzione, vengono distrutte. In tutti i casi, il numero di connessioni facenti parte del pool e' costante.
 
Si noti che il vecchio modo di funzionamento, in cui tutte le connessioni nascenavano e morivano ad ogni richieasta al [[ComputingServer]] puo' essere recuperato con i seguenti parametri:

* CS_DBMAPCONN_POOL_SIZE=0
* CS_DBMAPCONN_AVOID_STARVATION=1

ossia il pool non dispone di alcuna connessione pool-abile, ma tutte le connessioni sono di tipo "usa-e-getta".

### Comportamento in caso di perdita di connessione
Puo' accadere che avvenga la perdita di connessione al database, per riavvio del database, caduta della rete o altro.
In tal caso caso gli oggetti connessione nel pool non risultano piu' utilizzabili.
La validita' della connessione viene testata nei segunti casi:

* si genera un errore durante una query al Db (l'errore puo' essere di varia natura, ad esempio query SQL non corrette etc...);
* e' stato superato il [[ReconnectTimeout]] (per default 30 minuti), ossia la connessione non e' stata impiegata da un tempo maggiore di [[ReconnectTimeout]] (in secondi).

Se il test di connessione fallisce la connessione risulat non piu' valida, viene marcata come riciclabile e diviene libera, in attesa di essere re-inizializzata, possibilmente verso altri Databases.

### Comandi per il controllo del pool

Sono stati aggiunti i seguenti comandi di amministrazione (Identifier=Administrate) per il controllo del pool:

* msg=SendCommandTodrv cmd=describe drv=3drf : ritorna lo stato del pool.
Vengono ritornate le  descrizioni delle connesioni libere ed impegnate nel pool e il loro stato ( "connected", "nonConnected", "lostConnection" ), e il tempo passato in secondi, dell'ultima connesione.

Esempio:

http://www.geoflyer.it/stoc3/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=Administrate&DataInputs=msg=SendCmdToDriver%20cmd=Describe%20drv=3drf&rawdataoutput=XMLOutput


    <Response>
      <Connections cumulateConnectionCount="6" currentConnectionCount="6"/>
      <Pool>
        <Connection host="" name="" port="0" username="" password="" type="postgres" status="notConnected" lastConnectionTimeSec="0"/>
        <Connection host="" name="" port="0" username="" password="" type="postgres" status="notConnected" lastConnectionTimeSec="0"/>
        <Connection host="" name="" port="0" username="" password="" type="postgres" status="notConnected" lastConnectionTimeSec="0"/>
        <Connection host="" name="" port="0" username="" password="" type="postgres" status="notConnected" lastConnectionTimeSec="0"/>
        <Connection host="" name="" port="0" username="" password="" type="postgres" status="notConnected" lastConnectionTimeSec="0"/>
        <Connection host="" name="" port="0" username="" password="" type="postgres" status="notConnected" lastConnectionTimeSec="0"/>
        <Connection host="" name="" port="0" username="" password="" type="postgres" status="notConnected" lastConnectionTimeSec="0"/>
        <Connection host="" name="" port="0" username="" password="" type="postgres" status="notConnected" lastConnectionTimeSec="0"/>
        <Connection host="" name="" port="0" username="" password="" type="postgres" status="notConnected" lastConnectionTimeSec="0"/>
        <Connection host="" name="" port="0" username="" password="" type="postgres" status="notConnected" lastConnectionTimeSec="0"/>
        <Connection host="" name="" port="0" username="" password="" type="postgres" status="notConnected" lastConnectionTimeSec="0"/>
        <Connection host="" name="" port="0" username="" password="" type="postgres" status="notConnected" lastConnectionTimeSec="0"/>
        <Connection host="" name="" port="0" username="" password="" type="postgres" status="notConnected" lastConnectionTimeSec="0"/>
        <Connection host="" name="" port="0" username="" password="" type="postgres" status="notConnected" lastConnectionTimeSec="0"/>
        <Connection host="192.168.211.38" name="ORCL" port="1521" username="DEVEL" password="password" type="oracle" status="connected" lastConnectionTimeSec="3276"/>
        <Connection host="192.168.211.38" name="ORCL" port="1521" username="DEVEL" password="password" type="oracle" status="connected" lastConnectionTimeSec="3278"/>
        <Connection host="192.168.211.38" name="ORCL" port="1521" username="DEVEL" password="password" type="oracle" status="connected" lastConnectionTimeSec="3278"/>
        <Connection host="192.168.211.38" name="ORCL" port="1521" username="DEVEL" password="password" type="oracle" status="connected" lastConnectionTimeSec="3278"/>
        <Connection host="192.168.211.38" name="Raster_Format" port="5432" username="postgres" password="password" type="postgres" status="connected" lastConnectionTimeSec="435" inUse="1"/>
        <Connection host="192.168.211.38" name="Raster_Format_Slow" port="5432" username="postgres" password="password" type="postgres" status="connected" lastConnectionTimeSec="436" inUse="1"/>
      </Pool>
    </Response>

* msg=SendCommandTodrv cmd=reset drv=3drf : distrugge tutte le connessioni esistenti e rende libere per nuove connessioni. Il comando attende finche' tutte le connessioni del pool sono state restituite , a quel punto le distrugge tutte. Durante il ciclo di attesa il comando e' interrompibile.
