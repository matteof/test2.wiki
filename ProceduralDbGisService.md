## Rendering procedurale di geometrie provenieneti da servizi DbGis
(XXX macro: "TOC")
Da Luglio 2015 sarà possibile utilizzare geometrie fornite da servizi DbGis come fonte per il rendering procedurale; le versioni precedenti del server supportano l'accesso diretto a geometrie Postgis e Oracle. 

Non tutti i servizi DbGis sono adatti al rendering procedurale, data la genericità di tali servizi; ad esempio è possibile definire servizi DbGis che non restituiscono geometrie, ma l'anagrafica di un cliente. Per questo motivo in questa pagina definiamo le caratteristiche dei servizi DbGis pubblicabili tramite il Rendering Procedurale

### Specifiche di un servizio DbGis pubblicabile
Un servizio DbGis può essere usato dal Server Procedurale se: 
 - Supporta un filtro spaziale.
 - Supporta in input il binding con nessun parametro oppure con un parametro di tipo *intero* (corrisponde alla selezione del cod_variet del modello dati di Siti Agri) da specificare al momento della definizione nell'interfaccia di configurazione dei layer del server.
 - Supporta opzionalmente un ulteriore binding con parametro di tipo *datetime* da specificare a runtime nella richiesta http, non a livello di configurazione.

Elencando le possibili combinazioni i servizi DbGis renderizzabili dal procedurale sono:
 - 0 parametri di input; servizio con filtro spaziale.
 - 1 parametro di input di tipo *intero*, il cui valore deve essere specificato nell'interfaccia di configurazione; servizio con filtro spaziale
 - 1 parametro di input di tipo *datetime*, il cui valore può opzionalmente essere passato a runtime al server procedurale nel URL http; servizio con filtro spaziale
 - 2 parametri: 1 parametro di input di tipo *intero'', il cui valore deve essere specificato nell'interfaccia di configurazione  + 1 parametro di input di tipo ''datetime*, il cui valore può opzionalmente essere passato a runtime al server procedurale nel URL http; servizio con filtro spaziale
## Esempio di definizione di servizi [[DbGis]]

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


## Esempio di richiesta [[DbGis]] storicizzata
Qualora il servizio sia configurato opportunamente ossia abbia nella condizione where la seguente condizione:

    AND (NVL(:3, SYSDATE ) >= To_Date(DATA_LAV_R,'YYYYMMDDHH24MISS'))

e' possibile richiedere una particolare data aggiungendo il parametro WPS *ref_date=<DATA>* dove la data puo' essere espressa nei seguenti formati:
* sestupla di di interi CSV : anno,mese,giorno,ora,minuto,secondo;
* stringa di cifre in formato YYYYMMDDHH24MISS come nella query seguente:

`http://localhost:8084/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=GetProcViewMap&DataInputs=bbox=1655952,4840000,1656208,4840256;w=512;h=512;source=workspace:empoli;ref_date=30000101000000&RawDataOutput=png`

