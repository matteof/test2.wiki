# Algoritmi specifici per la Turchia
(XXX macro: "TOC")

## Servizio di calcolo **VistaVerify**
L'algoritmo di calcolo verifica la sovrapposizione longitudinale e trasversale, al fine di valutare la bontà del piano di volo. Le foto che violano i requisiti di sovrapposizione devono venire notificate.

[[attachments/VistaVerify/photo_overlaps.jpg]]

Le verifiche consistono in:
* **verifica longitudinale**, ossia tra foto contigue. Si verifica che un campione dei punti di bordo di una immagine A sia contenuto all'interno dell'immagine contigua  B e ad una distanza in pixel non inferiore alla percentuale stabilita (SL) della larghezza della foto dal bordo dell'immagine B. In particolare, tale verifica consiste nel trasformare il campione di pixel lungo il bordo della  foto A in coordinate cartografiche, ritrasformare tali punti cartografici in pixel di immagine B e verificare che tali pixel di A-in-B siano contenuti nella foto B in modo tale che la distanza  dal bordo di B contenuto in A non sia inferiore alla suddetta soglia SL;  analogamente per i pixel sul bordo di B;  le verifiche fallite vengono registrate nella tabella delle anomalie;

* **verifica trasversale**, ossia  tra strisciate adiacenti. Individuate le strisciate (a cui sarà assegnato un identificativo), siano quindi U e D due strisciate adiacenti, allora ciascuna foto A della strisciata U dovrà avere una sovrapposizione non inferiore alla soglia stabilita ST con le foto ad essa limitrofe della strisciata D; analogamente per le foto di D verso la strisciata U. Le foto che non soddisfano la mutua sovrapposizione vengono segnalate.


L'operazione di verifica produrrà in output:
  * **tabella dei footprint*': contiene per ciascuna foto il footprint  cartografico calcolato e l'id della foto; durante la verifica trasversale,  per ciascuna foto di una strisciata si cercano in tale tabella le foto limitrofe della strisciata adiacente; inoltre nella tabella dei footprint viene anche registrata la '*Ground Sample Distance** calcolata sul footprint;
  * **tabella delle intersezioni**: contiene le intersezioni geometriche dei footprint delle foto contigue e delle foto di strip adiacenti;
  * **tabella delle anomalie**: vi vengono segnalati i casi di mancato match tra due foto A e b, siano esse contigue oppure tra foto di strip adiacenti; ogni record e' composto da: 
    * un attributo geometrico (multipoint) contenente i punti che non rispettano il vincolo di sovrapposizione;
    * Id delle foto A;
    * Id della foto B;
    * tipo della anomalia (verifica di sovrapposizione fallita, angolazioni eccessive):
      * "l" : anomalia di insufficiente sovrapposizione longitudinale ( parametro coinvolto: **LongitudinalThreshold** );
      * "t" : anomalia di insufficiente sovrapposizione trasversale  ( parametro coinvolto: **TransversalThreshold** );
      * "tb" : anomalia trasversale di bordo, ossia anomalia di sovarpposizione trasversale che occorre per i punti di verifica nelle parti non coperte delle immagini al bordo del blocco; puo' non indicare una vera patologia se il punto e' sul bordo del footprint del blocco;
      * "s" : anomalia di strip, ossia una foto risulta avere una orientamento eccessivamente angolato rispetto alla direzione media della strip ( parametro coinvolto: **StripBearingTolerance** );;

## Parametri
* **source** : identificativo della DEM da utilizzare nel calcolo; deve essere definito nel workspace;
* **options** (opzionale): se vale *onlyfootprints*, il processo si limita a calcolare i footprints; altrimenti viene effettuato il calcolo completo di verifica longitudinale e trasversale;
* **flightPlanId** : valore dell'attributo utilizzato per filtrare un sottoinsieme della tabella delle foto da processare; possono essere processati piu' blocchi (con gli identificativi separati da virgola), ogni blocco viene processato separatamente;
* **inputFile** : path del file vista_config.xml da utilizzare per il calcolo; nel file vista_config.xml devono essere specificati gli input del calcolo e l'ubicazione degli output;


