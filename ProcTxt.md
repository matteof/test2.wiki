## Generazione procedurale di Coverage Textures.

(XXX macro: "TOC")

Allo scopo di fornire una generazione procedurale delle texture a partire da dati vettoriali di classificazione del terreno e' stato creato il processo del Computing Server **GetProcViewMap** contenuto nel plugin ProcViewAlgos.dll.

[[attachments/ProcTxt/proctxt.jpg]]

### Caricamento dei dati vettoriali
Il caricamento su db (Postgresql, Oracle) dei dati vettoriali classificati (ad esempio: **ref_comu_D403.shp** con la classificazione del territorio del Comune di Empoli, scaricabile da http://www.geoflyer.it/trac/gmd/ComputingServer/attachment/wiki/ProcTxt/procedural_txt_sample.rar ) puo' avvenire tramite l' utility ogr2ogr con la stringa seguente:


    ogr2ogr -update -append -f "PostgreSQL" PG:"dbname='ProcTxtDb' host='localhost' port='5432' user='postgres' password='password'" ".\ref_comu_D403.shp" -nlt MULTIPOLYGON -sql "SELECT * FROM ref_comu_D403 " 





### Configurazione del processo **GetProcViewMap**
La creazione in tempo reale delle texture necessita di alcune risorse grafiche per la definizione dei vari materiali, tali risorse devono essere configurate tramite un opportuno XML: **ProceduralTextureDefs.xml**
Inoltre si devono configurare i layer da disegnare definiti da:
* sorgente su db;
* materiale costitutivo che ne definisce lo stile di disegno;
Tale definizione dei layers e' contenuta nel file: **ProceduralTextureLayerConfig.xml**

Il processo **GetProcViewMapAlgo** si aspetta di trovare convenzionalmente le risorse di disegno e i suddetti files xml :
* ProceduralTextureDefs.xml
* ProceduralTextureLayerConfig.xml

nella cartella **rsrc** contenuta nella directory home del Computing Server ( valore della variabile environment %CS_DLL_DIR%, tipicamente C:\ComputingServer\ )
 
### File di configurazione di esempio
* [ProceduralTextureDefs.xml](http://www.geoflyer.it/trac/gmd/ComputingServer/attachment/wiki/ProcTxt/ProceduralTextureDefs.xml)
* [ProceduralTxtLayerConfig.xml](http://www.geoflyer.it/trac/gmd/ComputingServer/attachment/wiki/ProcTxt/ProceduralTxtLayerConfig.xml)

[Istruzioni per la configurazione](ProcTxtConf)

### Formato della request WPS

La generica request WPS ha il formato:


    http://host:port/3draster_deegree-wps/services?
    VERSION=1.0.0&
    SERVICE=WPS&
    REQUEST=Execute&
    Identifier=GetProcViewMap&
    [[DataInputs]]=bbox=1655984,4839808,1656080,4839904;w=384;h=384;source=workspace:empoli;paramMap=a:1,b:2;separator=,&
    [[RawDataOutput]]=BinaryOutput


I parametri WPS sono concatenati e separati da ';' a formare il valore del parametro GET *!'DataInputs'* , e sono:
* i parametri obbligatori **bbox*', '''w''', '*h** che definiscono rispettivamente l'area geografica di rasterizzazionem la width e la height dell'immagine (in formato JPEG) ritornata.
* il parametro opzionale **source**, che definisce il layer procedurale da utilizzare. Se omesso viene utilizzato il layer default specificato nel workspace.xml.
* il parametro opzionale WPS **paramMap*' che consente di definire una condizione SQL per filtrare i vettoriali da utilizzare, il parametro opzionale '''separator''' serve a spcificare il formato del valore del parametro '*paramMap**. Ambedue i parametri verranno spiegati nella successiva sezione.

Nell' applicativo *Web DbMAP_CsWps* e' presente una pagina .jsp che maschera il protocollo WPS e simula il protocollo WMS reindirizzando e traducendo le chiamate , in modo da rendere utilizzabile tale servizio WPS a client WMS:

Esempio:

* Empoli:
http://www.geoflyer.it/stoc3/DbMAP_CsWps/view_proc_empoli.jsp?rasterId=workspace:empoli&serverUrl=http://www.geoflyer.it/stoc3/3draster_deegree-wps/&crs=EPSG:3003
* Guidonia:
http://www.geoflyer.it/stoc3/DbMAP_CsWps/view_proc.jsp?serverUrl=http://www.geoflyer.it/stoc3/3draster_deegree-wps/&crs=EPSG:3004

## AdditionalFilterString e i parametri di bind
E' stato introdotto il concetto di AdditionalFilterString, frammento sql da concatenare alla clausola *where* della definizione del layer con parametri di bind a livello di richiesta, tramite il parametro opzionale **paramMap**, che fornisce l'associazione <parametro di bind> = <valore>  da sostituire nella additionalFilterString.

I parametri di bind sono designati nella definizione della additionalFilterString da opportuni placemark della forma: 


    $$nome-parametro$$. 


Esempio:

        <[[VectorDataSources]]>
            <[[VectorSource]] id="REF_COMU_D403" ...  additionalFilterString="AND ($$aa$$ OR COD_VARIET=$$bb$$)">
    ...

In tale esempio: la clausola where sara ' 

    ... where <condizione pre-esistente> AND ($$aa$$ OR COD_VARIET=$$bb$$ )


Una possibile richiesta avra' :


    ...DataInput=...;paramMap=aa:COD_VARIET > 200,bb:30


che si tradurra' in una where completa del tipo:


    ... where <condizione pre-esistente> AND ( COD_VARIET > 200 OR COD_VARIET=30 )


La richiesta wps permette inoltre di specificare la stringa**separator** (opzionale, per default=, ) per definire come la stringa paramMap vada parsata a fornire la mappa dei parametri da sostuire. 
Puo' essere utile se nel valore di qualche parametro compare il carattere ",".
Esempio (si noti che il separator e' la sequenza di caratteri: " ~ ":


    ...DataInput=...;separator= ~ ;paramMap=aa:COD_VARIET in (201,202,203) ~ bb:COD_30


che si tradurra' in :


    ... where <condizione pre-esistente> AND ( COD_VARIET in (201,202,203) OR COD_VARIET=30 )

**separator** non puo' contenere il carattere ":". In caso sia presente viene sollevato l'errore:


    <ows:ExceptionReport xsi:schemaLocation="http://www.opengis.net/ows/1.1 http://schemas.opengis.net/ows/1.1.0/owsExceptionReport.xsd" version="1.1.0">
        <ows:Exception exceptionCode="ComputingServerError">
            <ows:ExceptionText>
                [[GetParam]] error: separator can not contain colon mark ":"
            </ows:ExceptionText>
        </ows:Exception>
    </ows:ExceptionReport>


Inoltre la stringa paramMap NON puo' contenere i caratteri ";" e "@" in quanto gia' utilizzati dal protocollo WPS, ma se fossero necessari nella definizione di paramMap, e' supportato il decoding automatico della paramMap da *base64'' (nella codifca ''base64* non compare il carattere ":").
Ad esempio sarebbe accettabile che la precedente richiesta WPS venissa modificata nel modo seguente :


    ...DataInput=...;separator= ~ ;paramMap=YWE6Q09EX1ZBUklFVCBpbiAoMjAxLDIwMiwyMDMpIH4gYmI6Q09EXzMw


siccome nella stringa valore di *paramMap* non compare il carattere ":", il servizio deduce che questa e' la forma base64-encodata di **aa:COD_VARIET in (201,202,203) ~ bb:COD_30**.
Nel caso il decoding fallisca viene sollevato un errore OWS:


    <ows:ExceptionReport xsi:schemaLocation="http://www.opengis.net/ows/1.1 http://schemas.opengis.net/ows/1.1.0/owsExceptionReport.xsd" version="1.1.0">
        <ows:Exception exceptionCode="ComputingServerError">
            <ows:ExceptionText>
                [[GetParam]] error: paramMap base64 decoding failed
            </ows:ExceptionText>
        </ows:Exception>
    </ows:ExceptionReport>

* l' **additionalFilterString** e' specificabile a livello di VectorSource, nell' xml di configurazione del layer: questo significa che i layer che abbisognano della STESSA'additionalFilterString devono usare lo STESSO VectorSource. Indicativamente una possibile configurazione potra' essere: un VectorSource SENZA additionalFilterString e uno o piu' VectorSource con la propria additionalFilterString.
* se **additionalFilterString** e' malformata, ad esmepio perche' i placemark sono mal scritti, la richiesta di visualizzazione fallisce:

    <ows:ExceptionReport xsi:schemaLocation="http://www.opengis.net/ows/1.1 http://schemas.opengis.net/ows/1.1.0/owsExceptionReport.xsd" version="1.1.0">
        <ows:Exception exceptionCode="ComputingServerError">
            <ows:ExceptionText>
                [[GenericErr]] Additional filter string error: No matching token delimiter "$$"
            </ows:ExceptionText>
        </ows:Exception>
    </ows:ExceptionReport>
* se l'associazione non avviene perche' il parametro non e' passato: si visualizza come se **additionalFilterString** NON ci fosse.
* se nella **paramMap** un certo parametro viene associato  piu' volte, solo la prima occorrenza di associazione viene considerata.

## Screenshots di esempio
### Linee ferroviarie
[[attachments/ProcTxt/ferrovie.jpg]]
* [Esempio di generazione procedurale](attachments/ProcTxt/proctxt.jpg)
* [procedural_txt_sample.rar](attachments/ProcTxt/procedural_txt_sample.rar)
* [ProceduralTxtLayerConfig.xml](attachments/ProcTxt/ProceduralTxtLayerConfig.xml)
* [ProceduralTextureDefs.xml](attachments/ProcTxt/ProceduralTextureDefs.xml)
* [ferrovie.jpg](attachments/ProcTxt/ferrovie.jpg)