# Editing Parallelo
(XXX macro: "TOC")
## Scopo
Lo scopo è mettere a disposizione una modalità di funzionamento dell'editing dei raster (in particolare di tipo 3drf e gbr) tale per cui sia possibile editare lo stesso raster simultaneamente da parte di più *editors*.
Tale funzionalità sarà resa disponibile tramite:
* un lato server (basato su servizi WPS del ComputingServer) che gestisce le azioni di editing da parte di vari utenti;
* applicazioni client web che vengono adoperate dagli utenti per effettuare le azioni di editing.
Questo comporta la modifica delle librerie C++ che compongono il ComputingServer e l'aggiunta di nuovi componenti preposti alla gestione degli editing.
Inoltre è ragionevole disporre di un modo di lavoro/accesso alle librerie tale per cui il vecchio funzionamento *non regolamentato* continui a funzionare senza complicazioni per applicazioni desktop single user quali il GeoWerks che impiegano il ComputingServer. 

## Concetti e principi fondamentali
Con riferimento all'editing **correntemente** implementato su formato storicizzato 3drf, si ribadisce che :
* sono presenti varie versioni del raster e ad esse è associata una data;
* l'editing resta limitato alla **versione corrente** ossia alla versione più recente della data più recente: non deve essere possibile modificare versioni più vecchie della data corrente del raster.
Questi punti verranno estesi/modificati come segue:
* sono presenti varie versioni del raster e ad esse è associata una data, essenzialmente un timestamp fornito dal server (da ora in poi: **version timestamp**);
* ad una o più versioni viene associata una **historical date**, essenzialmente una label temporale o data di valore descrittivo;
* l'editing resta limitato alla **versione corrente** ossia alla versione più recente della historical date più recente: non deve essere possibile modificare/aggiungere versioni più vecchie della data corrente del raster; inoltre non deve essere possibile aggiungere historical dates più antiche della più recente historical date (ossia la corrente historical date): le *historical dates'' sono monotone con i ''version timestamps*.

### Utenti
Esistono tre tipi di utenti:
* **Navigator*': possono accedere in sola lettura al raster ad un sottoinsieme dei dati esistenti (non sono accessibili i dati alla '*data corrente** di editing, per motivi che verranno spiegati nel seguito);
* **Editor**: possono accedere ed editare la versione corrente del raster;
* **Superuser**: stabilisce la versione corrente, ma non può creare una nuova data di editing finché è ancora in corso qualche editing.

### Sessioni di editing
La sessione di editing da parte di un editor deve essere identicabile e opportunamente registrata all'atto della sua apertura e chiusura in una opportuna tabella. Alla creazione  e alla chiusura della sessione vengono associate i rispettivi timestamp in modo da poter conoscere le tempistiche di editing da parte dell'editor di quella sessione.
Quando una sessione di edit viene **chiusa** esse può essere:
    * **Committata** e le modifiche vengono rese effettive alla data corrente: i suoi dati cessano di avere esistenza autonoma e vanno a sovrascrivere i dati del raster alla data corrente; 
    * **Annullata** in tal caso tutte le modifiche vengono perse; 
Lo stesso editor non può avere ad un certo momento più di una sessione di editing aperta: l'API di richiesta in tal caso deve fallire.
Sotto opportune condizioni che saranno discusse in seguito, le sessioni di editing committate possono essere **revertate** ossia: viene effettuata la copia dai dati della data *pubblicata* immediatamente precedente alla data corrente sulla regione coinvolta dalla sessione di editing in questione; se nella sessione è stato effettuato un upgrade di risoluzione, questo resta anche se i dati effettivi vengono revertati.


