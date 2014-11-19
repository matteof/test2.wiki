[[TOC]]

== CalcViewShedMap ==

La funzione di calcolo della mappa di visibilità prende come input una posizione (x,y) sul terreno, e un valore di altezza rispetto al terreno (punto target);  l’output di questa funzione è una bitmap (scala di grigio 8bit) con 0 in corrispondenza dei punti da cui il target non è visibile, e 255 dove invece il target risulta visibile.
La dimensione massima della bitmap da produrre è 8192 pixel di lato.

L’algoritmo e’ eseguito in un processo separato.

[[Image(viewshed1.jpg)]]
=== Parametri ===

* source: identificativo della DEM su cui effettuare il calcolo;
* x: ascissa del punto di vista;
* y: ordinata del punto di vista;
* w: larghezza dell'immagine;
* maxRange: distanza massima a partire dal punto di vista entro la quale si vuole effettuare il calcolo;
* format: in cui si desidera la risposta: png, tiff (georiferita);

La risoluzione dell'immagine restituita e' implicitamente fissata da

{{{
resolution = maxRange*2 / w;
}}} 

Nel caso tiff essa sara' di tipo geotiff pertanto saranno presenti georeferenze e proiezione.

=== Esempi ===

== LineOfSightTest ==
Date due posizioni interne ad una DEM, la funzione WPS LineOfSightTest calcola se due i punti  sono tra loro visibili. Per ciascun punto e' possibile specificare un offset verticale da applicare prima del calcolo.

Poiche' i calcoli su una DEM a risoluzione variabile (RVR) possono risultare onerosi in termini di tempo  causa della dimensione dei dati coinvolti, e' reso disponibile un parametro opzionale indicante la risoluzione a cui effettuare la misura.

=== Parametri ===

* source: identificativo della DEM su cui effettuare il calcolo;
* x: ascissa del punto di vista;
* y: ordinata del punto di vista;
* z: (opzionale) offset verticale del punto di vista;
* xdst: ascissa del punto osservato;
* ydst: ordinata del punto osservato;
* zdst: (opzionale) offset verticale del punto osservato;
* resolution: (opzionale) risoluzione a cui si intende effettuare il calcolo.
* format: in cui si desidera la risposta: json, default;

=== Esempi ===

== CalcStats ==

Questa funzione calcola su un poligono le seguenti statistiche da una DEM:
 * valore massimo;
 * valore minimo;
 * coordinate di un punto con valore massimo;
 * coordinate di un punto con valore minimo;
 * valore medio;
 * format: in cui si desidera la risposta: json, default;

e' reso disponibile un parametro opzionale indicante la risoluzione a cui effettuare la misura.
=== Esempi ===