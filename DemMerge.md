= Merging tra DEM con smoothing sui bordi = 

[[TOC]]
Nel processo di copia di una DEM, capita spesso che si generino delle discontinuita' a scalino sui bordi della zona copiata.
Per evitare questo inconveniente l'algoritmo di merging implementato nella funzione MergeDem effettura':
* la copia diretta dei punti della DEM sorgente sulla destinazione che si trovano a distanza maggiore di una certa distanza ''d'' '''dal bordo della DEM sorgente'''.
* la combinazione lineare dei punti che si trovano entro la distanza ''d'' dal bordo. Il coefficiente lineare vale 0 per i punti esattamente sul bordo e 1 alla distanza ''d'' dal bordo della DEM sorgente.

Poiche' per bordo di una DEM non si intende semplicemente il contorno del raster, ma tutte le zone di confine tra parti valide di DEM e parti non valide, o non esistenti, il calcolo della suddetta distaza deve tenere conto della validita' dei punti della DEM.

== MergeDem ==

Non e' necessario che i raster sorgente e destinazione siano nello stesso sistema di coordinate.

=== Parametri ===

* source : path assoluto o ID del raster sorgente;
* destination : path assoluto o ID del raster dem destinazione;
* dstBox: area di interesse sul raster destinazione;
* mergePixels: larghezza in pixels della zona di combinazione lineare '''dal bordo della DEM sorgente''';
* upradeRes (opzionale) : se = 1 e la destinazione e' di tipo RVR, prima della copia essa viene upgradata nella area di interesse alla risoluzione della dem sorgente;

Ritorna in formato plain/text "ok", se non ci sono stati errori.




== Esempi ==