### Dominio
L'editing da parte degli editors avviene su rettangoli geografici *disgiunti* (da ora in poi **Domini**), con una certa soglia espressa in un unità metriche; questa soglia verrà clampata internamente alla griglia in pixel; non deve essere richiesto al Superuser di conoscere i dettagli del raster in termini di pixel e livelli di piramidi. 
Operativamente, l'editor deve richiedere di poter lavorare su un certo rettangolo, ossia il Dominio della sua sessione di editing e tale richiesta può fallire se ci sono altre sessioni di editing su Domini in quel momento attivi anche parzialmente sovrapposti. 
La creazione di una sessione diediting da parte di un editor su un certo dominio è **registrato*' su una opportuna tabella degli '*Editing** in corso.
Siccome per quanto sopradetto, un editor non ha più di una sessione aperta, non può avere a disposizione per modifica più di un dominio per volta.
Quando l'editor lavora su un dominio, ha la possibilità di scrivere e leggere il raster sotto edit SOLO sui/dai dati in quel dominio.
Quando la sessione di editing è chiusa, è possibile attivare altre sessioni di editing parzialmente sovrapposte al dominio di questa al fine di effettuarvi azioni di modifica/ritocco.

#### Revert di sessioni e Domini
Le sessioni di editing possono essere **revertate** a condizione che il dominio di tale sessione non si sovrapponga ai domini di altre sessioni di editing alla *versione corrente*, questo allo scopo di non perdere le modifiche di altre sessioni con domini parzialmente sovrapposti alla sessione da revertare.

### Versioni pubblicate
Durante le operazioni di editing il raster sotto lavorazione resta disponibile per le operazioni in lettura dai Navigators, ma gli editing eventualmente in corso NON DEVONO ESSERE VISIBILI.
A tal fine si introduce il concetto di **Pubblicazione*' di una versione, ossia particolare attributo assegnato ad una certa versione in modo che sia accessibile dai Navigators per le operazioni di lettura; in tal modo i Navigators potranno visualizzare solo le versioni del raster di qualità giudicata pubblicabile (e che non contengono la data corrente di modifica su cui può essere in corso l'editing) in modo da evitare effetti di inconsistenze/discontinuità nel raster visualizzato; per ogni raster è quindi disponibile una '*Lista di versioni pubblicate**. Il Superuser ha la possibilità di modificare lo stato di pubblicazione delle versioni.

[[attachments/ParallelEditing/Dates.png]]