## Esempio

    http://5.249.135.43:8084/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&
    REQUEST=Execute&
    Identifier=VistaVerify&
    [[DataInputs]]=source=aster_turchia_tm42;options=notonlyFootPrints;flightPlanId=FP_UCXp_Block_K1,FP_UCXp_Block_K2,FP_UCXp_Block_K3;inputFile=D:/servers/computing_server/conf/vista/vista_config_tm42.xml&
    rawdataoutput=rawvalue

dove i parametri WPS sono:

* source=aster_turchia_tm42  : la dem da usare e' aster_turchia_tm42;
* options=notonlyFootPrints : viene effettuato il calcolo completo ossia footprints + verifiche sovrapposizioni;
* flightPlanId=FP_UCXp_Block_K1,FP_UCXp_Block_K2,FP_UCXp_Block_K3 : devono essere processati i blocchi : 
   * FP_UCXp_Block_K1
   * FP_UCXp_Block_K2
   * FP_UCXp_Block_K3
* inputFile=D:/servers/computing_server/conf/vista/vista_config_tm42.xml : indica il file vista_config_tm42.xml da impiegare 
 
## File di configurazione : vista_config.xml
Il calcolo necessita di un file di configurazione  ( tipicamente chiamato vista_config.xml) contenente i parametri necessari per il calcolo.
nel seguito verranno enumerati e descritti

### Formato dati di input
* **PhotoIdFormat*'  specifica il formato dei dati nella tabella delle photos '*(NON MODIFICARE!)**;

