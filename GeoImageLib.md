[[TOC]]
== Formato Gbr ==
Il formato GBR è un formato in grado di gestire multi-risoluzione di grandi dimensioni (testato fino a 10^7^ x 10^7^ pixels), come un’unica immagine; il raster può rappresentare immagini di tipo RGB (o anche a scala di grigi), a 8bit per canale, con diversi tipi di compressione, come LZW (senza perdite) o JPEG.
Utilizzando la compressione JPEG, in confronto al formato ECW, si ha che il formato GBR ha i seguenti vantaggi:
 * a parità di qualità, l’occupazione disco è solo di poco superiore al formato ECW;
 * la velocità di decompressione è  di gran lunga superiore (da 5 a 10 volte) rispetto al ECW; discorso analogo vale per la velocità di compressione;
 * in scrittura, è modificabile localmente in maniera rapida;
 * può essere utilizzato in modalità multi-threaded in parallelo;
 * non ha problemi di licenza.

Il formato GBR è basato su file e non supporta caratteristiche di storicizzazione.

== GeoImageLib ==

=== API di accesso al formato Gbr ===

La documentazione in formato Doxygen e' disponibile a:

[http://www.geoflyer.it/abaco/3drasterserver/doc/GeoImageLib/html/index.html GeoImageLib home]

[http://www.geoflyer.it/abaco/3drasterserver/doc/GeoImageLib/html/_geo_image_lib_8h.html GeoImageLib API]