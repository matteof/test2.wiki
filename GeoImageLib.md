[[TOC]]
== Note sul formato Gbr ==
Il formato GBR è un formato in grado di gestire raster di grandi dimensioni (testato fino a 10^7^ x 10^7^ pixels), come un’unica immagine, multi-risoluzione; il raster può rappresentare immagini di tipo RGB (o anche a scala di grigi), a 8bit per canale, con diversi tipi di compressione, come LZW (senza perdite) o JPEG.
Utilizzando la compressione JPEG, e facendo un confronto con le caratteristiche del formato ECW, si ha che il formato GBR:
 * A parità di qualità, l’occupazione disco è solo di poco superiore al formato ECW;
 * La velocità di decompressione è  di gran lunga superiore (da 5 a 10 volte) rispetto al ECW; discorso analogo vale per la velocità di compressione;
 * In scrittura, è modificabile localmente in maniera rapida;
 * Può essere utilizzato in modalità multi-threaded in parallelo;
 * Non ha problemi di licenza.
Il formato GBR è già in buona parte integrato nel ComputingServer, si tratta di fare in modo che possa essere ben integrato anche nel sistema SITI, e che possa di fatto costituire una valida e conveniente alternativa al formato ECW.
Il formato GBR è basato su file, e come tale non supporta caratteristiche di storicizzazione.

== GeoImageLib ==

=== API di accesso al formato Gbr ===

La documentazione in formato Doxygen e' disponibile a:

[http://www.geoflyer.it/abaco/3drasterserver/doc/GeoImageLib/html/index.html GeoImageLib]