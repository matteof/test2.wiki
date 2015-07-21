== Rendering procedurale di geometrie provenieneti da servizi !DbGis ==
Da Luglio 2015 sarà possibile utilizzare geometrie fornite da servizi !DbGis come fonte per il rendering procedurale; le versioni precedenti del server supportano l'accesso diretto a geometrie Postgis e Oracle. 

Non tutti i servizi !DbGis sono adatti al rendering procedurale, data la genericità di tali servizi; ad esempio è possibile definire servizi !DbGis che non restituiscono geometrie, ma l'anagrafica di un cliente. Per questo motivo in questa pagina definiamo le caratteristiche dei servizi !DbGis pubblicabili tramite il Rendering Procedurale

=== Specifiche di un servizio !DbGis pubblicabile ===
Un servizio !DbGis può essere usato dal Server Procedurale se: 
 - Supporta un filtro spaziale.
 - Supporta in input il binding con nessun parametro oppure con un parametro di tipo ''intero'' (corrisponde alla selezione del cod_variet del modello dati di Siti Agri) da specificare al momento della definizione nell'interfaccia di configurazione dei layer del server.
 - Supporta opzionalmente un ulteriore binding con parametro di tipo ''datetime'' da specificare a runtime nella richiesta http, non a livello di configurazione.

Elencando le possibili combinazioni i servizi !DbGis renderizzabili dal procedurale sono:
 - 0 parametri di input; servizio con filtro spaziale.
 - 1 parametro di input di tipo ''intero'', il cui valore deve essere specificato nell'interfaccia di configurazione; servizio con filtro spaziale
 - 1 parametro di input di tipo ''datetime'', il cui valore può opzionalmente essere passato a runtime al server procedurale nel URL http; servizio con filtro spaziale
 - 2 parametri: 1 parametro di input di tipo ''intero'', il cui valore deve essere specificato nell'interfaccia di configurazione  + 1 parametro di input di tipo ''datetime'', il cui valore può opzionalmente essere passato a runtime al server procedurale nel URL http; servizio con filtro spaziale
== Esempio di definizione di servizi DbGis ==
{{{
<service_version>112</service_version>
<application>geomind_app</application>

<statement>
<name>service01</name>
<stmt>SELECT SDO_TOOLS.SET_2D(ORA_GEOMETRY),OGR_FID,GRID_ID,To_Date(DATA_LAV_R,'YYYYMMDDHH24MISS'),COD_VARIET FROM REF_COMU_D403 SPATIAL_TAB where :1 AND COD_VARIET = :2</stmt>
<params>spatial_box,int.cod_variet</params>
<spatial>oracle_table_ref_comu_d403.direct</spatial>
<select>geometry,int.ogr_fid,int.grid_id,date.data_inizio_val,int.cod_variet</select>
<layer_type>polygon</layer_type>
</statement>

<statement>
<name>olivi</name>
<stmt>SELECT SDO_TOOLS.SET_2D(ORA_GEOMETRY),OGR_FID,GRID_ID,To_Date(DATA_LAV_R,'YYYYMMDDHH24MISS'),COD_VARIET FROM REF_COMU_D403 SPATIAL_TAB where :1 AND COD_VARIET = 402</stmt>
<params>spatial_box</params>
<spatial>oracle_table_ref_comu_d403.direct</spatial>
<select>geometry,int.ogr_fid,int.grid_id,date.data_inizio_val,int.cod_variet</select>
<layer_type>polygon</layer_type>
</statement>

<statement>
<name>olivi_storici</name>
<stmt>SELECT SDO_TOOLS.SET_2D(ORA_GEOMETRY),OGR_FID,GRID_ID,To_Date(DATA_LAV_R,'YYYYMMDDHH24MISS'),COD_VARIET FROM REF_COMU_D403 SPATIAL_TAB where :1 AND COD_VARIET = 402 AND (NVL(:2, SYSDATE ) >= To_Date(DATA_LAV_R,'YYYYMMDDHH24MISS') )</stmt>
<params>spatial_box,date.the_date</params>
<spatial>oracle_table_ref_comu_d403.direct</spatial>
<select>geometry,int.ogr_fid,int.grid_id,date.data_inizio_val,int.cod_variet</select>
<layer_type>polygon</layer_type>
</statement>

<statement>
<name>empoli_storici</name>
<stmt>SELECT SDO_TOOLS.SET_2D(ORA_GEOMETRY),OGR_FID,GRID_ID,To_Date(DATA_LAV_R,'YYYYMMDDHH24MISS'),COD_VARIET FROM REF_COMU_D403 SPATIAL_TAB where :1 AND COD_VARIET = :2 AND (NVL(:3, SYSDATE ) >= To_Date(DATA_LAV_R,'YYYYMMDDHH24MISS') )</stmt>
<params>spatial_box,int.cod_variet,date.the_date</params>
<spatial>oracle_table_ref_comu_d403.direct</spatial>
<select>geometry,int.ogr_fid,int.grid_id,date.data_inizio_val,int.cod_variet</select>
<layer_type>polygon</layer_type>
</statement>


<statement>
<name>service02</name>
<stmt>select sorgente,data_fine_val from test_geomind where utente = :1</stmt>
<params>string.utente</params>
<select>int.sorgente,date.data_fine_val</select>
</statement>
}}}

== Esempio di richiesta DbGis storicizzata ==
Qualora il servizio sia configurato opportunamente ossia abbia nella condizione where la seguente condizione:
{{{
AND (NVL(:3, SYSDATE ) >= To_Date(DATA_LAV_R,'YYYYMMDDHH24MISS'))
}}}
e' possibile richiedere una particolare data aggiungendo il parametro WPS ''ref_date=<DATA>'' dove la data puo' essere espressa nei seguenti formati:
* sestupla di di interi CSV : anno,mese,giorno,ora,minuto,secondo;
* stringa di cifre in formato YYYYMMDDHH24MISS come nella query seguente:

{{{http://localhost:8084/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=GetProcViewMap&DataInputs=bbox=1655952,4840000,1656208,4840256;w=512;h=512;source=workspace:empoli;ref_date=30000101000000&RawDataOutput=png}}}