### Camera
* **UseCamerasXml** path del file dove sono specificate le informazioni delle camere;
* **TableCameraParams** tabella da impiegare per il reperimento delle informazioni delle camera; e' usato solo se non specificato *UseCamerasXml*;
### Tabelle input e output
* **DbConnectionInfo ** specifica la connessione al Database dove sono presenti le tabelle di input e output;
* **TablePhotos** : tabella di input contente le foto da processare;
* **TableFootprints*' : tabella di output dei footprints prodotti e delle relative '*Ground Sample Distances** calcolate;
* **TableStrips** : tabella di output delle strips ottenute per unione geometrica dei footprints con identico strip id;
* **TableFlightPlans** : tabella di output del flghtplan ottenuto per unione geometrica delle strip;
* **TableIntersections** : tabella di output contenente le intersezioni tra i footprint;
* **TableAnomalies** : tabella di output contenente le anomalie trovate nelle operazioni di verifica longitudinale e trasversale;
* **TableUncheckeds*' : tabella delle intersezioni non effettuate a causa dell' angolo eccessivo (superiore alla soglia angolare definita da '*StripBearingTolerance**, vedi sotto) tra le strips;
### Parametri per il calcolo nel file vista_config.xml

* **LongitudinalThreshold** : soglia di sovrapposizione longitudinale (percentuale);
* **TransversalThreshold** : soglia di sovrapposizione trasversale (percentuale);
* **GsdPointCount** : numero di punti per lato per il calcolo del GSD;
* **GsdSideFraction** : frazione del lato utilizzata dal calcolo del GSD;
* **BorderPointCount** : numero di punti sul bordo per il calcolo della verifica;
* **BorderSideFraction** :  : frazione del bordo punti sul bordo per il calcolo della verifica;
* **StripBearingTolerance** : angolo in gradi che definisce la soglia oltre la quale non viene effettuata la verifica trasversale tra due strips perche' aventi angolazione muta  eccessiva.

### Parametri per il parsing della tabella
* **Field** :  gli attributi *name'' e ''remap'' consentono di rimappare un certo attributo, definito da ''remap'' nella tabella Photos di input in quello riconsociuto dal calcolo, di nome ''name*.
Gli attributi  riconosciuti sono:
* *omega, phi, kappa* orientazione della camera;
* *cameralon'', ''cameralat* longitudine e latitudine della camera;
* *alt* altezza della camera (ellissoidica oppure ortometrica, dipendentemente dalla DEM usata )
* *gid* identificativo della foto;
* *camerax'', ''cameray* : x e y della camera in coordinate cartografiche


esempio di remap :

    	<Field name="omega" remap="roll"/>
    	<Field name="phi" remap="pitch"/>
    	<Field name="kappa" remap="heading"/>
    	<Field name="cameralon" remap="longitude"/>
    	<Field name="cameralat" remap="latitude"/>
    	<Field name="alt" remap="elliheight"/>
    	<Field name="gid" remap="imageid"/>



### Remap per utilizzare punti in ingresso in coordinate TMxx

Supponendo utilizzare tabella di punti di input aventi nei campi "EASTING" e "NORTHING" la x e la y in coordinate nello stesso sistema della DEM di calcolo dei punti, il frammento di configurazione del remap sarebbe:

    ...
        <Field name="cameralon" remap="0"/>
        <Field name="cameralat" remap="0"/>
        <Field name="camerax" remap="EASTING"/>
        <Field name="cameray" remap="NORTHING"/>
    ...


analogamente se i campi fossero X e Y in coordinate Tmxx si avrebbe :


    ...
        <Field name="cameralon" remap="0"/>
        <Field name="cameralat" remap="0"/>
        <Field name="camerax" remap="X"/>
        <Field name="cameray" remap="Y"/>
    ...


### Remap per utilizzare punti in ingresso lat/long
Se si desidera utilizzare punti in input in EPSG 4326 il frammento risulta essere il seguente:


    ...
        <Field name="cameralon" remap="cameralon"/>
        <Field name="cameralat" remap="cameralat"/>
    ...


In ogni caso i punti in ingresso verrebbero riproiettati nel sistema TMxx della DEM e i calcoli produrrebero risultati nello stesso sistema di coordinate Tmxx nelle tabelle di output :

* AERIAL_INTERSECTIONS_TMxx
* AERIAL_ANOMALIES_TMxx
* AERIAL_FOOTPRINTS_TMxx
* AERIAL_STRIPS_TMxx
* AERIAL_FLIGHTPLANS_TMxx
* AERIAL_UNCHECKEDS_TMxx

### Esempio di file vista_config.xml

    <?xml version="1.0" encoding="UTF-8"?>
    <[[VistaConfig]]>
    	<[[PhotoIdFormat]]>fugro_ccsssiiii_degree_heading</PhotoIdFormat>
    	<[[TableCameraParams]]>camera_params</TableCameraParams>
    	<[[TablePhotos]]>AERIAL_PHOTOS</TablePhotos>
    
    	<[[TableIntersections]]>AERIAL_INTERSECTIONS_TM42</TableIntersections>
    	<[[TableAnomalies]]>AERIAL_ANOMALIES_TM42</TableAnomalies>
    	<[[TableFootprints]]>AERIAL_FOOTPRINTS_TM42</TableFootprints>
    	<[[TableStrips]]>AERIAL_STRIPS_TM42</TableStrips>
    	<[[TableFlightPlans]]>AERIAL_FLIGHTPLANS_TM42</TableFlightPlans>
    	<[[TableUncheckeds]]>AERIAL_UNCHECKEDS_TM42</TableUncheckeds>
    		
    	<[[UseCamerasXml]]>./Cameras.xml</UseCamerasXml>
    	<[[DbConnectionInfo]] id="fugro_aero" format="Oracle" name="" host="5.249.135.43" port="1521" databaseName="ZZZZZZZ" user="YYYYY" password="XXXXXXXXX"/>
    	<[[LongitudinalThreshold]]>0.55</LongitudinalThreshold>
    	<[[TransversalThreshold]]>0.20</TransversalThreshold>	
    
    	<[[GsdPointCount]]>5</GsdPointCount>
    	<[[GsdSideFraction]]>.7</GsdSideFraction>
    	<[[BorderPointCount]]>5</BorderPointCount>
    	<[[BorderSideFraction]]>.8</BorderSideFraction>
    	<[[StripBearingTolerance]]>5</StripBearingTolerance>
    
    	<Field name="omega" remap="roll"/>
    	<Field name="phi" remap="pitch"/>
    	<Field name="kappa" remap="heading"/>
    	<Field name="cameralon" remap="longitude"/>
    	<Field name="cameralat" remap="latitude"/>
    	<Field name="alt" remap="elliheight"/>
    	<Field name="gid" remap="imageid"/>
    </VistaConfig>


### Esempio di calcolo
[512px)]([Image(esempio_B6.jpg,)]

Punti di camera delle foto del volo effettuato B6_EO : tabella di input AERIAL_PHOTOS

[512px)]([Image(fp_b6.jpg,)]

Footprint ricavati dai parametri camera e dai punti B6_EO  : tabella di output AERIAL_FOOTPRINTS

[512px)]([Image(intersections.jpg,)]

Intersezioni dei Footprint adiacenti : tabella di output AERIAL_INTERSECTIONS

[512px)]([Image(strips.png,)]

Strips ricavate dai footprints :  : tabella di output AERIAL_STRIPS

[512px)]([Image(union.png,)]

Unione del blocco : : tabella di output AERIAL_FLIGHTPLAN

[512px)]([Image(uncheckeds.png,)]

Segnalazione di foto eccessivamente orientate (si noti la piccola strip orientata circa ad angolo retto rispetto alle altre). In tali casi il check trasversale non viene effettuato e viene segnalato il centroide del segmento che congiunge i centri delle foto eccessivamente angolate, inoltre ad esso viene associato l'id delle due foto. In tal modo l'ubicazione del mancato check e' approssimativamente riconoscibile per ispezione visiva. Tabella di input AERIAL_UNCHECKEDS

[512px)]([Image(anomalies.jpg,)]

Anomalie segnalate di tipo "l" e "tb" :  : tabella di output AERIAL_ANOMALIES
 
## Servizio di Importazione **ImportShapeToTable**

Il servizio **ImportShapeToTable*' ha lo scopo di caricare un file di tipo shapefile oppure di tipo testuale CSV in una tabella designata in modo da poterla utilizzare con '*VistaVerify**. Gli attributi dei record nel file vengono copiati negli attributi con lo stesso nome sulla tabella destinazione.
Il file di testo puo' avere una riga di header (ossia al piu' una riga non parsabile), che viene saltata se presente.
La separazione delle colonne e' data dallo tabulazione oppure dalla virgola.

