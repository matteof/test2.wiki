= Algoritmi specifici per la !Turchia =
[[TOC]]

== Servizio di calcolo '''!VistaVerify''' ==
L'algoritmo di calcolo verifica la sovrapposizione longitudinale e trasversale, al fine di valutare la bontà del piano di volo. Le foto che violano i requisiti di sovrapposizione devono venire notificate.

[[Image(photo_overlaps.jpg)]]

Le verifiche consistono in:
 * '''verifica longitudinale''', ossia tra foto contigue. Si verifica che un campione dei punti di bordo di una immagine A sia contenuto all'interno dell'immagine contigua  B e ad una distanza in pixel non inferiore alla percentuale stabilita (SL) della larghezza della foto dal bordo dell'immagine B. In particolare, tale verifica consiste nel trasformare il campione di pixel lungo il bordo della  foto A in coordinate cartografiche, ritrasformare tali punti cartografici in pixel di immagine B e verificare che tali pixel di A-in-B siano contenuti nella foto B in modo tale che la distanza  dal bordo di B contenuto in A non sia inferiore alla suddetta soglia SL;  analogamente per i pixel sul bordo di B;  le verifiche fallite vengono registrate nella tabella delle anomalie;

 * '''verifica trasversale''', ossia  tra strisciate adiacenti. Individuate le strisciate (a cui sarà assegnato un identificativo), siano quindi U e D due strisciate adiacenti, allora ciascuna foto A della strisciata U dovrà avere una sovrapposizione non inferiore alla soglia stabilita ST con le foto ad essa limitrofe della strisciata D; analogamente per le foto di D verso la strisciata U. Le foto che non soddisfano la mutua sovrapposizione vengono segnalate.


L'operazione di verifica produrrà in output:
  * tabella dei footprint: contiene per ciascuna foto il footprint  cartografico calcolato e l'id della foto; durante la verifica trasversale,  per ciascuna foto di una strisciata si cercano in tale tabella le foto limitrofe della strisciata adiacente;
  * tabella delle intersezioni: contiene le intersezioni geometriche dei footprint delle foto contigue e delle foto di strip adiacenti;
  * tabella delle anomalie: vi vengono segnalati i casi di mancato match tra due foto A e b, siano esse contigue oppure tra foto di strip adiacenti; ogni record e' composto da: 
    * un attributo geometrico (multipoint) contenente i punti che non rispettano il vincolo di sovrapposizione;
    * Id delle foto A;
    * Id della foto B;
    * tipo della verifica di sovrapposizione (longitudinale/trasversale).


== Parametri ==
 * '''source''' : identificativo della DEM da utilizzare nel calcolo; deve essere definito nel workspace;
 * '''options''' (opzionale): se vale ''onlyfootprints'', il processo si limita a calcolare i footprints; altrimenti viene effettuato il calcolo completo di verifica longitudinale e trasversale;
 * '''flightPlanId''' : valore dell'attributo utilizzato per filtrare un sottoinsieme della tabella delle foto da processare; possono essere processati piu' blocchi (con gli identificativi separati da virgola), ogni blocco viene processato separatamente;
 * '''inputFile''' : path del file vista_config.xml da utilizzare per il calcolo; nel file vista_config.xml devono essere specificati gli input del calcolo e l'ubicazione degli output;


== Esempio ==
{{{
http://5.249.135.43:8084/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&
REQUEST=Execute&
Identifier=VistaVerify&
DataInputs=source=aster_turchia_tm42;options=notonlyFootPrints;flightPlanId=FP_UCXp_Block_K1,FP_UCXp_Block_K2,FP_UCXp_Block_K3;inputFile=D:/servers/computing_server/conf/vista/vista_config_tm42.xml&
rawdataoutput=rawvalue
}}}
dove i parametri WPS sono:

 * source=aster_turchia_tm42  : la dem da usare e' aster_turchia_tm42;
 * options=notonlyFootPrints : viene effettuato il calcolo completo ossia footprints + verifiche sovrapposizioni;
 * flightPlanId=FP_UCXp_Block_K1,FP_UCXp_Block_K2,FP_UCXp_Block_K3 : devono essere processati i blocchi : 
   * FP_UCXp_Block_K1
   * FP_UCXp_Block_K2
   * FP_UCXp_Block_K3
 * inputFile=D:/servers/computing_server/conf/vista/vista_config_tm42.xml : indica il file vista_config_tm42.xml da impiegare 
 
== File di configurazione : vista_config.xml ==
Il calcolo necessita di un file di configurazione  ( tipicamente chiamato vista_config.xml) contenente i parametri necessari per il calcolo.
nel seguito verranno enumerati e descritti

=== Formato dati di input ===
 * '''!PhotoIdFormat'''  specifica il formato dei dati nella tabella delle photos '''(NON MODIFICARE!)''';

=== Camera ===
 * '''!UseCamerasXml''' path del file dove sono specificate le informazioni delle camere;
 * '''!TableCameraParams''' tabella da impiegare per il reperimento delle informazioni delle camera; e' usato solo se non specificato ''UseCamerasXml'';
=== Tabelle input e output ===
 * '''!DbConnectionInfo ''' specifica la connessione al Database dove sono presenti le tabelle di input e output;
 * '''!TablePhotos''' : tabella di input contente le foto da processare;
 * '''!TableFootprints''' : tabella di output dei footprints prodotti e delle relative '''Ground Sample Distances''' calcolate;
 * '''!TableStrips''' : tabella di output delle strips ottenute per unione geometrica dei footprints con identico strip id;
 * '''!TableFlightPlans''' : tabella di output del flghtplan ottenuto per unione geometrica delle strip;
 * '''!TableIntersections''' : tabella di output contenente le intersezioni tra i footprint;
 * '''!TableAnomalies''' : tabella di output contenente le anomalie trovate nelle operazioni di verifica longitudinale e trasversale;
 * '''!TableUncheckeds''' : tabella delle intersezioni non effettuate a causa dell' angolo eccessivo (superiore alla soglia angolare definita da '''StripBearingTolerance''', vedi sotto) tra le strips;
=== Parametri per il calcolo ===

 * '''!LongitudinalThreshold''' : soglia di sovrapposizione longitudinale (percentuale);
 * '''!TransversalThreshold''' : soglia di sovrapposizione trasversale (percentuale);
 * '''!GsdPointCount''' : numero di punti per lato per il calcolo del GSD;
 * '''!GsdSideFraction''' : frazione del lato utilizzata dal calcolo del GSD;
 * '''!BorderPointCount''' : numero di punti sul bordo per il calcolo della verifica;
 * '''!BorderSideFraction''' :  : frazione del bordo punti sul bordo per il calcolo della verifica;
 * '''!StripBearingTolerance''' : angolo in gradi che definisce la soglia oltre la quale non viene effettuata la verifica trasversale tra due strips perche' aventi angolazione muta  eccessiva.

=== Parametri per il parsing della tabella ===
 * '''Field''' :  gli attributi ''name'' e ''remap'' consentono di rimappare un certo attributo, definito da ''remap'' nella tabella Photos di input in quello riconsociuto dal calcolo, di nome ''name''.
Gli attributi  riconosciuti sono:
 * ''omega, phi, kappa'' orientazione della camera;
 * ''cameralon'', ''cameralat'' longitudine e latitudine della camera;
 * ''alt'' altezza della camera (ellissoidica oppure ortometrica, dipendentemente dalla DEM usata )
 * ''gid'' identificativo della foto;
 * ''camerax'', ''cameray'' : x e y della camera in coordinate cartografiche


esempio di remap :
{{{
	<Field name="omega" remap="roll"/>
	<Field name="phi" remap="pitch"/>
	<Field name="kappa" remap="heading"/>
	<Field name="cameralon" remap="longitude"/>
	<Field name="cameralat" remap="latitude"/>
	<Field name="alt" remap="elliheight"/>
	<Field name="gid" remap="imageid"/>
}}}


=== Esempio ===
{{{
<?xml version="1.0" encoding="UTF-8"?>
<VistaConfig>
	<PhotoIdFormat>fugro_ccsssiiii_degree_heading</PhotoIdFormat>
	<TableCameraParams>camera_params</TableCameraParams>
	<TablePhotos>AERIAL_PHOTOS</TablePhotos>

	<TableIntersections>AERIAL_INTERSECTIONS_TM42</TableIntersections>
	<TableAnomalies>AERIAL_ANOMALIES_TM42</TableAnomalies>
	<TableFootprints>AERIAL_FOOTPRINTS_TM42</TableFootprints>
	<TableStrips>AERIAL_STRIPS_TM42</TableStrips>
	<TableFlightPlans>AERIAL_FLIGHTPLANS_TM42</TableFlightPlans>
	<TableUncheckeds>AERIAL_UNCHECKEDS_TM42</TableUncheckeds>
		
	<UseCamerasXml>./Cameras.xml</UseCamerasXml>
	<DbConnectionInfo id="fugro_aero" format="Oracle" name="" host="5.249.135.43" port="1521" databaseName="ZZZZZZZ" user="YYYYY" password="XXXXXXXXX"/>
	<LongitudinalThreshold>0.55</LongitudinalThreshold>
	<TransversalThreshold>0.20</TransversalThreshold>	

	<GsdPointCount>5</GsdPointCount>
	<GsdSideFraction>.7</GsdSideFraction>
	<BorderPointCount>5</BorderPointCount>
	<BorderSideFraction>.8</BorderSideFraction>
	<StripBearingTolerance>5</StripBearingTolerance>

	<Field name="omega" remap="roll"/>
	<Field name="phi" remap="pitch"/>
	<Field name="kappa" remap="heading"/>
	<Field name="cameralon" remap="longitude"/>
	<Field name="cameralat" remap="latitude"/>
	<Field name="alt" remap="elliheight"/>
	<Field name="gid" remap="imageid"/>
</VistaConfig>

}}}


== Servizio di Importazione '''!ImportShapeToTable''' ==

Il servizio '''ImportShapeToTable''' carica files :
* shapefiles
* file textuali 
nella tabella designata. Gli attributi dei record nel file vengono copiati negli attributi con lo stesso nome sulla tabella destinazione.
Il file di testo puo' acvere una riga di header, che viene saltata.
La separazione delle colonne e' data dallo tabulazione oppure dalla virgola.

Il formato dei file testuali ammessi e' il seguente:
{{{IMAGEID X Y ELLIHEIGHT OMEGA PHI KAPPA}}}

Il campo IMAGEID preso dalla colonna 0, puo' essere nelle seguenti forme:
   * blocco(carattere+cifra)_camera(2cifre)_strip(3cifre)_numerofoto(5cifre), dove il sepratore e' l'underscore;
   * blocco(carattere+cifra)camera(2cifre)strip(3cifre)immagineId(5cifre) senza separatore;
   * camera(2cifre)strip(3cifre)numerofoto(5cifre) senza separtaore.

Esso viene tradotto nella stringa di dieci caratteri di formato seguente CCSSSIIIII, ossia camera(2cifre)strip(3cifre)immagineId(5cifre).
Questa stringa viene scritta nel campo IMAGEID della tabella destinazione.

La x e la y della geometria, ottenute dalle colonne 1 e 2, vengono scritte oltre che nella geometria, nelle colonne della tabella destinazione, se presenti:
 * X,Y
 * LONGITUDE,LATITUDE (se minori in valore assoluto di 360 e 180 rispettivamente )

La Z e' presa dalla colonna 3 e viene scritta nell'attributo ELLIHEIGHT ( che contiene l'altezza ellissoidica ).
I valori OMEGA, PHI, KAPPA (presi dalle colonne 4,5,6 ) vengono scritti nei campi ROLL, PITCH, HEADING.
Il valore del parametro ''flightPlanId'' viene scritto come attributo FLIGHT_PLAN_ID  in tutti i record importati nella tabella destinazione. Se non valorizzato, viene assegnato il valore del nome del file importato (che viene anche scritto nell campo PREFIX).
Si ricorda che ''flightPlanId'' e' il campo da utilizzare per filtrare i blocchi durante il calcolo '''Vistaverify'''.

{{{
http://localhost:8084/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=ImportShapeToTable&DataInputs=flightPlanId=mio_block_id;source=F:\I4_EO.txt;destTable=AERIAL_PHOTOS&rawdataoutput=rawsuccess
}}}

{{{
File: I4_EO imported : 4801
}}}

== Servizio di Importazione '''!ImportShapesToTable''' ==
Opzionalmente e' possibile importare una intera directory di shapefiles in una tabella destinazione, in tal caso il PREFIX e il FLIGHT_PLAN_ID coincidono con il nome del file importato. Inoltre non e' possibile importare files di testo.
