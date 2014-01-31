== Generazione al volo di mesh da DEM senza semplificazione (GetFullMesh) ==

[[TOC]]

Allo scopo di fornire una generazione al volo di mesh a partire da DEM trami tramite full triangulation e' stato creato il processo del Computing Server '''GetFullMeshAlgo''' contenuto nel plugin MeshAlgos.dll.

=== Formato della request WPS ===

La generica request WPS ha il formato: 

{{{http://www.geoflyer.it/stoc3/3draster_deegree-wps/services?
VERSION=1.0.0&
SERVICE=WPS&
REQUEST=Execute&
Identifier=GetFullMesh&
DataInputs=bbox=2320000,4658176,2320600,4658848;maxPoints=200000;source=workspace:guidonia1m;resolution=5;dateTime=2012,9,20,0,0,0
&RawDataOutput=rawMesh}}}
 
I parametri WPS (DataInputs=...) hanno il significato seguente:

* (obbligatorio) '''source'''  indica la DEM da impiegare;
* (obbligatorio) '''bbox'''definisce l'area geografica;
* (opzionale) '''dateTime''' indica la sezione storica della DEM. Se la Dem non e' storicizzata, non verra' impiegata;
* (obbligatorio) '''maxPoints''' indica il numero max di vertici;
* (opzionale) '''resolution''' indica la risoluzione della DEM da impiegare per produrre la mesh (ossia il passo dei triangoli della mesh); Se '''resolution''' non e' indicata, verra' scelta il livello di risoluzione della DEM tale che il numero di vertici ritornati sia inferiore a '''maxPoints'''. Se e' indicata e il numero di vertici ritornato e' superiore a '''maxPoints''' si ha una condizione di errore WPS:

{{{
<ows:ExceptionReport xsi:schemaLocation="http://www.opengis.net/ows/1.1 http://schemas.opengis.net/ows/1.1.0/owsExceptionReport.xsd" version="1.1.0"><ows:Exception exceptionCode="NoApplicableCode"><ows:ExceptionText>Process execution failed: Process Error
Error in CGetFullMeshAlgo->GetFullMesh. CBuilder3d errorcode=21
source in workspace :postgres/password@PG:192.168.211.101:5432/Raster_Format?name=guidonia1m;pkId=114;rwmode=r;dateTime=2012,9,20,0,0,0
</ows:ExceptionText></ows:Exception></ows:ExceptionReport>
}}}



=== Formati di output ===

* json
* xyz

Sono stati implementati:

