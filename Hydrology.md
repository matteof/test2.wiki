= Tools per l'idrologia =

[[TOC]]

== !CalcOutletBasin ==

Calcolo del bacino di drenaggio.

La funzione prende in input  due punti che definiscono un segmento che rappresenta la sezione di chiusura (ossia l' outlet) del bacino.
E' possibile specificare la risoluzione di calcolo tramite il parametro di input ''resolution''.
La funzione !CalcOutletBasin  effettuera' il calcolo in una zona di interesse tramite un raggio di input; se non espresso il raggio la funzione itera il calcolo ingrandendo l'area di interesse finche' il bacino calcolato non' e strettamente contenuto nell'area di calcolo purche' contenuto nel bounding box del raster DEM.
Il calcolo puo' essere effettuato nei seguenti modi:
* outlet puntiforme : viene calcolato il bacino delle acque che defluiscono nel punto definito;
* sezione di chiusura: viene calcolato il bacino delle acque che defluiscono nel punto interno al segmento dove si ha la minima altezza; opzionalemnte e' possibile calcolare i bacini afferenti ai vari minimi per trovare il bacino di area maggiore. In tal modo si ha la possibilita' di individuare il bacino piu' siginificativo delle acque che afferiscono ad una sezione di chiusura individuata in maniera approssimativamente.

!CalcOutletBasin restituisce in ouput il poligono del bacino di drenaggio.
Un possibile impiego e' il seguente: dall'area di tale poligono, conoscendo la distribuzione dell'intensita' delle precipitazioni e' possibile ricavare il flusso in mq/sec attraverso la sezione di chiusura.

[[Image(outlet.jpg)]]
 

=== Parametri ===
== !CalcFlowFill ==

Calcolo l'area di esondazione su una DEM a partire dal punto passato in input e avendo fissato il volume di fluido percolante (acqua, fango, magma) totale disponibile.

La funzione ritorna la geometria dei vari poligoni formanti il bacino complesso in formato wkt della area di coinvolta dalla percolazione.

[[Image(calcflowfill.jpg)]]

Aree coinvolte dallo sversamento di 1 milione di metri cubi acqua a partire dal punto evidenziato dal cursore rosso.

=== Parametri ===

* source: identificativo della DEM su cui effettuare il calcolo;
* x: ascissa del punto da cui nasce di immissione del fluido percolante;
* y: ordinata del punto da cui nasce di immissione del fluido percolante;
* maxRange (opzionale): distanza massima entro la quale si vuole effettuare il calcolo;
* volume : volume di fluido disponibile immesso;
* tolerance (opzionale) : specica la tolleranza da impiegare nel processo di vettorializzazione della area di percolazione;
* format (opzionale): in cui si desidera la risposta (raw-text o json);
* wantHoles (opzionale): se = 1 il poligono di output non conterra' buchi;

=== Esempi ===

Calcolo area di esondazione in formato raw text;

http://www.geoflyer.it/stoc3/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=ComputeFloodPolygon&&srid=EPSG:3003&DataInputs=x=1625936.5;y=4831261.30078125;h=1;source=workspace:toscana3drf_32m;dateTime=2012,9,20,0,0,0;format=json&RawDataOutput=wktgeometry

{{{
{"geom": "MULTIPOLYGON (((1572432.5 4887472.5 0,1572624.5 4887440.5 0,1572720.5 4887312.5 0,1572880.5 4887376.5 0,1573040.5 4887024.5 0,1573200.5 4887184.5 0,
...
...
...
1721360.5 4680240.5 0)))"}
}}}


== !ComputeFloodPolygon ==

Calcolo l'area di esondazione su una DEM a partire dal punto passato in input. 

La funzione ritorna la geometria poligonale in formato wkt della area di esondazione.

=== Parametri ===

