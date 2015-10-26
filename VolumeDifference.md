# Differenza di volume su DEM tra istanti diversi

(XXX macro: "TOC")

## [[GetVolumeDifference]]

Calcola la differenza di volume di una DEM storicizzata tra due tempi diversi. Il calcolo viene effettuato aprendo in lettura la stessa DEM nei due tempi diversi.
Alternativamente puo' effettuare il calcolo su due DEM differenti.
Il risultato viene calcolato fornendo due valiri: l' aumento di volume e la diminuzione di volume.
In tal modo si evita che nel caso di spostamento netto di materiale da una zona ad un'altra della DEM venga tornato un valore nullo.
La porzione di DEM su cui e' effettuato il calcolo e' definito da un poligono in input composto da una curva semplice contenente zero o piu' buchi.

La funzione ritorna:
* l' incremento di volume tra i due tempi della stessa dem;
* il decremento di volume tra i due tempi della stessa dem;
* area su cui e' stato effettuato il calcolo, puo' essere inferiore all'area del poligono se parte di esso e' al di fuori della regione di validita' della DEM;
* percentuale della superficie di calcolo del poligono effettivamente contenuta nella parte valida della DEM; se il poligono giace completamente su parti valide della DEM la percentuale e' 100%.

### Parametri
#### modo con una sola DEM storicizzata
* source: identificativo della DEM su cui effettuare il calcolo;
* dateTime: data presente di apertura della DEM;
* dateTimePast: data passata di apertura della DEM;
* polygon : poligono di input in formato wkt;
* formato (opzionale) in cui si desidera la risposta.

#### modo con due DEM storicizzate
E' possibile effettuare il calcolo anche tra due DEM diverse, purche' aventi stessa risoluzione, esplicitando un rastersource diverso per il passato.
In tal caso i datetime presente e passato sono opzionali.
* source: identificativo della DEM A su cui effettuare il calcolo;
* dateTime: (opzionale) data di apertura della DEM A;
* sourcePast: identificativo della DEM B su cui effettuare il calcolo;
* dateTimePast: (opzionale) data di apertura della DEM B;
* polygon : poligono di input in formato wkt;
* formato (opzionale) in cui si desidera la risposta.

## Esempi

[[attachments/VolumeDifference/volumedifference.jpg]]

### modo con una dem storicizzata

http://www.geoflyer.it/stoc3/3draster_deegree-wps/services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=GetVolumeDifference&DataInputs=polygon=POLYGON%28%281570640.5%204803760.5,%201615440.5%204802224.5,%201616720.5%204771248.5,%201561168.5%204775344.5,%201570640.5%204803760.5%29%29;source=workspace:toscana3drf_32m;datetime=2014,9,20,0,0,0;datetimePast=2012,9,20,0,0,0&RawDataOutput=rawvalue

dove viene valuata la differenza tra due i due tempi:
* datetime=2014,9,20,0,0,0
* datetimePast=2012,9,20,0,0,0

del source=workspace:toscana3drf_32m;
E' richiesto l'output in formato json.

Ritorna:

    659527680000.00, -69946368000.00, 1501560832.00, 100.00 


### modo con due dem

http://www.geoflyer.it/stoc3/3draster_deegree-wps//services?VERSION=1.0.0&SERVICE=WPS&REQUEST=Execute&Identifier=GetVolumeDifference&DataInputs=polygon=POLYGON%28%281570640.5%204803760.5,%201615440.5%204802224.5,%201616720.5%204771248.5,%201561168.5%204775344.5,%201570640.5%204803760.5%29%29;source=workspace:toscana3drf_32m;datetime=2014,9,20,0,0,0;sourcePast=workspace:toscana;format=json&RawDataOutput=rawvalue

dove viene valutata la differenza tra due le DEM:
* source=workspace:toscana3drf_32m al tempo datetime=2014,9,20,0,0,0
* sourcePast=workspace:toscana_32m non storicizzato, ma con risoluzione compatibile con quella del layer *source*.

ritorna:

    { "increase": "659527680000.00" , "decrease": "69946368000.00" , "area": "1501560832.00" , "coveredAreaPercentage": "99" }

* [volumedifference.jpg](attachments/VolumeDifference/volumedifference.jpg)