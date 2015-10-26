(XXX macro: "TOC")

== [[ImageToTerrain]]==

Dati:
* una DEM ;
* una insieme di punti in coordinate di immagine;
* un file xml definente i parametri *pose'' & ''intrinseci* di camera (tale file deve essere uploadato tramite POST multipart);

la funzione [[ImageToTerrain]] effettua la trasformazione da coordinate di immagine a coordinate cartografiche (nel sistema della DEM o altro SRS desiderato) di una serie di punti utilizzando la DEM per attribuire la corretta altezza ai punti e posizione x,y tramite calcolo delle intersezioni sul terreno dei raggi visuali uscenti dal punto di vista e passanti per i vari punti dell'immagine.

### Parametri

* source: identificativo della DEM su cui effettuare il calcolo;
* points: sequenza di coordinate 2d definenti i punti da convertire;
* destSrid: (opzionale) srid desiderato per i punti trasformati. Se non definito i punti sono ritornati nel SRS della dem;
* polygonize: (opzionale) se il numero di punti e ' maggiore >=3 tenta di costruire un poligono senza buchi a partire dai punti forniti;
* file: file XML caricato dalla  richiesta POST multipart per la definizione dei parametri di camera (vedi sotto).
**Richiesta WPS**

    http://www.geoflyer.it/stoc3/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=ImageToTerrain

**Parametro REQUEST**

    <wps:Execute service="WPS" version="1.0.0" xsi:schemaLocation="http://www.opengis.net/wps/1.0.0 http://schemas.opengis.net/wps/1.0.0/wpsExecute_request.xsd">
    	<ows:Identifier>ImageToTerrain</ows:Identifier>
    	<wps:DataInputs>
    		<wps:Input>
    			<ows:Identifier>source</ows:Identifier>
    			<wps:Data>
    				<wps:LiteralData>${DEM}</wps:LiteralData>
    			</wps:Data>
    		</wps:Input>
    		<wps:Input>
    			<ows:Identifier>points</ows:Identifier>
    			<wps:Data>
    				<wps:LiteralData>
    0,0,
    100,100,
    100,1000,
    1000,100
    				</wps:LiteralData>
    			</wps:Data>
    		</wps:Input>
    		<wps:Input>
    			<ows:Identifier>destSrid</ows:Identifier>
    			<wps:Data>
    				<wps:LiteralData>3785</wps:LiteralData>
    			</wps:Data>
    		</wps:Input>
    	</wps:DataInputs>
    	<wps:ResponseForm>
    		<wps:RawDataOutput>
    			<ows:Identifier>rawsuccess</ows:Identifier>
    		</wps:RawDataOutput>
    	</wps:ResponseForm>
    </wps:Execute>


## [[Pt3dToImage]]

Dati:
* una DEM ;
* una insieme di punti in coordinate cartografiche;
* un file xml definente i parametri *pose'' & ''intrinseci* di camera (tale file deve essere uploadato tramite POST multipart ).

la funzione [[Pt3dToImage]] effettua la trasformazione in coordinate di immagine di una serie di punti in coordinate cartografiche nel sistema della DEM .
Il calcolo si basa sull' algoritmo sopra accennato basato sulle intersezioni sul terreno dei raggi visuali uscenti dal punto di vista e passanti per i vari punti dell'immagine.

### Parametri

* source: identificativo della DEM su cui effettuare il calcolo;
* points: sequenza di coordinate 2d definenti i punti da convertire;
* srcSrid: (opzionale) srid desiderato per i punti da trasforame . Se non definito i punti forniti in input sono considerati nel SRS della dem;
* file: file XML caricato dalla  richiesta POST multipart per la definizione dei parametri di camera (vedi sotto)
**Richiesta WPS**

    http://www.geoflyer.it/stoc3/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=ImageToTerrain

**Parametro REQUEST**


    <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
    <wps:Execute service="WPS" version="1.0.0"
                     xmlns:wps="http://www.opengis.net/wps/1.0.0" 
                     xmlns:ows="http://www.opengis.net/ows/1.1" 
                     xmlns:xlink="http://www.w3.org/1999/xlink" 
                     xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
                     xsi:schemaLocation="http://www.opengis.net/wps/1.0.0 http://schemas.opengis.net/wps/1.0.0/wpsExecute_request.xsd">
    	<ows:Identifier>Pt3dToImage</ows:Identifier>
    	<wps:DataInputs>
    		<wps:Input>
    			<ows:Identifier>source</ows:Identifier>
    			<wps:Data>
    				<wps:LiteralData>${DEM}</wps:LiteralData>
    			</wps:Data>
    		</wps:Input>
    		<wps:Input>
    			<ows:Identifier>points</ows:Identifier>
    			<wps:Data>
    				<wps:LiteralData>
    1277880.506180,5898908.242705,1828.257654,
    1277963.264396,5898816.865121,1816.452475,
    1278003.183398,5897888.836843,1877.975139,
    1278990.362889,5898612.291736,2010.892883
    				</wps:LiteralData>
    			</wps:Data>
    		</wps:Input>
    		<wps:Input>
    			<ows:Identifier>srcSrid</ows:Identifier>
    			<wps:Data>
    				<wps:LiteralData>3785</wps:LiteralData>
    			</wps:Data>
    		</wps:Input>            
    	</wps:DataInputs>
    	<wps:ResponseForm>
    		<wps:RawDataOutput>
    			<ows:Identifier>rawsuccess</ows:Identifier>
    		</wps:RawDataOutput>
    	</wps:ResponseForm>       
    </wps:Execute>


## File XML di Camera
Il file di camera e' composto da due sezioni:
* [[CameraPose]]:
   - [[CamWorldPos]] : specifica la posizione nelle coordinate cartografiche della DEM
   - Omega, Phi, Kappa forniscono l'orientazione della camera rispetto rispetto al sistema di riferimento cartografico della DEM;
* [[CameraParams]]: definisce i parametri intrinseci della camera:
   - FPx, FPy : larghezza e altezza del sensore, in mm;
   - PPx, PPy : offset x,y del punto principale, in mm;
   - [[FocalLength]] : lunghezza focale, in mm;
   - Width, Height : larghezza e altezza  dell'immagine, in pixel;
   - coefficienti di distorsione della lente (coefficienti di Brown-Conrady):
     - K1, K2 K3 : coefficienti di distorsione radiale K1 (mm-2),K2  (mm-4),K3 (mm-6);
     - P1, P2 : coefficienti di distorsione tangenziale P1,P2 (mm-1).

#### Esempio

    <Camera>
    	<[[CameraPose]] id="UCE80_test">
    		<Omega>0</Omega>
    		<Phi>0</Phi>
    		<Kappa>0</Kappa>		
    		<[[CamWorldPos]]>691166.25,5177307.25,4000</CamWorldPos>
    	</CameraPose>
    	<[[CameraParams]]>
    		<FPx>36</FPx>                   
    		<FPy>24</FPy>   
    		<PPx>.057</PPx>   
    		<PPy>.163</PPy>   
    		<[[FocalLength]]>25</FocalLength>
    		<Width>4608</Width>
    		<Height>3072</Height>
    		<K1>0</K1>
    		<K2>0</K2>
    		<K3>0</K3>
    		<P1>0</P1>
    		<P2>0</P2>
    	</CameraParams>
    </Camera>
    