* source: identificativo della DEM su cui effettuare il calcolo;
* x: ascissa del punto da cui origina l'esondazione;
* y: ordinata del punto da cui origina l'esondazione;
* maxRange (opzionale): distanza massima entro la quale si vuole effettuare il calcolo;
* h : altezza dell'acqua relativa al punto di esondazione;
* tolerance (opzionale) : specica la tolleranza da impiegare nel processo di vettorializzazione della area di esondazione;
* format (opzionale): in cui si desidera la risposta (raw-text o json);
* wantHoles (opzionale): se = 1 il poligono di output non conterra' buchi;
* zmin (opzionale): definisce la altezza assoluta al di sotto del quale NON verra' effettuato il calcolo dell'esondazione, tipicamente perche' considerata gia' sotto il livello del mare.

=== Esempi ===

Calcolo area di esondazione in formato raw text;

http://www.geoflyer.it/stoc3/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=ComputeFloodPolygon&&srid=EPSG:3003&DataInputs=x=1625936.5;y=4831261.30078125;h=1;source=workspace:toscana3drf_32m;dateTime=2012,9,20,0,0,0;format=json&RawDataOutput=wktgeometry

{{{
{"geom": "MULTIPOLYGON (((1572432.5 4887472.5 0,1572624.5 4887440.5 0,1572720.5 4887312.5 0,1572880.5 4887376.5 0,1573040.5 4887024.5 0,1573200.5 4887184.5 0,
...
...
...
1721360.5 4680240.5 0)))"}
}}}

[[Image(flood.jpg)]]


== !CalcFlowLine ==

Calcolo della linea di deflusso DEM a partire dal punto passato in input. 

La funzione ritorna la geometria in formato wkt della linea di deflusso.

=== Parametri ===

* source: identificativo della DEM su cui effettuare il calcolo;
* x: ascissa del punto da cui nasce la linea di deflusso;
* y: ordinata del punto da cui nasce la linea di deflusso;
* maxRange (opzionale): distanza massima entro la quale si vuole effettuare il calcolo;
* format (opzionale): in cui si desidera la risposta (raw-text o json);

=== Esempi ===

Calcolo della linea di deflusso in formato raw text:

http://www.geoflyer.it/stoc3/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=CalcFlowLine&DataInputs=x=1711280.5;y=4750723.69921875;source=workspace:toscana3drf_32m;dateTime=2012,9,20,0,0,0;format=json&RawDataOutput=wktgeometry


{{{
{"geom": "LINESTRING (1711280.5 4750736.5 0,
...
...
...
1706352.5 4754576.5 0)"}
}}}

[[Image(downflow.jpg)]]

== !CalcDikeBasin ==

Calcolo del bacino di una diga a partire da una polilinea di due o tre punti passata in input.
Se la linea di input ha tre punti, il terzo punto (idealmente formante un angolo circa retto con il segmento dato dai primi due punti, che definisce lo sbarramento della diga) determina da che parte della diga va effettuto l'invaso.

=== Parametri ===

* source: identificativo della DEM su cui effettuare il calcolo;
* points: coordinate separate da virgola di due o tre punti; il terzo punto (se presente) determina da che parte della diga va effettuto l'invaso;
* maxRange (opzionale): distanza massima entro la quale si vuole effettuare il calcolo;
* format (opzionale): in cui si desidera la risposta (raw-text o json);
* wantHoles (opzionale): se = 1 il poligono di output non conterra' buchi;

=== Esempi ===

Calcolo del bacino di una diga in formato raw text:

http://www.geoflyer.it/stoc3/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=CalcDikeBasin&&DataInputs=points=LINESTRING%281644560.5%204756720.5009765625,%201649168.5%204751984.5009765625%29;source=workspace:toscana3drf_32m;dateTime=2012,9,20,0,0,0;format=json&RawDataOutput=wktgeometry

{{{
{"geom": "MULTIPOLYGON (((1646576.5 4763088.5 0,..
...
...,
1652304.5 4758320.5 0)))", "level": "0.000000"}
}}}
[[Image(dike1.jpg)]]

Definizione della diga

[[Image(dike2.jpg)]]

Calcolo del bacino della diga