Il formato dei file testuali ammessi e' il seguente:
`IMAGEID X Y ELLIHEIGHT OMEGA PHI KAPPA`

Il campo IMAGEID preso dalla colonna 0, puo' essere nelle seguenti forme:
   * blocco(carattere+cifra)_camera(2cifre)_strip(3cifre)_numerofoto(5cifre), dove il separatore e' l'underscore;
   * blocco(carattere+cifra)camera(2cifre)strip(3cifre)immagineId(5cifre) senza separatore;
   * camera(2cifre)strip(3cifre)numerofoto(5cifre) senza separtaore.

Esso viene tradotto nella stringa di dieci caratteri di formato seguente CCSSSIIIII, ossia camera(2cifre)strip(3cifre)immagineId(5cifre).
Questa stringa viene scritta nel campo IMAGEID della tabella destinazione.

La x e la y della geometria, ottenute dalle colonne 1 e 2, vengono scritte oltre che nella geometria, nelle colonne della tabella destinazione, se presenti:
* X,Y
* LONGITUDE,LATITUDE (vengono considerati in gradi e scritti nella tabella destinazione solo se minori in valore assoluto di 360 e 180 rispettivamente )

La Z (oosia la colonna ELLIHEIGHT) e' presa dalla colonna 3 e viene scritta nell'attributo ELLIHEIGHT se esiste e/o nell'attributo HEIGHT se esiste della tabella destinazione ( che contiene l'altezza ellissoidica ).
I valori OMEGA, PHI, KAPPA (presi dalle colonne 4,5,6 ) vengono scritti nei campi della tabella destinazione ROLL, PITCH, HEADING se esistono e/o OMEGA,PHI,KAPPA se esistono.
Il valore del parametro *flightPlanId* viene scritto come attributo FLIGHT_PLAN_ID  in tutti i record importati nella tabella destinazione. Se non valorizzato, viene assegnato il valore del nome del file importato (che viene anche scritto nell campo PREFIX).
Si ricorda che *flightPlanId* e' il campo da utilizzare per filtrare i blocchi durante il calcolo **Vistaverify**.

