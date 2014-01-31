== Generazione procedurale di Coverage Textures. ==

[[TOC]]

Allo scopo di fornire una generazione procedurale delle texture a partire da dati vettoriali di classificazione del terreno e' stato creato il processo del Computing Server '''GetProcViewMap''' contenuto nel plugin ProcViewAlgos.dll.

[[Image(proctxt.jpg)]]

=== Caricamento dei dati vettoriali ===
Il caricamento su db (Postgresql, Oracle) dei dati vettoriali classificati (ad esempio: '''ref_comu_D403.shp''' con la classificazione del territorio del Comune di Empoli, scaricabile da http://www.geoflyer.it/trac/gmd/ComputingServer/attachment/wiki/ProcTxt/procedural_txt_sample.rar ) puo' avvenire tramite l' utility ogr2ogr con la stringa seguente:

{{{
ogr2ogr -update -append -f "PostgreSQL" PG:"dbname='ProcTxtDb' host='localhost' port='5432' user='postgres' password='password'" ".\ref_comu_D403.shp" -nlt MULTIPOLYGON -sql "SELECT * FROM ref_comu_D403 " 
}}}



=== Configurazione del processo '''GetProcViewMap''' ===
La creazione in tempo reale delle texture necessita di alcune risorse grafiche per la definizione dei vari materiali, tali risorse devono essere configurate tramite un opportuno XML: '''ProceduralTextureDefs.xml'''
Inoltre si devono configurare i layer da disegnare definiti da:
 * sorgente su db;
 * materiale costitutivo che ne definisce lo stile di disegno;
Tale definizione dei layers e' contenuta nel file: '''ProceduralTextureLayerConfig.xml'''

Il processo '''GetProcViewMapAlgo''' si aspetta di trovare convenzionalmente le risorse di disegno e i suddetti files xml :
 * ProceduralTextureDefs.xml
 * ProceduralTextureLayerConfig.xml

nella cartella '''rsrc''' contenuta nella directory home del ComputingServer ( valore della variabile environment %CS_DLL_DIR%, tipicamente C:\ComputingServer\ )
 
=== File di configurazione di esempio ===
 * [http://www.geoflyer.it/trac/gmd/ComputingServer/attachment/wiki/ProcTxt/ProceduralTextureDefs.xml ProceduralTextureDefs.xml]
 * [http://www.geoflyer.it/trac/gmd/ComputingServer/attachment/wiki/ProcTxt/ProceduralTxtLayerConfig.xml ProceduralTxtLayerConfig.xml]

[ProcTxtConf Istruzioni per la configurazione]

=== Formato della request WPS ===

La generica request WPS ha il formato:

{{{
http://host:port/3draster_deegree-wps/services?
VERSION=1.0.0&
SERVICE=WPS&
REQUEST=Execute&
Identifier=GetProcViewMap&
DataInputs=bbox=1655984,4839808,1656080,4839904;w=384;h=384&
RawDataOutput=BinaryOutput&
where=cod_variet=655
}}}


Con parametri WPS '''bbox''', '''w''', '''h''' che definiscono rispettivamente l'area geografica di rasterizzazionem la width e la height dell'immagine (in formato JPEG) ritornata.
Il parametro '''opzionale''' where consente di definire una condizione SQL per filtrare i vettoriali da utilizzare. Nel semplice esempio sopra visto, solo i vettoriali soddisfacenti il filtro "cod_variet=655" saranno disegnati. Si noti che la condizione "where" e' SQL arbitraria.

Esempio:

{{{
http://95.110.188.243:8084/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=GetProcViewMap&DataInputs=bbox=1655984,4839808,1656080,4839904;
w=384;h=384&RawDataOutput=BinaryOutput
}}}

Nell' applicativo ''Web DbMAP_CsWps'' e' presente una pagina .jsp che maschera il protocollo WPS e simula il protocollo WMS reindirizzando e traducendo le chiamate , in modo da rendere utilizzabile tale servizio WPS a client WMS:

Esempio:
{{{
http://95.110.188.243:8084/DbMAP_CsWps/proxyWmsProcViewWps.jsp?VERSION=1.1.1&STYLES=&REQUEST=GetMap&EXCEPTIONS=application/vnd.ogc.se_inimage&SRS=none&BGCOLOR=0xffffff&TRANSPARENT=TRUE&LAYERS=empoli&FORMAT=image/jpeg&WIDTH=384&HEIGHT=384&BBOX=1655984,4839808,1656080,4839904&serverUrl=http%3A//95.110.188.243%3A8084/3draster_deegree-wps/&refresh=t1381826859434
}}}