## Appendice: compilazione sotto linux dei codici abaco dbgis


    La cartella che contiene i files e le sottocartelle di sviluppo deve essere raggiungibile come
    /usr/share/dbgis_dev
    nella macchina dove compilo
    
    per questo, ho creato un link simbolico
    sudo ln -s /media/sf_shared/dev/ /usr/share/dbgis_dev
    
    Installo il compilatore c++ e gli strumenti di build (make, confgure ecc...)
    
    yum install gcc-c++
    yum groupinstall "Development tools"
    
    scompatto boost_1_55_0.7z in /usr/share/dbgis_dev/libs/ ottenendo /usr/share/dbgis_dev/libs/boost_1_55_0
    
    $ cd /usr/share/dbgis_dev/libs/boost_1_55_0
    $ ./bootstrap.sh
    $ ./b2 cxxflags=-fPIC
    
    cd /usr/share/dbgis_dev/libs/
    mkdir protoc
    cd protoc
    
    scompatto protobuf-2.6.1.zip in /usr/share/dbgis_dev/libs/protoc/ ottenendo /usr/share/dbgis_dev/libs/protoc/protobuf-2.6.1
    
    cd protobuf-2.6.1
    mkdir dist
    ./autogen.sh
    ./configure --prefix=/usr/share/dbgis_dev/libs/protoc/protobuf-2.6.1/dist  --disable-shared --with-pic
    make
    make install
    
    scompatto curl-7.35.0.zip in /usr/share/dbgis_dev/libs/ ottenendo /usr/share/dbgis_dev/libs/curl-7.35.0
    
    cd /usr/share/dbgis_dev/libs/curl-7.35.0
    ./configure --prefix=/usr/share/dbgis_dev/libs/curl-7.35.0/ --with-pic
    make
    make install
    
    scompatto instantclient_12_1.zip in /usr/share/dbgis_dev/libs/ ottenendo /usr/share/dbgis_dev/libs/instantclient_12_1
    cd /usr/share/dbgis_dev/libs/instantclient_12_1
    rm libclntsh.so
    ln -s libclntsh.so.12.1 libclntsh.so
    
    scompatto ocilib.zip in /usr/share/dbgis_dev/libs/ ottenendo /usr/share/dbgis_dev/libs/ocilib
    scompatto sha2-1.0.1.zip in /usr/share/dbgis_dev/libs/ ottenendo /usr/share/dbgis_dev/libs/sha2-1.0.1
    scompatto flatbuffers-c-03.zip in /usr/share/dbgis_dev/libs/ ottenendo /usr/share/dbgis_dev/libs/flatbuffers-c-03
    scompatto sqlite.zip in /usr/share/dbgis_dev/libs/ ottenendo /usr/share/dbgis_dev/libs/sqlite
    scompatto ocilib.zip in /usr/share/dbgis_dev/libs/ ottenendo /usr/share/dbgis_dev/libs/ocilib
    scompatto polyclipping.zip in /usr/share/dbgis_dev/libs/ ottenendo /usr/share/dbgis_dev/libs/polyclipping
    scompatto proj-4.8.0.zip in /usr/share/dbgis_dev/libs/ ottenendo /usr/share/dbgis_dev/libs/proj-4.8.0
    scompatto for3d_libs.zip in /usr/share/dbgis_dev/libs/ ottenendo 4 sotto-cartelle
    
    faccio checkout da svn nella cartella dev/libs/ dei progetti:
    svn://192.168.20.18/AGRI/dbgis.alien
    svn://192.168.20.18/AGRI/dbgis_linux
    svn://192.168.20.18/AGRI/dbgis_plugins
    svn://192.168.20.18/AGRI/dbgis_std_config
    svn://192.168.20.18/AGRI/SITIClientV2



    Entrare nella cartella dbgis_dev/dbgis_linux
    
    
    INIZO FASE DI COMPILAZIONE (DEBUG, istruzioni di Bignotti)
    
    cd abaco_cpp_srv/abaco_cpp_srv
    make -e -f  abaco_cpp_srv_dbg.mk all
    cd ..
    cd ..
    
    cd db_driver/db_driver_sqll
    make -e -f  db_driver_sqll_dbg.mk all
    cd ..
    cd ..
    
    cd ocilib_static_lib
    make -e -f  ocilib_static_lib_dbg.mk all
    cd ..
    
    cd db_driver/db_driver_oci
    make -e -f  db_driver_oci_dbg.mk all
    cd ..
    cd ..
    
    cd alien.linux/alien.base
    make -e -f  alien_base_ux_dbg.mk all
    cd ..
    cd ..
    
    cd DbGIS_server_ux
    make -e -f  DbGIS_server_ux_dbg.mk all
    cd ..
    
    cd 3dtk/deploy_3dtk_105r0_x64/GeoGraph/GeoTerrain_StaticLib_PC
    make -e -f [[GeoTerrain]]_StaticLib_PC_dbg.mk all
    cd ..
    cd ..
    cd ..
    cd ..
    
    cd 3dtk/deploy_3dtk_105r0_x64/GeoGraph/Parsing
    make -e -f Parsing_dbg.mk all
    cd ..
    cd ..
    cd ..
    cd ..
    
    cd 3dtk/deploy_3dtk_105r0_x64/3dToolkit/libstubs
    make -e -f libstubs_dbg.mk all
    cd ..
    cd ..
    cd ..
    cd ..
    
    cd 3dtk/deploy_3dtk_105r0_x64/GeoGraph/GeometryStaticLib_PC
    make -e -f [[GeometryStaticLib]]_PC_dbg.mk all
    cd ..
    cd ..
    cd ..
    cd ..
    
    cd 3dtk/deploy_3dtk_105r0_x64/GeoGraph/GMCommonUtility_StaticLib_PC
    make -e -f GMCommonUtility_StaticLib_PC_dbg.mk all
    cd ..
    cd ..
    cd ..
    cd ..
    
    cd 3dtk/deploy_3dtk_105r0_x64/3dToolkit/3dToolkit_prj
    make -e -f 3dtoolkit_dbg.mk all
    cd ..
    cd ..
    cd ..
    cd ..
    
    cd p2_3d
    make -e -f  p2_3d_dbg.mk all
    cd ..
    
    cd p2_gundam
    make -e -f p2_gundam_dbg.mk all
    cd ..
    
    cd p2_lpis_manager
    make -e -f p2_lpis_manager_dbg.mk all
    cd ..
    
    cd p2_suolocert
    make -e -f p2_suolocert_dbg.mk all
    cd ..
    
    cd voltron
    make -e -f voltron_dbg.mk all
    cd ..
    
    Fatto questo troverÃ² i binari in
    /usr/share/dbgis_dev/dbgis_linux/bin