### Esempio
Un possibile esempio e' il seguente ( si noti che in tal caso le colonne sono separate da comma (,) ):

    I4_04_01_00001,502305.682,4316475.912,6157.065,0.0629,0.2806,179.3157                       
    I4_04_01_00002,500945.680,4316465.415,6123.414,0.0417,0.2784,179.7107                              
    I4_04_01_00003,499585.227,4316482.864,6120.676,0.0633,0.2870,177.5122                      
    I4_04_01_00004,498238.609,4316515.660,6129.197,0.0683,0.2739,178.7671                      
    I4_04_01_00005,496903.004,4316523.918,6131.985,0.0457,0.2778,179.8167                       
    I4_04_01_00006,495566.901,4316492.938,6159.971,-0.5713,-0.5704,-179.9053              
    I4_04_01_00007,494222.196,4316522.851,6153.833,0.0561,0.2803,177.2931                               
    I4_04_01_00008,492877.342,4316556.943,6151.378,0.0635,0.2882,178.2094                      
    I4_04_01_00009,491468.194,4316586.684,6137.364,0.0669,0.2911,178.9096                       
    I4_04_01_00010,490049.621,4316592.368,6142.968,0.0592,0.2850,179.4058                      
    I4_04_01_00011,488654.383,4316586.623,6144.690,0.0707,0.2768,179.5255                       
    I4_04_01_00012,487280.993,4316588.167,6145.457,0.0360,0.2977,179.3488                              
    I4_04_01_00013,485911.184,4316602.605,6145.820,0.0637,0.2844,178.0896                       
    I4_04_01_00014,484542.825,4316633.021,6145.436,0.0692,0.2733,177.9569                       
    I4_04_01_00015,483146.838,4316658.313,6147.365,0.0658,0.2775,179.2265         


Una richiesta di importazione puo' essere la seguente, dove all'attributo FLIGHT_PLAN_ID viene assegnato il valore "mio_blockid":


    http://localhost:8084/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=ImportShapeToTable&DataInputs=flightPlanId=mio_block_id;source=F:\I4_EO.txt;destTable=AERIAL_PHOTOS&rawdataoutput=rawsuccess



    File: I4_EO imported : 4801


## Servizio di Importazione **ImportShapesToTable**
Opzionalmente e' possibile importare una intera directory di shapefiles in una tabella destinazione, in tal caso il PREFIX e il FLIGHT_PLAN_ID coincidono con il nome del file importato. Inoltre non e' possibile importare files di testo.

## Appendice : associazione blocchi/ fusi Turef

||# **Block*'||# '*Turef Zone**||
||AB  ||  27 	||
||CD  ||  30    ||
||EF  ||  33    ||
||GH  ||  36    ||
||IJ  ||  39    ||
||KL  ||  42    ||
||M   ||  45    ||

* [photo_overlaps.jpg](attachments/VistaVerify/photo_overlaps.jpg)
* [esempio_B6.jpg](attachments/VistaVerify/esempio_B6.jpg)
* [fp_b6.jpg](attachments/VistaVerify/fp_b6.jpg)
* [strips.png](attachments/VistaVerify/strips.png)
* [union.png](attachments/VistaVerify/union.png)
* [uncheckeds.png](attachments/VistaVerify/uncheckeds.png)
* [anomalies.jpg](attachments/VistaVerify/anomalies.jpg)
* [intersections.jpg](attachments/VistaVerify/intersections.jpg)