In definitiva le versioni esistenti di una certa historical date raster si possono dividere nelle seguenti categorie:

    * **versioni pubblicate**: sono le versioni esistenti da cui i Navigators possono attingere (quindi non contengono l'eventuale data corrente sotto editing);
    * **versioni non pubblicate*': sono le verioni non pubblicate e tra queste vi è l'unica '*versione corrente** di scrittura: è posteriore alla più recente delle versioni pubblicate e non è visibile ai Navigators.
Per gli editor deve essere possibile navigare anche i dati delle versioni non pubblicate (compresa la versione corrente di modifica ), mentre i Navigators come già detto possono navigare solo le versioni pubblicate.

## Aspetti di dettaglio implementativo
Le suddette funzionalità dovrebbero venire incluse in un componente/libreria che chiameremo convenzionalmente MultiEditLib.
La libreria MultiEditLib dovrà mettere a disposizione delle API di creazione delle sessioni di editing e chiusura. Queste saranno disponibile solo per i formati 3drf e GBR.
Nel caso del formato su file GBR mancheranno le funzioni legate alla storicizzazione e si ricorrerà a database (quali SQLlite) per la gestione delle operazioni di editing parallelo.

[[attachments/ParallelEditing/ParallelElaboration.png]]

### Operazioni di creazione, commit e annullameno delle sessioni
La creazione di una sessione di editing avviene tramite:

* **creazione di un raster temporaneo** grande quanto il raster originale;
* **copia** della parte di dati sul dominio dal raster originale al raster temporaneo.

La chiusura per Commit della sessione di editing consiste nel ricopiare i dati dal raster temporaneo sul dato corrente.
Al fine di diminuire i tempi di locking si può pensare di:
   * ricopiare i dati delle tile contenute dal dominio, opportunamente flaggate sul database (in modo che in questo momento non siano ancora visibili, poiché questa può essere una operazione lunga); 
   * lockare il raster;
   * flaggare correttamente le nuove tiles a sostituire le vecchie che verranno segnate come da eliminare;
   * unlockare il raster;
   * il timestamp del commit viene segnato come tiestamp della chiusura della sessione.
   * procedere alla distruzione delle vecchie tiles, flaggate a tale scopo.
In tal modo il tempo del lock consiste nel tempo di update di un attributo dei record della tabella, che ci si può aspettare molto breve.
In caso di annullamento il raster temporaneo viene distrutto, la sessione viene segnata come annullata e il timestamp di annullamento è il timestamp di chiusura della sessione.

La libreria MultiEditLib dovrà essere responsabile della creazione dei Raster temporanei per l'editing e copia da questi sul Raster sotto edit all'atto del Commit.
Al fine di evitare di scrivere su parti fuori dal Dominio di editing del raster temporaneo, che causarebbe l'inutile modifica/creazione di tiles che non verrano scritte al Commit, le librerie [[GeoRasterLib]]/RasterEdit dovranno supportare il concetto di **Rectangle Of Interest** (ROI), al fine di poter manipolare i raster temporanei solo nella regione del loro dominio e non al di fuori di essa. 
In una prima versione questa ottimizzazione non è necessaria, poichè come accennato l'azione di Commit effettua la copia SOLO della parte del raster temporaneo sul raster destinazione contenuta nel Dominio.

### Expire time delle sessioni
Se una sessione risulta non operativa (nessuna visualizzazione e nessun editing) per un tempo eccessivo, possibilmente perché il client è crashato o l'applicazione client è stata spenta con la sessione ancora attiva), il server giudica la sessione *persa* ed effettua il suo annullamento.
Pertanto il server interpreta le azioni (editing/visualizzazione) da parte del client come l' intenzione di continuare a modificare il Dominio e se nessuna azione viene effettuata entro un certo expire time, la sessione di editing viene chiusa e annullata da parte del server.

### Refresh dei dati

Deve essere fornita ai client WEB, una API per sapere la versione pubblicate più recente su una certa zona, in modo da avere la possibilità di sapere se i dati in cache su quella zona siano obsoleti e quindi effettuare un refresh.

 
### Effetti sulla SetDate
Poichà si separa il concetto di historical date da version timestamp, ha senso estendere il funzionamento dell'API SetDate.
Una possibile estensione è la seguente:
* **SetDate(historical date)**: crea una nuova historical date;
* **SetDate(NULL)**: crea una nuova version della historical date più recente.
Gli editing vanno quindi a modificare la version corrente (la più recente), della historical date corrente (la più recente).

## API WPS 

### Parametro **dateTime**

* Per default dateTime indica una **historical date*'; per indicare una '*version date**, laddove necessario, si appende il tag: "(version)"; esempio:


    dateTime=1990,01,01,0,0,0


 indica la versione *published* più recente immediatamente precedente alla dateTime version associata alla data storica indicata;


    dateTime=1990,01,01,0,0,0(administrate)

 indica una data storica non necessiaramente published;

* Per default la data è di tipo **published**; ossia sono inaccessibili le date con status *unpublished''. Per accedere alle versioni ''unpublished* si deve appendere il tag "(administrate)";


    dateTime=2015,09,02,0,0,0(version)(administrate)

 indica una data di tipo version non necessiaramente published.


### MultiEditCreateSession

#### parametri
* **source** : identificativo/url del raster da editare;
* **userId** : identificativo dell' utente editor;
* **bbox**: bounding box geografico da editare;

La funzione crea una nuova sessione di editing sul raster indicato da **source*', associata all'utente '*userId** coinvolgente la regione definita dal parametro 
**bbox**.
Se è in corso qualche editing il cui bounding box coinvolga anche parzialmente il bounding box richiesto, la creazione fallisce. In particolare si richiede che i bounding box, approssimati per eccesso alle tiles non si intersechino: questo garantisce che eventuali azioni RVR non interferiscano fra di loro.
Inoltre si richiede che un utente editor non può avere piu' di una sessione di editing per un certo raster.
Se la funzione ha successo vengono ritornati :
* l' identificativo della sessione di edit;
* l' url del raster temporaneo di edit da utlizzare nelle successive operazioni di editing;
* il dominio effettivo di edit (che corrisponde al clamp per eccesso sulla griglia in pixel del bounding box geografico richiesto).

Esempio:

    http://localhost:8084/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=MultiEditCreateSession&DataInputs=source=nuovo;userId=editor_1;bbox=1000000,9998900,1000320,10000000&RawDataOutput=XMLOutput



    <Session user_id="editor_1" session_id="153" work_raster_url="D:/DEVEL/ComputingServer/cache/6196_32013511_multiedit.rvr" raster_url="postgres/password@PG:192.168.211.101:5432/Raster_Format?pkId=75" status="1" start_time="" mod_time="">
    <Boundingbox xmin="1000000.000000" xmax="1000320.000000" ymin="9998912.000000" ymax="10000000.000000"/>
    <Log/>
    </Session>

### MultiEditTerminateSession

#### parametri

* **source** : identificativo /url del raster sotto edit;
* **result** : stato di terminazione: *commit'' o ''cancel*;
* **log** :  : messaggio umanamente leggibile descrittivo della terminazione sessione;
* **sessionId** : identificativo della sessione di edit.

La funzione termina una sessione di editing aperta sul raster indicato da **source**.
L'esito può essere :
* **commit** : le modifiche sul raster temporaneo vengono copiate sul raster originario sotto editing; se necessario vengono effettuate promozioni RVR locali sul raster destinazione in modo da replicare la struttura RVR (ossia promozioni di risoluzione locali effettuate durante l'editing) del raster temporaneo sul destinazione nella regione del dominio; effettuate queste azioni, il raster temporaneo viene distrutto;
* **cancel** : le modifiche vengono scartate; il raster temporaneo viene distrutto;
La funzione fallisce se la sessione risulta essere già stata chiusa.

### MultiEditRevertSession

#### parametri
* **source** : identificativo/url del raster sotto edit;
* **userId** : identificativo dell' utente editor;
* **sessionId** : id della sessione di edit;
* **log** : messaggio umanamente leggibile descrittivo della terminazione sessione;

La funzione rimuove le modifiche di una sessione di editing chiusa, copiando la regione di edit dalla versione precedente del raster ed eventualmente ripristinando il corretto livello RVR  più risolto sul raster (ripristinando il valore hires_level sulla tabella RASTER_TABLE) e sul dominio (eliminando cioè le tiles promosse che erano state aggiunte).
La funzione fallisce se :
* Se non esiste una versione precedente;
* Se la sessione non era stata commtitata;
* Se ci sono sessioni afferenti alla stessa versione, ancora aperte o già commitatte, coinvolte dalla regione di edit;

### MultiEditSetDateTime e funzione SetDateTime

Nota: La funzione [[SetDateTime]] assume il nuovo comportamento definito da [[MultiEditSetDateTime]]  se la dll [[MultiEditAlgos]] e' presente.

#### parametri

* **source** : identificativo/url del raster sotto edit;
* **dateTime** : data storica da aggiungere come nuova data di scrittura;

```comment
Undocumented : 
* **command** : sottocomando : 
    * **add** (default) una nuova data (storica o di versione) viene aggiunta; la nuova versione aggiunta ha lo stato *unpublished*
    * **publish** rende pubblica una versione esistente; può essere indicata o come la più recente versione della data storica desiderata oppure esplicitamente come la versione più recente o contemporanea della versione indicata;
    * **unpublish** rende non pubblicata una versione esistente; può essere indicata o come la più recente versione della data storica desiderata oppure esplicitamente come la versione più recente o contemporanea della versione indicata;
```

La funzione aggiunge una nuova data storica **dateTime*' al raster indicato da '*source** e la relativa versione risulta non pubblicata (per la pubblicazione vedi sotto la documentazione di MultiEditSetState).
La funzione fallisce se ci sono sessioni di editing ancora aperte. 

### MultiEditSetState

#### parametri

* **source** : identificativo/url del raster sotto edit;
* **dateTime** : data versione di cui si vuole cambiare lo stato:
* **state** : stato da assegnare alla versione : 
    * **publish** rende pubblica una versione esistente; 
    * **unpublish** rende non pubblicata una versione esistente;

La pubblicazione di una versione che sia la piu' recente fallisce. Se si vuole che il contenuto della versione corrente (ossia la piu' recente) sia pubblico, e' necessario creare una versione successiva (eventualmente ad una nuova data storica).
In tal modo non risulta mai possibile che un navigator possa accedere all'ultima versione, che e' quella sotto edit. E' anche vero che un raster che abbia una sola versione (quindi non pubblicata), sara' automaticamente inaccessibile al navigator.

### MultiEditTouchSession

#### parametri

* **source** : identificativo/url del raster sotto edit;
* **sessionId** : identificativo della sessione di edit;

La funzione mantiene aperta la sessione di edit **sessionId*' del raster indicato da '*source**.
La funzione fallisce se la  sessione è già  stata chiusa (committata o annullata).

### MultiEditListSessions

#### parametri

* **source** : identificativo/url del raster sotto edit;
* **userId** : (opzionale) identificativo dell' utente di cui si vogliono trovare le sessioni;
* **bbox** : (opzionale) estensione geografica di cui si vogliono trovare le sessioni che la interessano;
* **options**: (opzionale) possibili valori:
    * *openSessions* : mostra solo le sessioni aperte;
    * *currentVersion* : mostra solo le sessioni afferenti ala versione corrente.

### Aggiornamento: GetDateTimes
Mostra per il rastersource storicizzato selezionato la lista  delle date storiche disponibili.

#### parametri

* **source** : identificativo/url del raster di cui si vogliono conoscere le date storiche e di versione esistenti;
* **groupBy** : per default (*groupBy=historical'') viene ritornato un documento XML contenente la lista delle date storiche, con ciascuna data storica avente come sottonodi le date di versione; se ''groupBy=version*, viene ritornata la lista delle date di versione e per ogni versione è indicata la data storica di appartenenza.
* **token** :  per default vengono mostrate solo le date di versione pubblicate, mentre la lista completa delle date di versione (pubblicate e non) è ottenibile con *token=(administrate)*;

#### Esempi

Richiesta fatta da un **Administrator**, con raggruppamento per date storiche:


    http://192.168.150.145:8998/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=GetDateTimes&DataInputs=source=nuovo;token=(administrate)&RawDataOutput=XMLOutput



    <[[DateTimes]] layer="nuovo">
    	<[[DateTime]] year="2012" month="8" day="7" hour="0" minute="0" second="0" historical="1" tilesExist="true" currentWriteDate="false">
    		<[[VersionDateTime]] year="2015" month="8" day="7" hour="13" minute="42" second="39" state="1" tilesExist="true" currentWriteDate="false"/>
    	</DateTime>
    	<[[DateTime]] year="2015" month="8" day="28" hour="0" minute="0" second="0" historical="1" tilesExist="true" currentWriteDate="false">
    		<[[VersionDateTime]] year="2015" month="8" day="28" hour="10" minute="50" second="43" state="0" tilesExist="true" currentWriteDate="false"/>
    	</DateTime>
    	<[[DateTime]] year="2015" month="9" day="24" hour="0" minute="0" second="0" historical="1" tilesExist="true" currentWriteDate="false">
    		<[[VersionDateTime]] year="2015" month="9" day="3" hour="8" minute="31" second="18" state="1" tilesExist="true" currentWriteDate="false"/>
    	</DateTime>
    	<[[DateTime]] year="2020" month="9" day="24" hour="0" minute="0" second="0" historical="1" tilesExist="true" currentWriteDate="false">
    		<[[VersionDateTime]] year="2015" month="9" day="3" hour="8" minute="45" second="23" state="0" tilesExist="true" currentWriteDate="false"/>
    	</DateTime>
    	<[[DateTime]] year="2025" month="9" day="24" hour="0" minute="0" second="0" historical="1" tilesExist="true" currentWriteDate="false">
    		<[[VersionDateTime]] year="2015" month="9" day="3" hour="8" minute="46" second="42" state="1" tilesExist="true" currentWriteDate="false"/>
    	</DateTime>
    	<[[DateTime]] year="2030" month="9" day="24" hour="0" minute="0" second="0" historical="1" tilesExist="true" currentWriteDate="true">
    		<[[VersionDateTime]] year="2015" month="9" day="3" hour="13" minute="27" second="16" state="0" tilesExist="true" currentWriteDate="true"/>
    	</DateTime>
    </DateTimes>
    



mentre la richiesta fatta da un **Navigator*' (ossia senza '''token=(administrate)'''), avrebbe ritornato la lista '*senza** i nodi di versione aventi `state="0"`, ossia non pubblicati:


    http://192.168.150.145:8998/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=GetDateTimes&DataInputs=source=nuovo;token=(administrate)&RawDataOutput=XMLOutput


 avrebbe dato:

    <[[DateTimes]] layer="nuovo">
    	<[[DateTime]] year="2012" month="8" day="7" hour="0" minute="0" second="0" historical="1" tilesExist="true" currentWriteDate="false">
    		<[[VersionDateTime]] year="2015" month="8" day="7" hour="13" minute="42" second="39" state="1" tilesExist="true" currentWriteDate="false"/>
    	</DateTime>
    	
    	<[[DateTime]] year="2015" month="9" day="24" hour="0" minute="0" second="0" historical="1" tilesExist="true" currentWriteDate="false">
    		<[[VersionDateTime]] year="2015" month="9" day="3" hour="8" minute="31" second="18" state="1" tilesExist="true" currentWriteDate="false"/>
    	</DateTime>
    	
    	<[[DateTime]] year="2025" month="9" day="24" hour="0" minute="0" second="0" historical="1" tilesExist="true" currentWriteDate="false">
    		<[[VersionDateTime]] year="2015" month="9" day="3" hour="8" minute="46" second="42" state="1" tilesExist="true" currentWriteDate="false"/>
    	</DateTime>
    </DateTimes>


Richiesta aggregata per versione (*groupBy=version*) e non per data storica:
 

    http://192.168.150.145:8998/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=GetDateTimes&DataInputs=source=nuovo;token=(administrate);groupBy=version&RawDataOutput=XMLOutput


che ritorna:

    <[[DateTimes]] layer="nuovo">
    	<[[DateTime]] year="2015" month="8" day="7" hour="13" minute="42" second="39" state="1" tilesExist="true" currentWriteDate="false">
    		<[[HistoricalDateTime]] year="2012" month="8" day="7" hour="0" minute="0" second="0" historical="1"/>
    	</DateTime>
    	<[[DateTime]] year="2015" month="8" day="28" hour="10" minute="50" second="43" state="0" tilesExist="true" currentWriteDate="false">
    		<[[HistoricalDateTime]] year="2015" month="8" day="28" hour="0" minute="0" second="0" historical="1"/>
    	</DateTime>
    	<[[DateTime]] year="2015" month="9" day="3" hour="8" minute="31" second="18" state="1" tilesExist="true" currentWriteDate="false">
    		<[[HistoricalDateTime]] year="2015" month="9" day="24" hour="0" minute="0" second="0" historical="1"/>
    	</DateTime>
    	<[[DateTime]] year="2015" month="9" day="3" hour="8" minute="45" second="23" state="0" tilesExist="true" currentWriteDate="false">
    		<[[HistoricalDateTime]] year="2020" month="9" day="24" hour="0" minute="0" second="0" historical="1"/>
    	</DateTime>
    	<[[DateTime]] year="2015" month="9" day="3" hour="8" minute="46" second="42" state="1" tilesExist="true" currentWriteDate="false">
    		<[[HistoricalDateTime]] year="2025" month="9" day="24" hour="0" minute="0" second="0" historical="1"/>
    	</DateTime>
    	<[[DateTime]] year="2015" month="9" day="3" hour="13" minute="27" second="16" state="0" tilesExist="true" currentWriteDate="true">
    		<[[HistoricalDateTime]] year="2030" month="9" day="24" hour="0" minute="0" second="0" historical="1"/>
    	</DateTime>
    </DateTimes>


## Appendice : Script di migrazione da versioni precedenti del database 3drf Raster_Format
### Tabella RASTER_VERSION

    -- Table: raster_versions
    
    -- DROP TABLE raster_versions;
    
    CREATE TABLE raster_versions
    (
      version_date timestamp with time zone NOT NULL DEFAULT date_trunc('seconds'::text, now()),
      historical_date timestamp with time zone,
      state integer DEFAULT 0, -- state=0 :unpublished...
      notes character varying,
      raster_fk integer NOT NULL,
      pk_id serial NOT NULL,
      hires_level integer,
      CONSTRAINT raster_versions_pkey PRIMARY KEY (pk_id),
      CONSTRAINT raster_versions_raster_fk_fkey FOREIGN KEY (raster_fk)
          REFERENCES raster_table (pk_id) MATCH SIMPLE
          ON UPDATE CASCADE ON DELETE CASCADE,
      CONSTRAINT raster_versions_version_raster_fk_key UNIQUE (version_date, raster_fk)
    )
    WITH (
      OIDS=FALSE
    );
    ALTER TABLE raster_versions
      OWNER TO postgres;
    COMMENT ON COLUMN raster_versions.state IS 'state=0 :unpublished
    state=1 :published';
    
    
    -- Index: raster_versions_historical_date_idx
    
    -- DROP INDEX raster_versions_historical_date_idx;
    
    CREATE INDEX raster_versions_historical_date_idx
      ON raster_versions
      USING btree
      (historical_date);
    
    -- Index: raster_versions_version_raster_fk_idx
    
    -- DROP INDEX raster_versions_version_raster_fk_idx;
    
    CREATE INDEX raster_versions_version_raster_fk_idx
      ON raster_versions
      USING btree
      (version_date, raster_fk);
    
    -- populate the raster_version table from pre-existing table
    
    insert into raster_versions  select
      d.dd as  version ,
      d.dd as  historical_date, 1 state, ''  notes, d.r raster_fk
     from ( select distinct(start_time) dd, raster_fk r from raster_data order by start_time ) d;
    
    create temporary table temp_versions as 
    select distinct on( d.raster_fk, d.end_time ) q.level, d.raster_fk,
    COALESCE( (select max(end_time) from raster_data dd where (d.end_time > end_time and dd.raster_fk=d.raster_fk)),
        (select min(start_time) from raster_data dd where dd.raster_fk=d.raster_fk) ) version_date,
    d.end_time from raster_data d, raster_quadtree q
     where d.quad_tile_fk = q.pk_id  and d.raster_fk=q.raster_fk
     order by d.raster_fk, d.end_time ASC, level ASC;
    
    update raster_versions t
    set hires_level  = v.level
    from temp_versions v 
    where t.version_date = v.version_date and t.raster_fk= v.raster_fk;
    

### Tabella RASTER_EDITING

    -- Table: raster_editing
    
    -- DROP TABLE raster_editing;
    
    CREATE TABLE raster_editing
    (
      user_id character varying,
      pk_id serial NOT NULL,
      start_time timestamp with time zone NOT NULL DEFAULT now(),
      mod_time timestamp with time zone NOT NULL DEFAULT now(),
      end_time timestamp with time zone,
      version_fk integer, -- pk_id in "raster_versions" table
      ref_id integer,
      status integer, -- -1: reverted...
      log character varying,
      extent geometry(Polygon),
      img_left integer,
      img_top integer,
      img_right integer,
      img_bottom integer,
      raster_db character varying,	   -- raster_db is the database where "raster_versions" and "raster_table " are placed, if null the database is the same
      raster_fk integer,  -- pk_id in "raster_table" table
      work_raster_url character varying,
      cs_addr inet DEFAULT inet_client_addr(),
      cs_proc_id integer,
      CONSTRAINT raster_editing_pkey PRIMARY KEY (pk_id),
      CONSTRAINT raster_editing_version_fk_fkey FOREIGN KEY (version_fk)
          REFERENCES raster_versions (pk_id) MATCH SIMPLE
          ON UPDATE CASCADE ON DELETE CASCADE
    )
    WITH (
      OIDS=FALSE
    );
    ALTER TABLE raster_editing
      OWNER TO postgres;
    COMMENT ON COLUMN raster_editing.status IS '-1: reverted
     0: ongoing if END_TIME IS NULL (OPEN SESSION)
     1: cancel if END_TIME IS NOT NULL (CLOSE SESSION)
    +1:committed';
    
    
    

* [ParallelElaboration.png](attachments/ParallelEditing/ParallelElaboration.png)
* [Dates.png](attachments/ParallelEditing/Dates.png)