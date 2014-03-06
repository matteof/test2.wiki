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

== AdditionalFilterString e i parametri di bind ==
E' stato introdotto il concetto di AdditionalFilterString, frammento sql da concatenare alla clausola where della definizione del layer con parametri liberi sostuitibili a livello di richiesta, tramite il parametro opzionale '''paramMap''', che fornisce l'associazione <parametro di bind> = <valore>  da sostituire nella additionalFilterString.

I parametri liberi sono designati nella definizione della additionalFilterString da opportuni placemark della forma: 

{{{
$$nome-parametro$$. 
}}}

Esempio:
{{{
VectorDataSources>
		<VectorSource id="REF_COMU_D403" ...  additionalFilterString="AND ($$aa$$ OR COD_VARIET=$$bb$$)">
...
}}}
In tale esempio: la clausola where sara ' 
{{{
... where <condizione pre-esistente> AND ($$aa$$ OR COD_VARIET=$$bb$$ )
}}}
Una possibile richiesta avra' 

{{{
...DataInput=...;paramMap=aa:COD_VARIET > 200,bb:30
}}}

che si tradurra' in una where completa del tipo:

{{{
... where <condizione pre-esistente> AND ( COD_VARIET > 200 OR COD_VARIET=30 )
}}}

La richiesta wps permette inoltre di specificare la stringa'''separator''' (opzionale, per default=, ) per definire come la stringa paramMap vada parsata a fornire la mappa dei parametri da sostuire. 
Puo' essere utile se nel valore di qualche parametro compare il carattere ",".
Esempio (si noti che il separator e' la sequenza di caratteri: " ~ ":

{{{
...DataInput=...;separator= ~ ;paramMap=aa:COD_VARIET in (201,202,203) ~ bb:COD_30
}}}

che si tradurra' in :

{{{
... where <condizione pre-esistente> AND ( COD_VARIET in (201,202,203) OR COD_VARIET=30 )
}}}

'''separator''' non puo' contnere il carattere ":".

Complessivamente la stringa paramMap NON puo' contenere i caratteri ";" e "@" in quanto gia' utilizzati dal protocollo WPS.
Se fossero necessari e' supportato il decoding automatico della paramMap da ''base64'' (nella codifca ''base64' non compare il carattere ":")

ad esempio sarebbe accettabile un richiesta WPS con :

{{{
...DataInput=...;separator= ~ ;paramMap=YWE6Q09EX1ZBUklFVCBpbiAoMjAxLDIwMiwyMDMpIH4gYmI6Q09EXzMw
}}}

siccome nella paramMap non compare il carattere ":", il servizio deduce che questa e' la forma base64-encodata di '''aa:COD_VARIET in (201,202,203) ~ bb:COD_30'''.
Nel caso il deconding fallisca viene sollevato un errore OWS:

{{{
<ows:ExceptionReport xsi:schemaLocation="http://www.opengis.net/ows/1.1 http://schemas.opengis.net/ows/1.1.0/owsExceptionReport.xsd" version="1.1.0"><ows:Exception exceptionCode="ComputingServerError"><ows:ExceptionText>GetParam error: paramMap base64 decoding failed</ows:ExceptionText></ows:Exception></ows:ExceptionReport>
}}}

* l' '''additionalFilterString''' e' specificabile a livello di VectorSource, nell' xml di configurazione del layer: questo significa che i layer che abbisognano della STESSA'additionalFilterString devono usare lo STESSO VectorSource. Indicativamente una possibile configurazione potra' essere: un VectorSource SENZA additionalFilterString e uno o piu' VectorSource con la propria additionalFilterString.
*se '''additionalFilterString'''e' malformata la visualizzazione fallisce:
*se il bind non avviene perche' il parametro non e' passato: si visualizza come se '''additionalFilterString'''NON ci fosse.



 l'additionalFilterString può avere più bind?
 esempio appena provato:
 additionalFilterString="AND (cod_variet=$$aa$$) OR $$bb$$"
 ci sono due parametri di bind
 bb
 una possibile richiesta avrebbe :
 si
 paramMap=aa:30,bb:cod_variet<>666 and cod_variet<=320
 dove avverrebe il bind in modo tale che:
 additionalFilterString="AND (cod_variet=30) OR cod_variet<>666 and cod_variet<=320"
 per esemplificare.
 questa additionalFilterString va ad appendere la query essistente per TUTTI i layer dentro lo stesso  VectorSource

<<< paramMap=aa=30,bb:cod_variet<>666 and cod_variet<=320
 sta dento DataInput
 si
 l'ho scritto a mano
 corretto
 paramMap=aa:30,bb:cod_variet<>666 and cod_variet<=320
 no
 viene usata solo la prima occorrenza
 forse non ho capito
 aspetta
 credo di avere frainteso
 cioe' $$a==30$$ OR $$a$$=15
 
temevo che tu volessi indicare la stessa variabile aa
 bindata ad un vector source in un modo
 e ad un altro vectorsource in un altro
 questo non si puo'
 a valori diversi competono bind diversi
 ok, scusami per il malinteso di prima
 se il valore della data e' lo stesso
 (si' se il valore delle date e' diverso)
quello che volevo dire e':
data:xxx,data:yyy
non va bene.