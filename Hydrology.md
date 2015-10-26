# Tools per l'idrologia

(XXX macro: "TOC")

## CalcOutletBasin

Calcolo del bacino di drenaggio.

CalcOutletBasin restituisce in ouput il poligono del bacino di drenaggio.
Un possibile impiego e' il seguente: dall'area di tale poligono, conoscendo la distribuzione dell'intensita' delle precipitazioni e' possibile ricavare il flusso in mq/sec attraverso la sezione di chiusura.

La funzione accetta in input alternativamente :
* un punto, ossia l' outlet puntiforme;
* oppure i due punti che definiscono un segmento che rappresenta la sezione di chiusura  del bacino.

La funzione CalcOutletBasin  effettuera' il calcolo in una zona di interesse tramite un raggio di input; se non espresso il raggio la funzione itera il calcolo ingrandendo l'area di interesse finche' il bacino calcolato non' e strettamente contenuto nell'area di calcolo purche' contenuto nel bounding box del raster DEM.
Il calcolo puo' essere effettuato nei seguenti modi:
* outlet puntiforme : viene calcolato il bacino delle acque che defluiscono nel punto definito; chiaramente il risultato sara' fortemente condizionato dalla variabilita' locale della dem;
* sezione di chiusura: viene calcolato il bacino delle acque che defluiscono nel punto interno al segmento dove si ha la minima altezza; opzionalemnte e' possibile calcolare i bacini afferenti ai vari minimi per trovare il bacino di area maggiore. In tal modo si ha la possibilita' di individuare il bacino piu' siginificativo delle acque che afferiscono ad una sezione di chiusura individuata in maniera approssimativa.

E' possibile specificare la risoluzione di calcolo tramite il parametro di input *resolution*. 
Lavorare a livelli di dettaglio meno risolti oltre che diminuire i tempi di calcolo consente di flitrare il rumore locale della dem che puo' fungenre da disturbo per il calcolo del bacino.

[[attachments/Hydrology/outlet.jpg]]

Bacino di drenaggio effettuato su DEM di Bolzano a 2.5 m/px contenuto in un rettangolo di 90km x 64 km.

### Parametri
* source: identificativo della DEM su cui effettuare il calcolo;
* x (opzionale): ascissa dell' outlet puntiforme;
* y(opzionale): ordinata dell' outlet puntiforme;
* points (opzionale) : sequenza di due punti che definiscono la sezione di chiusura; 
* maxRange (opzionale): distanza massima entro la quale si vuole effettuare il calcolo; se non specificato; la funzione itera finche' non trova un bacino strettamente incluso nell 'area di calcolo che viene via via incrementata ad ogni iterazione, altrimenti effettua subito il calcolo sull' area definita da maxrange;
* resolution (opzionale): risoluzione a cui effettuare il calcolo; la DEM viene ricampionata atale risoluzione in un raster temporaneo su cui viene effettuato il calcolo;
* format (opzionale): in cui si desidera la risposta (raw-text o json);
* enableMultipleOutlet (opzionale): abilita la ricerca del bacino maggiore generato dai minimi giacenti sulla sezione di chiusura. Altrimenti effettua il calcolo su un punto solo, quello definito dalla coppia x,y oppure da un unico minimo sulla sezione di chiusura, pertanto in tal caso, se presenti molteplici minimi, verra' tornato errore.

La coppia x,y  e il parametro points sono opzionali, ma o points o x e y devono essere presenti per poter definire un outlet.

[[attachments/Hydrology/outlet2.jpg]]

Dettaglio del bacino di drenaggio sopravisto. E' evidenziata la sezione di chiusura (trattino rosso).

### Esempi

Calcolo area di bacino di drenaggio in formato raw text; la sezione di chiusura e' definita da un segmento:

http://www.geoflyer.it/stoc3/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=CalcOutletBasin&&DataInputs=points=LINESTRING(671350%205155612.906251907,%20672015%205155882.906251907);source=bolzano_3drf;maxRange=60000;enableMultipleOutlet=1;resolution=25;format=json&RawDataOutput=wktgeometry


    {"geom": "MULTIPOLYGON (((1572432.5 4887472.5 0,1572624.5 4887440.5 0,1572720.5 4887312.5 0,1572880.5 4887376.5 0,1573040.5 4887024.5 0,1573200.5 4887184.5 0,
    ...
    ...
    ...
    1721360.5 4680240.5 0)))"}




## CalcFlowFill

Calcolo l'area di esondazione su una DEM a partire dal punto passato in input e avendo fissato il volume di fluido percolante (acqua, fango, magma) totale disponibile.

La funzione ritorna la geometria in formato wkt dei vari poligoni che formano il bacino complesso della area di coinvolta dalla percolazione.

[[attachments/Hydrology/calcflowfill.jpg]]

Aree coinvolte dallo sversamento di 1 milione di metri cubi acqua a partire dal punto evidenziato dal cursore rosso.

### Parametri
* source: identificativo della DEM su cui effettuare il calcolo;
* x: ascissa del punto da cui nasce di immissione del fluido percolante;
* y: ordinata del punto da cui nasce di immissione del fluido percolante;
* maxRange (opzionale): distanza massima entro la quale si vuole effettuare il calcolo;
* volume : volume di fluido disponibile immesso;
* tolerance (opzionale) : specica la tolleranza da impiegare nel processo di vettorializzazione della area di percolazione;
* format (opzionale): in cui si desidera la risposta (raw-text o json);
* resolution (opzionale): risoluzione a cui effettuare il calcolo; se presente la dem sorgente verra ricampioanata in una dem temporanea che verra' usata per il calcolo.

