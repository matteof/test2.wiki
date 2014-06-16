= Differenza di volume su DEM tra istanti diversi =

[[TOC]]

== GetVolumeDifference ==

Calcola la differenza di volume di una DEM storicizzata tra due tempi diversi. Il calcolo viene effettuato aprendo in lettura la stessa DEM nei due tempi diversi.
Alternativamente puo' effettuare il calcolo su due DEM differenti.
La porzione di DEM su cui e' effettuato il calcolo e' definito da un poligono in input composto da una curva semplice contenente zero o piu' buchi.

La funzione ritorna:

* l' incremento di volume tra i due tempi della stessa dem;
* il decremento di volume tra i due tempi della stessa dem;
* area su cui e' stato effettuato il calcolo, puo' essere inferiore all'area del poligono se parte di esso e' al di fuori della regione di validita' della DEM;
* percentuale della superficie di calcolo del poligono effettivamente contenuta nella parte valida della DEM; se il poligono giace completamente su parti valide della DEM la percentuale e' 100%.

=== Parametri ===
==== modo con una sola DEM storicizzata ====
* source: identificativo della DEM su cui effettuare il calcolo;
* dateTimeA: data di apertura della DEM;
* dateTimeB: data di apertura della DEM;
* polygon : poligono di input in formato wkt;
* formato (opzionale) in cui si desidera la risposta.

==== modo con due DEM storicizzate ====
* source: identificativo della DEM A su cui effettuare il calcolo;
* dateTimeA: (opzionale) data di apertura della DEM A;
* sourceB: identificativo della DEM B su cui effettuare il calcolo;
* dateTimeB: (opzionale) data di apertura della DEM B;
* polygon : poligono di input in formato wkt;
* formato (opzionale) in cui si desidera la risposta.

== Esempi ==