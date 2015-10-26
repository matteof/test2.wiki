(XXX macro: "TOC")

## [[CalcContours]]
Data una regione rettangolare di una DEM, **CalcContours** calcola le curve di livello comprese tra due altezze ad intervalli prefissati, oppure su un insieme definito.

[[attachments/DemAnalysis/isolines.jpg]]

http://www.geoflyer.it/stoc3/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=CalcContours&&DataInputs=x=673886.25;y=5153307.25;source=bolzano;maxRange=10000;zmin=0;interval=100;zmax=1000;resolution=32;format=plain&RawDataOutput=wktgeometry

Le curve di livello vengono ritornate in forma vettoriale nei formati geojson e plain text.
Associata ad ogni curve di livello e' presente anche l'altezza di tale curva.

### Parametri

* source: identificativo della DEM su cui effettuare il calcolo;
* bbox: (opzionale) rettangolo in formato XMIN,YMIN,XMAX,YMAX;
* x: (opzionale) ascissa del centro dell'area di interesse;
* y:(opzionale) ordinata del centro dell'area di interesse;
* maxrange: (opzionale) raggio dell'area di interesse;
* zmin: (opzionale) altezza minima per il calcolo dell curve di livello;
* zmax: (opzionale) altezza massima per il calcolo dell curve di livello;
* interval: (opzionale) intervallo di altezza per il calcolo dell curve di livello;
* heights: vettore di altezze da impiegare per il calcolo dell curve di livello;
* constantInterval (opzionale): decide se calcolare le curve di livello usando (zmin,zmax,interval) oppure il vettore heights;
* resolution (opzionale) : definisce il livello di risoluzione a cui si vuole effettuare il calcolo;
* format: formato (opzionale) in cui si desidera la risposta (plain/text e' il default).
* tolerance: tolleranza da usare nell semplificazione (default: 2m)

L'area di calcolo puo' essere indicata nei due modi alternativi:

* bbox
* x,y,maxrange

Le altezze da impiegare per il calcolo possono essere definite nei due modi alternativi:

* zmin, zmax, interval
* heights

### Esempi
Format plain/text

    LINESTRING (667300.0 5156521.9095747713,667318.80180931557 5156501.0,667300.63178125629 5156441.0,667280.0 5156437.8766988982,667260.0 5156440.8516711006,667261.68005909806 5156461.0,667274.58877862839 5156501.0,667280.0 5156509.1096985871,667300.0 5156521.9095747713)	900.000000
    ...


Format application/json


    {"geom": "LINESTRING(667300.0 5156521.9095747713,667318.80180931557 5156501.0,667300.63178125629 5156441.0,667280.0 5156437.8766988982,667260.0 5156440.8516711006,667261.68005909806 5156461.0,667274.58877862839 5156501.0,667280.0 5156509.1096985871,667300.0 5156521.9095747713)", "height":"600.000000" }
    ....
    



Format application/geojson


    { "type": "Feature", "geometry":{ "type": "LineString", "coordinates": [ [ 664105.76383798372, 5163361.0 ], [ 664104.21843527467, 5163321.0 ], [ 664088.37259309308, 5163221.0 ], [ 664080.35336400499, 5163121.0 ], [ 664089.28808106366, 5163061.0 ], [ 664100.0, 5163013.8505976731 ], [ 664120.0, 5162994.5207488481 ], [ 664140.0, 5163013.1751312325 ], [ 664160.0, 5163049.6762749022 ], ... [ 670767.17024685873, 5152961.0 ] ] },"property": {"height":"600.000000"} }
    ....


## [[CalcHeightArea]]

Data una regione rettangolare di una DEM, **CalcHeightArea** calcola le regioni poligonali della dem comprese tra due altezze.

[[attachments/DemAnalysis/CalcHeightAreas.jpg]]
Calcolo della regione della DEM di Bolzano la cui altezza e' compresa tra tra 500m e 1000 m.

[[attachments/DemAnalysis/areas_polygon.jpg]]
Calcolo della regione della DEM di Bolzano la cui altezza e' compresa tra tra 0m e 400 m all'interno di un poligono in input (in rosso)

### Parametri

* source: identificativo della DEM su cui effettuare il calcolo;
* polygon:(opzionale) poligono in formato WKT, definisce l'area su cui effettuare il calcolo;
* bbox: (opzionale) rettangolo in formato XMIN,YMIN,XMAX,YMAX;
* x: (opzionale) ascissa del centro dell'area di interesse;
* y:(opzionale) ordinata del centro dell'area di interesse;
* maxrange: (opzionale) raggio dell'area di interesse;
* zmin: (opzionale) altezza minima per il calcolo;
* zmax: (opzionale) altezza massima per il calcolo;
* resolution (opzionale) : definisce il livello di risoluzione a cui si vuole effettuare il calcolo;
* format: formato (opzionale) in cui si desidera la risposta (plain/text e' il default).
* tolerance: tolleranza da usare nell semplificazione (default: 2m)

L'area di calcolo puo' essere indicata nei due modi alternativi:

* polygon
* bbox
* x,y,maxrange

### Esempi

#### [[CalcHeightAreas]] con poligono in input

Format plain/json

http://localhost:8084/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=CalcHeightAreas&&DataInputs=polygon=POLYGON((667806.25%205153307.25,%20683806.25%205158107.25,%20689246.25%205147227.25,%20688926.25%205138587.25,%20671646.25%205139867.25,%20673246.25%205146907.25,%20667806.25%205153307.25));source=bolzano;zmin=0;zmax=400;resolution=64;dateTime=2014,9,15,0,0,0;format=json&RawDataOutput=wktgeometry


#### [[CalcHeightAreas]] con rettangolo in input

http://www.geoflyer.it/stoc3/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=CalcHeightAreas&&DataInputs=x=678686.25;y=5142427.25;source=bolzano_3drf;maxRange=100000;zmin=500;zmax=1000;resolution=100;dateTime=2014,9,15,0,0,0;format=json&RawDataOutput=wktgeometry

Format plain/text


    MULTIPOLYGON (((676121.27592134732 5152991.0 0,676070.0 5153006.8660392659 0, ... )))
    1935621856.507723



Format application/json


    {"geom": "MULTIPOLYGON (((676121.27592134732 5152991.0 0,676070.0 5153006.8660392659 0,
    675990.0 5153037.7288010688...
    ...,774387.53025998827 5137631.0 0,774451.34958701849 5137711.0 0,774491.25476040191 5137791.0 0,774516.06901592261 5137871.0 0
    
     "area": "1935621856.507723"}


## [[CalcSlopeArea]]

Data una regione rettangolare di una DEM, **CalcHeightArea ** calcola le regioni poligonali della dem comprese tra due pendenze.

[[attachments/DemAnalysis/CalcSlopeAreas.jpg]]
Calcolo della regione della DEM di Bolzano la cui pendenza locale e' superiore ai 30 gradi.

### Parametri

* source: identificativo della DEM su cui effettuare il calcolo;
* polygon:(opzionale) poligono in formato WKT, definisce l'area su cui effettuare il calcolo;
* bbox: (opzionale) rettangolo in formato XMIN,YMIN,XMAX,YMAX;
* x: (opzionale) ascissa del centro dell'area di interesse;
* y:(opzionale) ordinata del centro dell'area di interesse;
* maxrange: (opzionale) raggio dell'area di interesse;
* slopemin: pendenza minima in gradi;
* slopemax: (opzionale) pendenza massima in gradi;
* resolution (opzionale) : definisce il livello di risoluzione a cui si vuole effettuare il calcolo;
* format: formato (opzionale) in cui si desidera la risposta (plain/text e' il default).
* tolerance: tolleranza da usare nell semplificazione (default: 2m)

L'area di calcolo puo' essere indicata nei due modi alternativi:

* polygon
* bbox
* x,y,maxrange

[[attachments/DemAnalysis/slope_areas_polygon.jpg]]

Calcolo della regione della DEM di Bolzano la cui pendenza locale e' compresa tra 3 e 5 gradi all'interno del poligono in input (in rosso).


### Esempi

#### [[CalcSlopeAreas]] con rettangolo in input

Format application/json

http://www.geoflyer.it/stoc3:8084/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=CalcSlopeAreas&&DataInputs=polygon=POLYGON%28%28667806.25%205153307.25,%20683806.25%205158107.25,%20689246.25%205147227.25,%20688926.25%205138587.25,%20671646.25%205139867.25,%20673246.25%205146907.25,%20667806.25%205153307.25%29%29;source=bolzano;slopemin=0;slopemax=3;resolution=64;dateTime=2014,9,15,0,0,0;format=json&RawDataOutput=wktgeometry


#### [[CalcSlopeAreas]] con poligono in input

http://www.geoflyer.it/stoc3/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=CalcSlopeAreas&&DataInputs=x=678686.25;y=5142427.25;source=bolzano_3drf;maxRange=40000;slopemin=30;slopemax=90;resolution=100;dateTime=2014,9,15,0,0,0;format=json&RawDataOutput=wktgeometry



# Funzioni di misurazione della dem mediate su poligono

## [[GetAverage]]Z

Calcola l'altezza media della porzione di DEM coinvolta dal poligono di input. Il poligono e' composto da una curva semplice contenente zero o piu' buchi.

La funzione ritorna:
* z media
* scarto quadratico medio in metri
* percentuale della superficie di calcolo del poligono effettivamente contenuta nella parte valida della DEM; se il poligono giace completamente su parti valide della DEM la percentuale e 100%
* risoluzione a cui e' stato effettivamente fatto il calcolo;

### Parametri
* source: identificativo della DEM su cui effettuare il calcolo;
* polygon : poligono di input in formato wkt;
* resolution (opzionale) : definisce il livello di risoluzone a cui si vuole effettuare il calcolo.
* formato (opzionale) in cui si desidera la risposta.

### Esempi
*formato raw text

http://www.geoflyer.it/stoc3/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=GetAverageZ&DataInputs=polygon=POLYGON((2324408.644985%204651840.882841,%202328568.644985%204654016.882841,%202331128.644985%204649536.882841,%202326872.644985%204649120.882841,%202324408.644985%204651840.882841));source=workspace:guidonia1m&RawDataOutput=rawvalue


    90.09, 100.00, 16.47, 1.00

*formato json

http://www.geoflyer.it/stoc3/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=GetAverageZ&DataInputs=polygon=POLYGON((2324408.644985%204651840.882841,%202328568.644985%204654016.882841,%202331128.644985%204649536.882841,%202326872.644985%204649120.882841,%202324408.644985%204651840.882841));source=workspace:guidonia1m;format=json&RawDataOutput=rawvalue


    { "z": "90" , "coveragePercent": "1e+002" , "standardDeviation": "16" , "resolution": "1"  }


## GetAverageSlope

Calcola la pendenza media della porzione di DEM coinvolta dal poligono di input. Il poligono e' composto da una curva semplice contenente zero o piu' buchi.

La funzione ritorna:
* pendenza media
* scarto quadratico medio in gradi
* percentuale della superficie di calcolo del poligono effettivamente contenuta nella parte valida della DEM; se il poligono giace completamente su parti valide della DEM la percentuale e 100%
* risoluzione a cui e' stato effettivamente fatto il calcolo.

### Parametri
* source: identificativo della DEM su cui effettuare il calcolo;
* polygon : poligono di input in formato wkt;
* resolution (opzionale) : definisce il livello di risoluzone a cui si vuole effettuare il calcolo.
* formato (opzionale) in cui si desidera la risposta.

### Esempi
*formato raw text

http://www.geoflyer.it/stoc3/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=GetAverageSlope&DataInputs=polygon=POLYGON((2324408.644985%204651840.882841,%202328568.644985%204654016.882841,%202331128.644985%204649536.882841,%202326872.644985%204649120.882841,%202324408.644985%204651840.882841));source=workspace:guidonia1m&RawDataOutput=rawvalue


    3.33, 100.00, 3.24, 1.00

*formato json

http://www.geoflyer.it/stoc3/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=GetAverageSlope&DataInputs=polygon=POLYGON((2324408.644985%204651840.882841,%202328568.644985%204654016.882841,%202331128.644985%204649536.882841,%202326872.644985%204649120.882841,%202324408.644985%204651840.882841));source=workspace:guidonia1m;format=json&RawDataOutput=rawvalue


    {"angle": "3.3 " , "coveragePercent": "1e+002" , "standardDeviation": "3.2" , "resolution": "1" }


## GetAverageAzimuth

Calcola la pendenza media della porzione di DEM coinvolta dal poligono di input. Il poligono e' composto da una curva semplice contenente zero o piu' buchi.

La funzione ritorna:
* azimuth verso nord dell'esposizione media, ossia l'angolo verso nord ORARIO della direzione da cui provengono raggi solari che illuminano massimamente la superficie; si calcola secondo la statistica direzionale: ossia il calcolo della media viene fatta sul vettore normale e da questo si ricava l'angolo, in modo da risolvere i problemi concernenti la periodicita' si veda : http://en.wikipedia.org/wiki/Directional_statistics e http://en.wikipedia.org/wiki/Mean_of_circular_quantities;
* scarto quadratico medio in gradi;
* percentuale della superficie di calcolo del poligono effettivamente contenuta nella parte valida della DEM; se il poligono giace completamente su parti valide della DEM la percentuale e 100%;
* risoluzione a cui e' stato effettivamente fatto il calcolo;
* intensita' della componente orizzontale del vettore normale medio, ossia la frazione della proiezione sul piano XY rispetto al modulo tridimensionale.

### Parametri
* source: identificativo della DEM su cui effettuare il calcolo;
* polygon : poligono di input in formato wkt;
* resolution (opzionale) : definisce il livello di risoluzone a cui si vuole effettuare il calcolo.
* formato (opzionale) in cui si desidera la risposta.

### Esempi
*formato raw text

http://www.geoflyer.it/stoc3/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=GetAverageAzimuth&DataInputs=polygon=POLYGON((2324408.644985%204651840.882841,%202328568.644985%204654016.882841,%202331128.644985%204649536.882841,%202326872.644985%204649120.882841,%202324408.644985%204651840.882841));source=workspace:guidonia1m&RawDataOutput=rawvalue



    10.88, 100.00, 4.62, 0.00, 1.00

*formato json


http://www.geoflyer.it/stoc3/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=GetAverageAzimuth&DataInputs=polygon=POLYGON((2324408.644985%204651840.882841,%202328568.644985%204654016.882841,%202331128.644985%204649536.882841,%202326872.644985%204649120.882841,%202324408.644985%204651840.882841));source=workspace:guidonia1m;format=json&RawDataOutput=rawvalue



    { "angle": "11" , "coveragePercent": "1e+002" , "standardDeviation": "4.6" , "intensity": "0.0026" , "resolution": "1" }


## [[CalcViewShedMap]]

La funzione di calcolo della mappa di visibilità prende come input una posizione (x,y) sul terreno, e un valore di altezza rispetto al terreno (punto target);  l’output di questa funzione è una bitmap (scala di grigio 8bit) con 0 in corrispondenza dei punti da cui il target non è visibile, e 255 dove invece il target risulta visibile.
La dimensione massima della bitmap da produrre è 8192 pixel di lato.

L’algoritmo e’ eseguito in un processo separato.

[[attachments/DemAnalysis/viewshed1.jpg]]
### Parametri
* source: identificativo della DEM su cui effettuare il calcolo;
* x: ascissa del punto di vista;
* y: ordinata del punto di vista;
* w: larghezza dell'immagine in pixel;
* maxRange: distanza massima a partire dal punto di vista entro la quale si vuole effettuare il calcolo;
* format: in cui si desidera la risposta: png, tiff (georiferita);

La risoluzione dell'immagine restituita e' implicitamente fissata da


    resolution = maxRange*2 / w;


Nel caso tiff essa sara' di tipo geotiff pertanto saranno presenti georeferenze e proiezione.

### Esempi

## [[LineOfSightTest]]
Date due posizioni interne ad una DEM, la funzione WPS [[LineOfSightTest]] calcola se due i punti  sono tra loro visibili. Per ciascun punto e' possibile specificare un offset verticale da applicare prima del calcolo.

Poiche' i calcoli su una DEM a risoluzione variabile (RVR) possono risultare onerosi in termini di tempo  causa della dimensione dei dati coinvolti, e' reso disponibile un parametro opzionale indicante la risoluzione a cui effettuare la misura.


La funzione ritorna un booleano "visible" per indicare se i due punti sono mutuamente visbili.
Se non lo sono, e' ritornato anche il punto piu' vicino di ostruzione incontrato a partire dal punto di vista.

### Parametri
* source: identificativo della DEM su cui effettuare il calcolo;
* x: ascissa del punto di vista;
* y: ordinata del punto di vista;
* z: (opzionale) offset verticale del punto di vista;
* endx: ascissa del punto osservato;
* endy: ordinata del punto osservato;
* endz: (opzionale) offset verticale del punto osservato;
* resolution: (opzionale) risoluzione a cui si intende effettuare il calcolo.
* format: in cui si desidera la risposta: json, default;

### Esempi
* test di visbilita' tra due punti separati da un'ostruzione:


    http://192.168.211.161:8084/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=LineOfSightTest&RawDataOutput=rawvalue&DataInputs=format=json;source=toscana_32m;x=1600578.5;y=4808508.5;endx=1630598.5;endy=4820098.5;z=0;endz=0;resolution=16


ritorna :


    {"visible": "0",
     "obstruction": "POINT Z(1612586.500000 4813144.500000 106.654060)"}



## [[CalcStats]]

Questa funzione calcola su un poligono le seguenti statistiche da una DEM:
* valore massimo;
* valore minimo;
* coordinate di un punto con valore massimo;
* coordinate di un punto con valore minimo;
* valore medio;
* format: in cui si desidera la risposta: json, default;

e' reso disponibile un parametro opzionale indicante la risoluzione a cui effettuare la misura.
### Esempi
* calcolo delle statistiche di una porzione di dem ( poligono che circonda l'isola d'Elba )


    http://192.168.211.161:8084/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=CalcStats&RawDataOutput=rawvalue&DataInputs=polygon=POLYGON%28%281588768.5%204747552.5,%201619872.5%204749344.5,%201619040.5%204726688.5,%201589024.5%204728928.5,%201588768.5%204747552.5%29%29;source=toscana_32m;format=json


ritorna il seguente documento json:


    { "max": "979.18" ,
      "min": "-2.72" , 
      "average": "64.49" , 
      "pointAtMax": "POINT(1595536.50 4736048.50)" ,
      "pointAtMin": "POINT(1617456.50 4739696.50)" , 
      "area": "630822912.00" , 
      "coveredAreaPercentage": "100" }


* [viewshed1.jpg](attachments/DemAnalysis/viewshed1.jpg)
* [isolines.jpg](attachments/DemAnalysis/isolines.jpg)
* [CalcHeightAreas.jpg](attachments/DemAnalysis/CalcHeightAreas.jpg)
* [CalcSlopeAreas.jpg](attachments/DemAnalysis/CalcSlopeAreas.jpg)
* [areas_polygon.jpg](attachments/DemAnalysis/areas_polygon.jpg)
* [slope_areas_polygon.jpg](attachments/DemAnalysis/slope_areas_polygon.jpg)