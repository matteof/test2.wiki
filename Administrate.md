[[TOC]]

== Modalita' di amministrazione ==

La Modalita' di amministrazione (o admin mode ) e' la modalita' di funzionamento del computing server che consente la modifica della configurazione generale del computing server. In tale modalita', vengono eseguite solo le richieste orientate alla configurazione, tutte le altre richieste, di natura computazionale, vengono rigettate.

== Note ==

1) Ogni parametro puo' essere inviato in chiaro o encodato Base64url nel caso vi compaiano i seguient i caratteri : "@" "," ";" <spazio> in tal caso al nome del parametro va concatenato B64 es:

{{{
url=postgres/password@PG:192.168.211.101:5432/Raster_Format?pkId=33
}}}

diviene:

{{{
urlB64=cG9zdGdyZXMvcGFzc3dvcmRAUEc6MTkyLjE2OC4yMTEuMTAxOjU0MzIvUmFzdGVyX0Zvcm1hdD9wa0lkPTMz
}}}

2) I parametri tra parentesi angolari sono opzionali. 
   Esempio: 
   {{{msg=Save  <PARAM1=VAL1> <PARAM2=VAL2>}}} ... significa che la lista di assegnazione PARAM1=VAL1 ... e' facoltativa.


== identifier=Administrate==

 {{{msg=IsAdminMode}}} ::

  Restituisce lo stato dell'admin mode.

 {{{msg=EnterAdminMode }}} ::

   Entra in Admin mode. La sequenza di ingresso nel modo Admin e' la seguente:  

    -> si pone il !RequestMgr nello stato di Admin (se lo e' gia', l'operazione fallisce) : in tale stato non verranno accettate altre richieste se non quelle di tipo Administrate e TalkWithMgr (per conoscere lo stato attuale delle richieste in corso ed eventualmente interrompere la sequenza di ingresso nel modo Admnistrate;

    -> a tutti i processi in corso viene inviato messaggio di abort;

    -> si attende che non ci siano altri processi in corso : questa operazione e' interrompibile, nel caso alcuni processi ritardino a concludere. In tal caso, e' comunque possibile riavviare il server in modalita' admin ( si deve settare il parametro "CS_StartInAdminMode"), in questo modo, sara' possibile effettuare fin da subito operazioni di amministrazione senza interferenze da parte di altri processi;

 {{{msg=ExitAdminMode}}} ::

   Esce dall' Admin mode. Se non in Admin mode genera errore.

 {{{msg=Configure PARAM1=VAL1 PARAM2=VAL2 ...}}} ::

   Imposta i parametri correnti;  attenzione! il salvataggio va effettuato con la {{{msg=Save}}} (vedi sotto).
   Per i parametri generali vedi [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/Config Parametri di configurazione]. Oltre ai parametri di configurazione generali, ogni Algoritmo ha la possibilita' di esporre un proprio insieme di parametri privati, anche questi configurabili con {{{msg=Configure}}}.

 {{{msg=GetParameters PARAM1 PARAM2 ...}}} ::

   Ritorna il valore dei parametri desiderati

 {{{msg=ReloadWorkspace}}} ::

 Consente di ricaricare il workspace da file, in tal modo le modifiche fatte verrano perse.
	
 {{{msg=Save  <PARAM1=VAL1> <PARAM2=VAL2> ...}}} ::

   Rende persistente la configurazione. E' possibile impostare i parametri prima del salvataggio (come la {{{msg=Configure), opzionalmente esprimendo la sequenza di parametri da modificare;

 {{{msg=GetDataBaseList }}} ::

   Ritorna la lista dei database configurati
 
 {{{msg=GetDataStoreList id=ID_DEL_DATABASE}}} ::

   Ritorna la lista dei raster presenti nel db identificato da ID_DEL_DATABASE

 {{{msg=CreateDemRaster name=NOME_UMANO <dateTime=DATA> w=WIDH h=HEIGHT lt=TIE_POINT res=RESOLUTION_X srid=SRID db=ID_DEL_DB}}} ::

Il parametro lt designa la coordinata dele vertice xmin,ymax ossia il punto piu' a nord/ovest del raster.
La DATA e' nel formato : 
{{{
dateTime=year,month,day,hour,minutes,second
}}}

La funzione ritorna un nodo XML con sottonodi Url e Format.

Esempio:
{{{
http://192.168.211.163:8084/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&
Identifier=Administrate&
DataInputs=msg=CreateDemRaster db=pg_marte name=nuovo raster srid=32732 w=10000 h=11111 lt=477780,5000000 res=2&
RawDataOutput=XMLOutput
}}}

ritorna un xml del tipo:
{{{
<Response>
  <DataStore url="postgres/password@PG:192.168.211.101:5432/Raster_Format?pkId=33" format="3drf">
     <MetaData name="nuovo raster" pkId="33" notes="" dbType="Oracle" resX="2.000000" resY="2.000000" colorModel="gray" depth="4" pixType="pixelIsArea" channelNum="1" locked="1" rvrMaxLevel="0" highestResX="0" levelCnt="5" lowerResX="32.000000" crs="EPSG:">
       <Boundingbox crs="EPSG:32732" xmin="477780.000000" xmax="500000.000000" ymin="4980002.000000" ymax="5000000.000000"/>
     </MetaData>
  </DataStore>
</Response>
}}}

 {{{msg=DestroyRaster url=RASTER_DA_DISTRUGGERE}}} ::

 Distrugge il raster identificato dal parametro ''url''.

 {{{msg=AddDataStore  id=ID_HINT url=URL_DEL_RASTER_DA_AGGIUNGERE name=NOME_UMANO format=FORMATO }}} ::

Esempio:
{{{
http://192.168.211.163:8084/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&
Identifier=Administrate&
DataInputs=msg=AddDataStore url=postgres/password__ESCAPE_AT__PG:192.168.211.38:5432/Raster_Format?pkId=1 name=New_layer id=new_layer&
RawDataOutput=XMLOutput
}}}	

 {{{msg=AddDataBase <id=ID_HINT> url=URL_DEL_RASTER_DA_AGGIUNGERE name=NOME_UMANO format=FORMATO }}} ::

Aggiunge la definizione di un database identificato dal aparemtro ''url''.
Il parametro ''name'' serve a fornire una descrizione antropomorfa.
Il parametro ''format'' indica il tipo di driver da impiegare per accedere al database.

 {{{msg=Remove id=ID }}} ::

   Rimozione NON tipizzata di una risorsa, ossia la risorsa identificato da ''id'' viene rimosso senza controlli di tipo;

 {{{msg=RemoveDataStore id=ID}}} ::

   Rimozione di un !DataStore raster;

{{{
http://www.geoflyer.it/stoc3/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&
Identifier=Administrate&
DataInputs=msg=removeDataStore id=bolzano_3drf&
RawDataOutput=XMLOutput
}}}

 {{{msg=RemoveDataBase id=ID}}} ::

   Rimozione di una risorsa di tipo !DataBase;

{{{
http://192.168.211.163:8084/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&
Identifier=Administrate&
DataInputs=msg=removeDataBase id=pg_marte&
RawDataOutput=XMLOutput
}}}

 {{{msg=RemoveProceduralConfig id=ID <canRevert=0,1,true,false,yes,no>}}} ::

  Rimozione di una configurazione procedurale.
  Il parametro opzionale CAN_REVERT indica se la rimozione debba provocare la distruzione del file xml di configurazione associato:
  se specificato E vale uno dei seguenti valori: '''0''', '''false''', '''no'''  la rimozione implica la distruzione del file xml.
  In caso contrario effettuando '''msg=ReloadWorkspace''' (vedi sopra), sara' possibile recuperare la configurazione rimossa.

{{{
http://192.168.211.163:8084/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&
Identifier=Administrate&
DataInputs=msg=removeProceduralConfig id=guidonia&
RawDataOutput=XMLOutput
}}}

 {{{algo=ID_ALGO;msg=.... }}} ::
    
   Dispaccia il messaggio di amministrazione all' algo identificato dal parametro WPS ID_ALGO, ad esempio per il sottosistema procedurale: {{{algo=ConfigProcView}}}

 Esempio:

Si noti che (per la descrizione di ''!ConfigProcView'', vedi [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/Administrate#identifierConfigProcView qui]) :

{{{
http://192.168.211.163:8084/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute
&Identifier=Administrate&
DataInputs=algo=ConfigProcView;msg=getDataSrcs fileName=ProceduralTxtLayerConfig.xml
&rawdataoutput=XMLOutput
}}}

non fa altro che invocare :

{{{
http://192.168.211.163:8084/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute
&Identifier=ConfigProcView
&DataInputs=msg=getDataSrcs fileName=ProceduralTxtLayerConfig.xml
&rawdataoutput=XMLOutput
}}}

che restituisce la lista dei datasources configurati nel layer !ProceduralTxtLayerConfig.xml

 {{{msg=DownloadSupportSoftwareConf}}}  ::

  Ritorna l'XML della configurazione del software di supporto.

 {{{msg=UploadSupportSoftwareConf}}}  ::

  Sostituisce la configurazione del software di supporto (GRASS GIS 7.1) con l'XML definito dal parametro WPS ''inputFile'' (concatenato con semi-colon al parametro msg=...). Questo e' indispensabile solo se viene effettuata una richiesta GET, in tal caso inputFile deve essere un file sul filesystem del ComputingServer.
Invece in caso di richiesta POST si puo' utilizzare il meccanismo di upload dei files dl ComputingSever.
Effettuando una chiamata POST multipart, dove la prima parte e' l'XML di richiesta WPS e la seconda parte e' il payload XML da uploadare, 
non risulta necessario specificare il parametro WPS ''inputFile'', il quale sara' internamente calcolato dal ComputingSever. Questo e' possibile con la richiesta XML seguente:

{{{
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
        <wps:Execute service="WPS" version="1.0.0" xmlns:wps="http://www.opengis.net/wps/1.0.0" xmlns:ows="http://www.opengis.net/ows/1.1" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.opengis.net/wps/1.0.0 http://schemas.opengis.net/wps/1.0.0/wpsExecute_request.xsd">
            <ows:Identifier>Administrate</ows:Identifier>
            <wps:DataInputs>
            <wps:Input>
                <ows:Identifier>msg</ows:Identifier>
                <wps:Data>
                    <wps:LiteralData>UploadSupportSoftwareConf</wps:LiteralData>
                </wps:Data>
            </wps:Input>
        </wps:DataInputs>
    </wps:Execute>
}}}

 {{{msg=ImportDemRaster name=<nome descrittivo del raster> inputPath=<path del raster sorgente da importare> db=<id del database di importazione> dateTime=<data storica di creazione>}}}  ::

Il comando ImportDemRaster:
 * apre il file sorgente;
 * crea un raster su db compatibile per dimensione e tipo di pixel col sorgente  e gli associa la data desiderata specificata dal parametro dateTime;
 * copia il sorgente nel destinazione;
 * aggiunge il destinazione al workspace e ritorna la descrizione el layer appena aggiunto.

Esempio:
{{{
http://localhost:8084/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&
Identifier=Administrate&
DataInputs=msg=ImportDemRaster+db=nuovo+dateTime=2015,1,1,0,0,0+name=toscana_32m+inputPath=D:\GEODATA\REGIONE_TOSCANA\dem_toscana_32m.gbr
&RawDataOutput=XMLOutput
}}}

== identifier=!ConfigProcView ==

=== Configurazioni ===

 {{{msg=GetConfigList}}} ::

  Ritorna la lista delle configurazioni

 {{{msg=Create name=NOME_DESCRITTIVO_DELLA_NUOVA_CONFIGURAZIONE}}} ::

  Ritorna la coppia fileName e tempName e l 'ID da impiegare per le successive operazioni di editing dell configurazione appena creata
  Il nome descrittivo della configurazione (es: olanda, employ, empoly_with_ways) deve essere specificato.

 {{{msg=Destroy id=ID_DELLA_CONFIGURAZIONE_DA_DISTRUGGERE}}} ::

 Cancella la configurazione identificata da ID  e distrugge il file xml associato.

 {{{msg=Edit id=ID}}} ::

  Ritorna la coppia fileName e tempName da impiegare per le successive operazioni di editing dell configurazione identificata da ID.

 {{{msg=Deploy fileName=NOME_EFFETTIVO_DEL_FILE tempName=NOME_DI_EDITING}}} ::

  Effettua il deploy del file editato ''tempName'' sulla configurazione ''fileName''

 {{{msg=Cleanup}}}:  ::

  Cancella i files di editing non modificati da piu' di un'ora. Inoltre distrugge eventuali files di configurazione che non appartengono ad alcuna configurazione presente nel workspace.

 {{{msg=DownloadVectorConf id=ID_DELLA_CONFIGURAZIONE DA DOWNLOADARE}}} ::

  Ritorna l'XML di configurazione identificata da ID

 {{{msg=UploadVectorConf id=ID_DELLA_CONFIGURAZIONE_DA_UPLOADARE}}}  ::

  Sostituisce la configurazione identificata da ID con l'XML definito dal parametro WPS ''inputFile'' (concatenato con semi-colon al parametro msg=...). Questo e' indispensabile solo se viene effettuata una richiesta GET, in tal caso inputFile deve essere un file sul filesystem del ComputingServer.
Invece in caso di richiesta POST si puo' utilizzare il meccanismo di upload dei files dl ComputingSever.
Effettuando una chiamata POST multipart, dove la prima parte e' l'XML di richiesta WPS e la seconda parte e' il payload XML da uploadare, 
non risulta necessario specificare il parametro WPS ''inputFile'', il quale sara' internamente calcolato dal ComputingSever. Questo e' possibile con la richiesta XML seguente:

{{{
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
        <wps:Execute service="WPS" version="1.0.0" xmlns:wps="http://www.opengis.net/wps/1.0.0" xmlns:ows="http://www.opengis.net/ows/1.1" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.opengis.net/wps/1.0.0 http://schemas.opengis.net/wps/1.0.0/wpsExecute_request.xsd">
            <ows:Identifier>ConfigProcView</ows:Identifier>
            <wps:DataInputs>
            <wps:Input>
                <ows:Identifier>msg</ows:Identifier>
                <wps:Data>
                    <wps:LiteralData>UploadVectorConf id=ID_DELLA_CONFIGURAZIONE_DA_UPLOADARE</wps:LiteralData>
                </wps:Data>
            </wps:Input>
        </wps:DataInputs>
    </wps:Execute>

}}}


 {{{msg=DownloadMaterialsConf}}} ::

  Ritorna lo ZIP della directory rsrc che contiene le risorse per la definizione dei materiali.

 {{{msg=UploadMaterialsConf}}}  ::

  Sostituisce la directory rsrc che contiene le risorse per la definizione dei materiali con l'archivio ZIP ( che deve contenere la directory rsrc ) indicato dal parametro WPS ''inputFile'' o uploadato come payload POST (vedi msg=UploadVectorConf per dettagli)
{{{
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
        <wps:Execute service="WPS" version="1.0.0" xmlns:wps="http://www.opengis.net/wps/1.0.0" xmlns:ows="http://www.opengis.net/ows/1.1" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.opengis.net/wps/1.0.0 http://schemas.opengis.net/wps/1.0.0/wpsExecute_request.xsd">
            <ows:Identifier>ConfigProcView</ows:Identifier>
            <wps:DataInputs>
            <wps:Input>
                <ows:Identifier>msg</ows:Identifier>
                <wps:Data>
                    <wps:LiteralData>UploadMaterialsConf</wps:LiteralData>
                </wps:Data>
            </wps:Input>
        </wps:DataInputs>
    </wps:Execute>

}}}

=== !DataBase ===

 {{{msg=GetDbs fileName=NOME_EFFETTIVO_DEL_FILE <tempName=NOME_DI_EDITING>}}} ::

 {{{msg=TestDb username=USERNAME password=PASSWORD db=DB_NAME port=PORTA host=HOST format={oracle,postgis,OCI,PG,AbacoDbGis} }}} ::

  Effettua una tentivo di connessione al db indicato.


 {{{msg=GetAvailableDataSrcs username=USERNAME password=PASSWORD db=DB_NAME port=PORTA host=HOST format={oracle,postgis,OCI,PG,AbacoDbGis} }}} ::

  Ottiene i possibili datasources impiegabili forniti dal database scelto. Per ciascun datasource sono riportati:
 * nodo WhereFields: l'insieme degli attributi impiegabili nelle condizioni WHERE (filtri);
 * nodo SelectFields: l'insieme degli attributi impiegabili nella SELECT.
I due insiemi possono non corrispondere, come e' nel caso AbabcoDbGis.
Per ciascun attributo e' riportato un tipo sintetico:
 * numeric : int , double
 * string : stringa  UTF-8
 * date : data
 * other : altri tipi non supportati.
Esempio :
{{{
<Response>
  <VectorDataSource name="service01" geometryField="geom_ext">
    <WhereFields>
      <Field type="numeric">cod_variet</Field>
    </WhereFields>
    <SelectFields>
      <Field type="numeric">cod_variet</Field>
      <Field type="date">data_inizio_val</Field>
      <Field type="numeric">grid_id</Field>
      <Field type="numeric">ogr_fid</Field>
    </SelectFields>
   </VectorDataSource>
</Response>
}}}


 {{{msg=AddDb fileName=NOME_EFFETTIVO_DEL_FILE tempName=NOME_DI_EDITING username=USERNAME password=PASSWORD db=DB_NAME port=PORTA host=HOST format={oracle,postgis,OCI,PG,AbacoDbGis}  }}} ::

 {{{msg=EditDb fileName=NOME_EFFETTIVO_DEL_FILE tempName=NOME_DI_EDITING username=USERNAME password=PASSWORD db=DB_NAME port=PORTA host=HOST format={oracle,postgis,AbacoDbGis} }}} ::

 {{{msg=RemoveDb fileName=NOME_EFFETTIVO_DEL_FILE tempName=NOME_DI_EDITING ID=ID_DEL_DATABASE }}} ::

{{{
http://192.168.211.163:8084/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&
Identifier=Administrate&
DataInputs=msg=remove id=new_layer&
RawDataOutput=XMLOutput
}}}

=== !DataSource ===
 {{{msg=GetDataSrcs fileName=NOME_EFFETTIVO_DEL_FILE <tempName=NOME_DI_EDITING>}}} ::

 {{{msg=TestDataSrc  fileName=NOME_EFFETTIVO_DEL_FILE tempName=NOME_DI_EDITING <additionalFilterString=STRINGA_DI_FILTRAGGIO_AGGIUNTIVA_PER_I_PARAMETRI_RUNTIME>  <filterString=STRINGA_DI_FILTRAGGIO> <maxBound=x_min,y_min,x_max,y_max> databaseId=<ID_DEL_DATABASE> <attributeFields=ATTRIBUTI_DA_LEGGERE> }}} ::
 
  Effettua una tentivo di connessione al db indicato da ''databaseId'' e successivamente di interrogazione sul dataSrc indicato.


 {{{msg=AddDataSrc fileName=NOME_EFFETTIVO_DEL_FILE tempName=NOME_DI_EDITING tableName=NOME_DELLA_TABELLA <additionalFilterString=STRINGA_DI_FILTRAGGIO_AGGIUNTIVA_PER_I_PARAMETRI_RUNTIME>  <filterString=STRINGA_DI_FILTRAGGIO> <maxBound=x_min,y_min,x_max,y_max> databaseId=<ID_DEL_DATABASE> <attributeFields=ATTRIBUTI_DA_LEGGERE> <ID>=HINT_DELL_ID_DEL_DATASOURCE }}} ::
    * Attributi specifici dei datasources:
      * tableName=NOME DELLA TABELLA
      * additionalFilterString=STRINGA_DI_FILTRAGGIO_AGGIUNTIVA_PER_I_PARAMETRI_RUNTIME (per una descrizione : [http://www.geoflyer.it/trac/gmd/ComputingServer/wiki/ProcTxt#AdditionalFilterStringeiparametridibind vedi qui] )
      * filterString=STRINGA_DI_FILTRAGGIO
      * maxBound=x_min,y_min,x_max,y_max
      * databaseId=ID_DEL_DATABASE
      * attributeFields=LISTA COMMA SEPARATED DI ATTRIBUTI DA LEGGERE DALLA TABELLA
      * ID=HINT_DELL_ID_DEL_DATASOURCE

 {{{msg=EditDataSrc fileName=NOME_EFFETTIVO_DEL_FILE tempName=NOME_DI_EDITING <additionalFilterString=STRINGA_DI_FILTRAGGIO_AGGIUNTIVA_PER_I_PARAMETRI_RUNTIME>  <filterString=STRINGA_DI_FILTRAGGIO> <maxBound=x_min,y_min,x_max,y_max> databaseId=<ID_DEL_DATABASE> <attributeField=ATTRIBUTO_1_DA_LEGGERE_DALLA_TABELLA> }}} ::
 <attributeField=ATTRIBUTO_2_DA_LEGGERE_DALLA_TABELLA> ...... ID=HINT_DELL_ID_DEL_DATASOURCE

 
 {{{msg=RemoveDataSrc fileName=NOME_EFFETTIVO_DEL_FILE tempName=NOME_DI_EDITING ID=ID_DEL_DATASOURCE}}} ::


=== !MatMapping ===

 {{{msg=GetMatMappings fileName=NOME_EFFETTIVO_DEL_FILE <tempName=NOME_DI_EDITING>}}} ::
 e.g.
{{{
http://192.168.211.163:8084/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&
Identifier=Administrate&
DataInputs=algo=ConfigProcView;msg=GetMatMappings fileName=ProceduralTxtLayerConfig_olanda.xml&
rawdataoutput=XMLOutput
}}}

 {{{msg=AddMatMapping fileName=NOME_EFFETTIVO_DEL_FILE tempName=NOME_DI_EDITING id=ID_MAT_MAPPING_DA_CREARE ...}}} ::
      
   * Attributi specifici
    * Generali:
		* name=Coverage,Vegetation,Buildings,Ways
		* vectorLayerId=
		* overrideFilterString=
		* materialId=
	* Coverage:  
		* rotationAngle=
		* rotationMode=none,fixed,maxLenSegm,maxLengthSegment,random
		* seedMode=global,local,random
	* Vegetation:
		* distance=DX,DY
		* varDistance=VARIANCE_X,VARIANCE_Y
	* Buildings:
		* distance=DX,DY
		* varDistance=VARIANCE_X,VARIANCE_Y
	* Ways:
		* wayPriority
		* oneWayField
		* oneWay
		* lanesField
		* lanes
		* laneWidthField 
		* laneWidth 
		* bridgeHeightField 
		* bridgeHeight 





 {{{msg=EditMatMapping fileName=NOME_EFFETTIVO_DEL_FILE tempName=NOME_DI_EDITING id=ID_MAT_MAPPING_IN_EDITING}}} ::
      
           Stessi attributi di {{{msg=AddMatmapping}}} e in piu' il parametro opzionale <oldId=VECCHIO_MATMAPPING_ID> nel caso si voglia cambiare identificativo di un Material Mapping esistente.
		
 {{{msg=RemoveMatMapping fileName=NOME_EFFETTIVO_DEL_FILE tempName=NOME_DI_EDITING id=ID_MAT_MAPPING_IN_EDITING}}} ::




 {{{msg=getAvailableMaterials <matType=Ways> }}} ::

           Ritorna un documento xml con gli ID dei materiali associati al tipo richiesto. Se il tipo non e' specificato tutti i materiali vengono ritornati.
Il nome di ogni nodo definisce il tipo di materiale (Coverage, Vegetation, Buildings, Ways). L'attributo "id" definisce l'id del materiale.
 Esempio:

{{{
http://www.geoflyer.it/stoc3/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&
Identifier=ConfigProcView&
rawdataoutput=XMLOutput&
DataInputs=msg=getAvailableMaterials  matType=vegetation
}}}

puo' ritornare:

{{{
<Response>
  <Vegetation id="frut"/>
  <Vegetation id="bosco"/>
  <Vegetation id="VegProcTest"/>
  <Vegetation id="bosco3"/>
  <Vegetation id="bosco2"/>
</Response>
}}}


=== !RasterDataSource ===

 {{{msg=GetRasterDataSrcs fileName=NOME_EFFETTIVO_DEL_FILE <tempName=NOME_DI_EDITING> }}} ::

Restituisce la lista dei rasterSource utilizzabili per la definizione dei !RasterComposition (vedi sotto).

Es:
{{{
http://www.geoflyer.it/stoc3/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&
Identifier=ConfigProcView&
rawdataoutput=XMLOutput&
DataInputs=msg=GetRasterDataSrcs fileName=E:/DEVEL/ComputingServer/conf/procview/vector/ProceduralTxtLayerConfig_olanda.xml tempName=E:/DEVEL/ComputingServer/cache/1767760_116842018_procview_config.xml
}}}

{{{
<Response>
   <RasterSource id="rasterDataSource_0" name="Bolzano" url="postgres/password@PG:192.168.211.101:5432/Raster_Format?pkId=1" format="3drf"/>
   <RasterSource id="rasterDataSource_1" name="Toscana 32m" url="postgres/password@PG:192.168.211.101:5432/Raster_Format?pkId=2" format="3drf"/>
</Response>
}}}

 {{{msg=AddRasterDataSrc fileName=NOME_EFFETTIVO_DEL_FILE tempName=NOME_DI_EDITING name=<NOME_DESCRITTIVO> url=URL_DEL_DATASOURCE_DA_IMPIEGARE }}} ::

es:

{{{
http://www.geoflyer.it/stoc3/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&
Identifier=ConfigProcView&
rawdataoutput=XMLOutput&
DataInputs=msg=AddRasterDataSrc fileName=E:/DEVEL/ComputingServer/conf/procview/vector/ProceduralTxtLayerConfig_olanda.xml tempName=E:/DEVEL/ComputingServer/cache/1767760_116842018_procview_config.xml urlB64=cG9zdGdyZXMvcGFzc3dvcmRAUEc6MTkyLjE2OC4yMTEuMTAxOjU0MzIvUmFzdGVyX0Zvcm1hdD9wa0lkPTE= format=3drf
}}}

{{{
<Response>
   <RasterSource id="rasterDataSource_2" name="" url="postgres/password@PG:192.168.211.101:5432/Raster_Format?pkId=1" format="3drf"/>
</Response>
}}}

 {{{msg=EditRasterDataSrc fileName=NOME_EFFETTIVO_DEL_FILE tempName=NOME_DI_EDITING name=<NOME_DESCRITTIVO> url=<URL_DEL_DATASOURCE_DA_IMPIEGARE> }}} ::
 
 {{{msg=RemoveRasterDataSrc fileName=NOME_EFFETTIVO_DEL_FILE tempName=NOME_DI_EDITING ID=ID_DEL_DATASOURCE }}} ::


=== !RasterComposition ===

 {{{msg=GetRasterCompositions fileName=NOME_EFFETTIVO_DEL_FILE <tempName=NOME_DI_EDITING> }}} ::

Restituisce l'insieme dei raster composition definiti nel progetto.
Un !RasterComposition definisce la sequenza di rasterizzazione dei rastersource da impiegare nello shading. 
Possono essere presenti piu' raster compositions nel progetto.

Es:
{{{
http://www.geoflyer.it/stoc3/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&
Identifier=ConfigProcView&
rawdataoutput=XMLOutput&
DataInputs=msg=GetRasterCompositions fileName=E:/DEVEL/ComputingServer/conf/procview/vector/ProceduralTxtLayerConfig_olanda.xml tempName=E:/DEVEL/ComputingServer/cache/1767760_116842018_procview_config.xml
}}}

{{{
<Response>
   <RasterComposition id="rasterComposition_0" name="">
      <RasterSource rasterSourceId="rasterDataSource_1"/>
   </RasterComposition>
</Response>
}}}

 {{{msg=AddRasterComposition fileName=NOME_EFFETTIVO_DEL_FILE tempName=NOME_DI_EDITING name=<NOME_DESCRITTIVO> rasterSrcIds=<sequenza_ordinata_di_rasteDataSrc> }}} ::

Il parametro ''rasterSrcIds'' definisce la sequenza dei rastersource DEM da rasterizzare per lo shading.

es:
{{{
http://www.geoflyer.it/stoc3/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&
Identifier=ConfigProcView&
rawdataoutput=XMLOutput&
DataInputs=msg=AddRasterComposition fileName=E:/DEVEL/ComputingServer/conf/procview/vector/ProceduralTxtLayerConfig_olanda.xml tempName=E:/DEVEL/ComputingServer/cache/1767760_116842018_procview_config.xml
}}}

{{{
<Response>
   <RasterComposition id="rasterComposition_0" name=""/>
</Response>
}}}

 {{{msg=UpdateRasterComposition fileName=NOME_EFFETTIVO_DEL_FILE tempName=NOME_DI_EDITING name=<NOME_DESCRITTIVO> rasterSrcIds=sequenza_ordinata_di_rasteDataSrc id=rasterComposition_0}}} ::

 es:

{{{
http://www.geoflyer.it/stoc3/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&
Identifier=ConfigProcView&
rawdataoutput=XMLOutput&
DataInputs=msg=UpdateRasterComposition fileName=E:/DEVEL/ComputingServer/conf/procview/vector/ProceduralTxtLayerConfig_olanda.xml tempName=E:/DEVEL/ComputingServer/cache/1767760_116842018_procview_config.xml id=rasterComposition_0 rasterSrcIds=rasterDataSource_1,rasterDataSource_2
}}}

{{{
<Response>
   <RasterComposition id="rasterComposition_0" name="">
      <RasterSource rasterSourceId="rasterDataSource_1"/>
      <RasterSource rasterSourceId="rasterDataSource_2"/>
   </RasterComposition>
</Response>
}}}

 {{{msg=RemoveRasterComposition fileName=NOME_EFFETTIVO_DEL_FILE tempName=NOME_DI_EDITING ID=ID_RASTER_COMPOSITION }}} ::

Elimina il raster Composition indicato da ''ID''.

=== Shading ===

 {{{msg=GetDemShading fileName=NOME_EFFETTIVO_DEL_FILE <tempName=NOME_DI_EDITING> }}} ::

Ritorna la descrizione dello shading se presente. Altrimenti ritorna un nodo XML <Response> vuoto.

{{{
http://localhost:8084/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&
Identifier=ConfigProcView&
rawdataoutput=XMLOutput&
DataInputs=msg=GetDemShading fileName=D:/DEVEL/ComputingServer/conf/procview/vector/ProceduralTxtLayerConfig_olanda.xml tempName=D:/DEVEL/ComputingServer/cache/89185824_682128458_procview_config.xml
}}}

Es:
{{{
<Response>
  <DemShading rasterCompositionId="0" elevationDeg="10" verticalExaggeration="0.5" ambient="0.9"/>
</Response>
}}}

 {{{msg=SetDemShading fileName=NOME_EFFETTIVO_DEL_FILE tempName=NOME_DI_EDITING rasterCompositionId=ID_RASTER_COMPOSITION_DA_USARE_PER_LO_SHADING elevationDeg=ELEVATION_DEG verticalExaggeration=VERTICAL_EXAGERATION ambient=AMBIENT }}} ::

 note: 
 ''ambient'' : compreso tra 0 e 1; ''verticalExaggeration'' : numero positivo; 
Es:
{{{
http://www.geoflyer.it/stoc3/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&
Identifier=ConfigProcView&
rawdataoutput=XMLOutput&
DataInputs=msg=SetDemShading  fileName=D:/DEVEL/ComputingServer/conf/procview/vector/ProceduralTxtLayerConfig_olanda.xml tempName=D:/DEVEL/ComputingServer/cache/89185824_682128458_procview_config.xml rasterCompositionId=0 elevationDeg=10 verticalExaggeration=.5 ambient=.9
}}}

{{{
<Response>
  <DemShading rasterCompositionId="0" elevationDeg="10" verticalExaggeration="0.5" ambient="0.9"/>
</Response>
}}}

 {{{msg=RemoveDemShading fileName=NOME_EFFETTIVO_DEL_FILE tempName=NOME_DI_EDITING }}} ::

Es:
{{{
http://www.geoflyer.it/stoc3/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&
Identifier=ConfigProcView&
rawdataoutput=XMLOutput&
DataInputs=msg=RemoveDemShading fileName=D:/DEVEL/ComputingServer/conf/procview/vector/ProceduralTxtLayerConfig_olanda.xml tempName=D:/DEVEL/ComputingServer/cache/89185824_682128458_procview_config.xml
}}}

=== !BackGround Color ===

 {{{msg=GetBackgroundColor fileName=NOME_EFFETTIVO_DEL_FILE <tempName=NOME_DI_EDITING> }}} ::
Restituisce lo stato del colore di sfondo nel formato comma-separated R,G,B,A

Es:
{{{
http://www.geoflyer.it/stoc3/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&
Identifier=ConfigProcView&
rawdataoutput=XMLOutput&
DataInputs=msg=GetBackgroundColor fileName=D:/DEVEL/ComputingServer/conf/procview/vector/ProceduralTxtLayerConfig_olanda.xml tempName=D:/DEVEL/ComputingServer/cache/89185824_682128458_procview_config.xml
}}}

{{{
<Response>
  <BackgroundColor>100,200,33,1</BackgroundColor>
</Response>
}}}

 {{{msg=SetBackgroundColor fileName=NOME_EFFETTIVO_DEL_FILE tempName=NOME_DI_EDITING color=R,G,B,A }}} ::

Imposta lo stato del colore di sfondo nel formato comma-separated R,G,B,A e ritorna lo stato corrente.
Es:

{{{
http://www.geoflyer.it/stoc3/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&
Identifier=ConfigProcView&
rawdataoutput=XMLOutput&
DataInputs=msg=SetBackgroundColor fileName=D:/DEVEL/ComputingServer/conf/procview/vector/ProceduralTxtLayerConfig_olanda.xml tempName=D:/DEVEL/ComputingServer/cache/89185824_682128458_procview_config.xml color=100,200,33,1
}}}

{{{
<Response>
  <BackgroundColor>100,200,33,1</BackgroundColor>
</Response>
}}}


=== !DropShadowLight ===

 {{{msg=GetDropShadowLight fileName=NOME_EFFETTIVO_DEL_FILE <tempName=NOME_DI_EDITING> }}} ::

Ritorna lo stato !DropShadowLight (configurazione del disegno delle ombre di edifici e alberi). 

Es:

{{{
http://www.geoflyer.it/stoc3/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&
Identifier=ConfigProcView&
rawdataoutput=XMLOutput&
DataInputs=msg=GetDropShadowLight fileName=D:/DEVEL/ComputingServer/conf/procview/vector/ProceduralTxtLayerConfig_olanda.xml tempName=D:/DEVEL/ComputingServer/cache/89185824_682128458_procview_config.xml
}}}

{{{
<Response>
  <DropShadowLight ambient="0.66" lightDirection="-1,1,1.4"/>
</Response>
}}}

 {{{msg=SetDropShadowLight <ambient=AMBIENT> <lightDirection=VETTORE_DIREZIONE_DELLA_LUCE> }}} ::

 note: ''ambient'' e ''lightDirection'' sono opzionali, ma almeno uno dei due deve essere presente; ''lightDirection'' e' il vettore 3d della direzione della luce, nel formato 3 coordinate comma-separated.

Es:

{{{
http://www.geoflyer.it/stoc3/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=ConfigProcView&
rawdataoutput=XMLOutput&
DataInputs=msg=SetDropShadowLight fileName=D:/DEVEL/ComputingServer/conf/procview/vector/ProceduralTxtLayerConfig_olanda.xml tempName=D:/DEVEL/ComputingServer/cache/89185824_682128458_procview_config.xml ambient=.5 lightDirection=-1,1,1.4
}}}

{{{
<Response>
  <DropShadowLight ambient="0.5" lightDirection="-1,1,1.4"/>
</Response>
}}}


==== Messaggi di Warning ====
E' possibile che durante le operazioni di editing si vada incontro momentaneamente a situazioni anomale, ma recuperabili, ad esempio la presenza di raster Composition vuoti. Tali situazioni vengono segnalate con opportuno nodo XML {{{<MessageLog>}}} come nell' esempio seguente:

{{{
<Response>
   <RasterComposition id="rasterComposition_0" name="">
      <RasterSource rasterSourceId="rasterDataSource_1"/>
      <RasterSource rasterSourceId="rasterDataSource_2"/>
   </RasterComposition>
   <MessageLog>
GRAVITY : 2 Missing "RasterSource" child node in "RasterComposition" node (RasterComposition id: "rasterComposition_0")
GRAVITY : 2 Missing "RasterSource" child node in "RasterComposition" node (RasterComposition id: "rasterComposition_1")
   </MessageLog>
</Response>
}}}



