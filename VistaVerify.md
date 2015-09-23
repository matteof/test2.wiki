= Algoritmo VistaVerify per la Turchia =
[[TOC]]

L'operazione di verifica sarà effettuata in modo batch, ossia viene invocata l'operazione di verifica su insieme specificato di foto (ad esempio le foto provenienti da un  determinato volo), le quali saranno descritte da record di una specificata tabella di input; l'operazione produrrà in output:
•	tabella dei footprint: contiene per ciascuna foto il footprint  cartografico calcolato e l'id della foto; durante la verifica trasversale,  per ciascuna foto di una strisciata si cercano in tale tabella le foto limitrofe della strisciata adiacente;
•	tabella delle intersezioni: contiene le intersezioni geometriche dei footprint delle foto contigue e delle foto di strip adiacenti;
•	tabella delle anomalie: vi vengono segnalati i casi di mancato match tra due foto A e b, siano esse contigue oppure tra foto di strip adiacenti; ogni record e' composto da: 
◦	un attributo geometrico (multipoint) contenente i punti che non rispettano il vincolo di sovrapposizione;
◦	Id delle foto A;
◦	Id della foto B;
tipo della verifica di sovrapposizione (longitudinale/trasversale).


== Parametri ==
 * '''source''' : identificativo della DEM da utilizzare nel calcolo; deve essere definito nel workspace;
 * '''options''' : se vale ''onlyfootprints'', il processo si limita a calcolare i footprints; altrimenti viene effettuato il calcolo completo di verifica longitudinale e trasversale;
 * '''flightPlanId''' : valore dell'attributo utilizzato per filtrare un sottoinsieme della tabella delle foto da processare;
 * '''inputFile''' : path del file vista_config.xml da utilizzare per il calcolo;

== Esempio ==
{{{
http://5.249.135.43:8084/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=VistaVerify&DataInputs=source=aster_turchia_tm42;options=notonlyFootPrints;flightPlanId=FP_UCXp_Block_K1,FP_UCXp_Block_K2,FP_UCXp_Block_K3;inputFile=D:/servers/computing_server/conf/vista/vista_config_tm42.xml&rawdataoutput=rawvalue
}}}

== vista_config.xml ==
{{{
<?xml version="1.0" encoding="UTF-8"?>
<VistaConfig>
	<PhotoIdFormat>fugro_ccsssiiii_degree_heading</PhotoIdFormat>
	<!--possible values: 
		* fugro_ccsssiiiii : string of 10 digits: 
					2 for camera
					3 for strip number
					5 for the image number within the strip
		* ordinal 	   : ascending order number of the photo	
	     -->
	<TableCameraParams>camera_params</TableCameraParams>
	<TablePhotos>AERIAL_PHOTOS</TablePhotos>
	<TablePhotos_>photos</TablePhotos_>

	<TableIntersections>AERIAL_INTERSECTIONS_TM42</TableIntersections>
	<TableAnomalies>AERIAL_ANOMALIES_TM42</TableAnomalies>
	<TableFootprints>AERIAL_FOOTPRINTS_TM42</TableFootprints>
	<TableStrips>AERIAL_STRIPS_TM42</TableStrips>
	<TableFlightPlans>AERIAL_FLIGHTPLANS_TM42</TableFlightPlans>
	<TableUncheckeds>AERIAL_UNCHECKEDS_TM42</TableUncheckeds>
	
	
	<UseCamerasXml>./Cameras.xml</UseCamerasXml>
	<DbConnectionInfo id="fugro_aero" format="Oracle" name="" host="5.249.135.43" port="1521" databaseName="sitistd" user="siti" password="siti_pwd"/>
	<DbConnectionInfo__ id="fugro_aero" format="PostGis" name="" host="192.168.211.38" port="5432" databaseName="fugro_aero" user="postgres" password="password"/>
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
Nel file vista_config.xml (che di default sta in ComputingServer/conf/vista, ma il cui path puo' essere opzionalmente passato alla richiesta):
* input :  <TablePhotos>AERIAL_PHOTOS</TablePhotos>
* outputs: 
 <TableIntersections>AERIAL_INTERSECTIONS_TM42</TableIntersections>
 <TableAnomalies>AERIAL_ANOMALIES_TM42</TableAnomalies>
 <TableFootprints>AERIAL_FOOTPRINTS_TM42</TableFootprints>
 <TableStrips>AERIAL_STRIPS_TM42</TableStrips>
 <TableFlightPlans>AERIAL_FLIGHTPLANS_TM42</TableFlightPlans>
 <TableUncheckeds>AERIAL_UNCHECKEDS_TM42</TableUncheckeds>