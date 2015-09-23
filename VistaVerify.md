= Algoritmo VistaVerify per la Turchia =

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