### Esempi

Calcolo area di esondazione in formato raw text;

http://www.geoflyer.it/stoc3/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=ComputeFloodPolygon&&DataInputs=x=1625936.5;y=4831261.30078125;h=1;source=workspace:toscana3drf_32m;dateTime=2012,9,20,0,0,0;format=json&RawDataOutput=wktgeometry


    {"geom": "MULTIPOLYGON (((1572432.5 4887472.5 0,1572624.5 4887440.5 0,1572720.5 4887312.5 0,1572880.5 4887376.5 0,1573040.5 4887024.5 0,1573200.5 4887184.5 0,
    ...
    ...
    ...
    1721360.5 4680240.5 0)))"}



## ComputeFloodPolygon

Calcolo l'area di esondazione su una DEM a partire dal punto passato in input. 

La funzione ritorna la geometria poligonale in formato wkt della area di esondazione.

### Parametri
* source: identificativo della DEM su cui effettuare il calcolo;
* x: ascissa del punto da cui origina l'esondazione;
* y: ordinata del punto da cui origina l'esondazione;
* maxRange (opzionale): distanza massima entro la quale si vuole effettuare il calcolo;
* h : altezza dell'acqua relativa al punto di esondazione;
* tolerance (opzionale) : specica la tolleranza da impiegare nel processo di vettorializzazione della area di esondazione;
* format (opzionale): in cui si desidera la risposta (raw-text o json);
* wantHoles (opzionale): se = 1 il poligono di output non conterra' buchi;
* zmin (opzionale): definisce la altezza assoluta al di sotto del quale NON verra' effettuato il calcolo dell'esondazione, tipicamente perche' considerata gia' sotto il livello del mare.

### Esempi

Calcolo area di esondazione in formato raw text;

http://www.geoflyer.it/stoc3/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=ComputeFloodPolygon&&DataInputs=x=1625936.5;y=4831261.30078125;h=1;source=workspace:toscana3drf_32m;dateTime=2012,9,20,0,0,0;format=json&RawDataOutput=wktgeometry


    {"geom": "MULTIPOLYGON (((1572432.5 4887472.5 0,1572624.5 4887440.5 0,1572720.5 4887312.5 0,1572880.5 4887376.5 0,1573040.5 4887024.5 0,1573200.5 4887184.5 0,
    ...
    ...
    ...
    1721360.5 4680240.5 0)))"}


[[attachments/Hydrology/flood.jpg]]


## CalcFlowLine

Calcolo della linea di deflusso DEM a partire dal punto passato in input. 

La funzione ritorna la geometria in formato wkt della linea di deflusso.

### Parametri
* source: identificativo della DEM su cui effettuare il calcolo;
* x: ascissa del punto da cui nasce la linea di deflusso;
* y: ordinata del punto da cui nasce la linea di deflusso;
* maxRange (opzionale): distanza massima entro la quale si vuole effettuare il calcolo;
* format (opzionale): in cui si desidera la risposta (raw-text o json);

### Esempi

Calcolo della linea di deflusso in formato raw text:

http://www.geoflyer.it/stoc3/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=CalcFlowLine&DataInputs=x=1711280.5;y=4750723.69921875;source=workspace:toscana3drf_32m;dateTime=2012,9,20,0,0,0;format=json&RawDataOutput=wktgeometry



    {"geom": "LINESTRING (1711280.5 4750736.5 0,
    ...
    ...
    ...
    1706352.5 4754576.5 0)"}


[[attachments/Hydrology/downflow.jpg]]

## CalcDikeBasin

Calcolo del bacino di una diga a partire da una polilinea di due o tre punti passata in input.
Se la linea di input ha tre punti, il terzo punto (idealmente formante un angolo circa retto con il segmento dato dai primi due punti, che definisce lo sbarramento della diga) determina da che parte della diga va effettuto l'invaso.

### Parametri
* source: identificativo della DEM su cui effettuare il calcolo;
* points: coordinate separate da virgola di due o tre punti; il terzo punto (se presente) determina da che parte della diga va effettuto l'invaso;
* maxRange (opzionale): distanza massima entro la quale si vuole effettuare il calcolo;
* format (opzionale): in cui si desidera la risposta (raw-text o json);
* wantHoles (opzionale): se = 1 il poligono di output non conterra' buchi;

### Esempi

Calcolo del bacino di una diga in formato raw text:

http://www.geoflyer.it/stoc3/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=CalcDikeBasin&&DataInputs=points=LINESTRING%281644560.5%204756720.5009765625,%201649168.5%204751984.5009765625%29;source=workspace:toscana3drf_32m;dateTime=2012,9,20,0,0,0;format=json&RawDataOutput=wktgeometry


    {"geom": "MULTIPOLYGON (((1646576.5 4763088.5 0,..
    ...
    ...,
    1652304.5 4758320.5 0)))", "level": "0.000000"}

[[attachments/Hydrology/dike1.jpg]]

Definizione della diga

[[attachments/Hydrology/dike2.jpg]]

Calcolo del bacino della diga
* [downflow.jpg](attachments/Hydrology/downflow.jpg)
* [dike1.jpg](attachments/Hydrology/dike1.jpg)
* [dike2.jpg](attachments/Hydrology/dike2.jpg)
* [flood.jpg](attachments/Hydrology/flood.jpg)
* [calcflowfill.jpg](attachments/Hydrology/calcflowfill.jpg)
* [outlet.jpg](attachments/Hydrology/outlet.jpg)
* [outlet2.jpg](attachments/Hydrology/outlet2.jpg)