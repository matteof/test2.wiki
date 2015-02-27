== Pool di connessioni per il 3d Raster Format ==

Il pool di connessioni consente di aumentare le performance nell'accesso ai dati 3drf, poiche' evita le inefficienze date dalle continue disconnessioni/riconnessioni.

Il comporatmento del pool e' governato dalle seguenti variabili di ambiente (pertanto la configurazione avviene tramite il file config.xml):

 * CS_DBMAPCONN_POOL_SIZE : dimensione totale del pool di connessioni
 * CS_DBMAPCONN_AVOID_STARVATION :  se disabilitato, la richiesta di nuove connessioni e' bloccante, ossia finche' non sono disponibili connessioni del pool, il richiedente resta in attesa. Se abilitato (!=0) quando le connessioni nel pool sono tutte impegnate, le nuova connessioni richieste non fanno parte del pool (ossia sono "usa-e-getta"), e quindi al momento della restituzione, vengono distrutte. In tutti i casi, il numero di connessioni facenti parte del pool e' costante.
 
Si noti che il vecchio modo di funzionamento, in cui tutte le connessioni nascenavano e morivano ad ogni richieasta al ComputingServer puo' essere recuperato con i seguenti parametri:

 * CS_DBMAPCONN_POOL_SIZE=0
 * CS_DBMAPCONN_AVOID_STARVATION=1

ossi il pool non dispone di alcuna connessione pool-abile, ma tutte le connessioni sono di tipo "usa-e-getta".

