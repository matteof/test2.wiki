[[TOC]]

== CalcViewShedMap ==

La funzione di calcolo della mappa di visibilità prende come input una posizione (x,y) sul terreno, e un valore di altezza rispetto al terreno (punto target);  l’output di questa funzione è una bitmap (scala di grigio 8bit) con 0 in corrispondenza dei punti da cui il target non è visibile, e 255 dove invece il target risulta visibile.
La dimensione massima della bitmap da produrre è 8192 pixel di lato.

L’algoritmo e’ eseguito in un processo separato.

[[Image(viewshed1.png)]]
== Parametri ==

* source: identificativo della DEM su cui effettuare il calcolo;
* x: ascissa del punto di vista;
* y: ordinata del punto di vista;
* w: larghezza dell'immagine;
* maxRange (opzionale): distanza massima entro la quale si vuole effettuare il calcolo; se non specificato; la funzione itera finche' non trova un bacino strettamente incluso nell 'area di calcolo che viene via via incrementata ad ogni iterazione, altrimenti effettua subito il calcolo sull' area definita da maxrange;
* format: in cui si desidera la risposta: png, tiff (georiferita);

La risoluzione dell'immagine restituita e' implicitamente fissata da

{{{
resolution = maxRange*2 / w;
}}} 

Nel caso tiff sono presenti georeferenze e proiezione.
== Esempi ==