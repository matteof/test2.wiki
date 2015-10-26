# Raster a Risoluzione Variabile.

(XXX macro: "TOC")

## Scopo della risoluzione variabile
Lo scopo della risoluzione variabile (Raster Variable Resolution, RVR) consiste nel poter utilizzare, nei raster, degli incrementi locali di risoluzione.
Questo significa, ad esempio, che se abbiamo un raster originariamente con risoluzione 8 m/pixel, in una certa zona è possibile incrementare la sua risoluzione, ad esempio a 2 m/pixel, senza richiedere che il raster venga interamente upgradato a 2 m/pixel, ma che tale upgrade avvenga solo nella zona d’interesse.
Quindi, in altri termini, l’obiettivo della risoluzione variabile, consiste nel risparmiare spazio disco per la memorizzazione di layer raster in cui solo localmente è necessario incrementare la risoluzione.

## Promozione di  un RVR
Con promozione di un RVR si indica il processo secondo cui si effettua un incremento locale di risoluzione, per avere zone in cui la risoluzione è maggiore rispetto alla risoluzione nativa.  Tipicamente la promozione avviene indicando un rettangolo, o in generale un poligono, e la risoluzione che si vuole raggiungere.  Conseguentemente, vengono individuate tutte le tile che devono essere promosse, ossia quelle per cui occorre generare delle sotto tile (nodi figli); la promozione non implica soltanto la creazione delle sotto tile, ma anche il loro riempimento con i dati disponibili sulla precedente frontiera; in altri termini, un RVR, dopo la promozione, deve essere immediatamente utilizzabile, anche se si sa che le tile generate saranno poi modificate.
Soltanto le sotto-tile strettamente necessarie saranno create, con il risultato che si potranno avere tile parzialmente di frontiera, ossia tali che solo in parte sono coperte da sotto-tile.  
Per tile che sono interamente contenute all’interno del raster (cioè non toccano i bordi), condizione necessaria e sufficiente affinché una tile sia parzialmente di frontiera è che abbia un numero di sotto-tile variabile tra 1 e 3; in generale, se N (con N>1) è il numero massimo di sotto-tile che una tile può avere, si dice che è parzialmente di frontiera se ha un numero di sotto tile compreso tra 1 e N-1.

### Vincoli  
La promozione di un RVR può avvenire indicando una risoluzione target che sia rappresentabile come  


    s / 2^n

dove s è la risoluzione originale e n è un numero intero (il rapporto di scala tra i livelli della piramide è fissato a 2).


## Relazione con la gestione dei raster storici
I RVR si integrano con la gestione dei raster storici (si veda [Formato Raster Geografici per 3D Raster Server](http://www.geoflyer.it/svn_repos/ComputingServer/branches/ComputingServer_18.06.12/formats/DbMAPRaster/doc/FormatoRaster_3DRasterServer_v111.doc)), e devono applicarsi gli stessi concetti, sia per la modifica, sia per l’accesso.  Questo significa che, ad esempio, aprendo un RVR ad una certa data, la situazione di risoluzione variabile e' quella presente per la data specificata.  

## Esempi

### Dem a risoluzione variabile

[[attachments/Rvr/rvr_demo.png]]

In questo raster con risoluzione nativa di 32 m/px sono state effettuate operazioni di manipolazione della DEM (scavi e invasi) a risoluzione piu' spinta : 2 m/px.
Nello screenshot in questione sono presnti aree a 16m/px, 8m/px e 2m/px.

### Generazione di mesh da Dem a risoluzione variabile

[[attachments/Rvr/multimesh.png]]

Il processo WPS [[GetFullMesh]] consente di ricavare la mesh non semplificata dalla Dem tramite una completa triangolazione di Delaunay.
In tal modo e' possibile preservare le regioni dettagliate presenti nei raster a risoluzione variabile, come nell'esempio dove si osserva la mesh ricavata da una regione a 32 m/px contigua ad una regione di di 8 m/px

## Riferimenti
* [Raster Variable Resolution: Specifications and Design](http://www.geoflyer.it/svn_repos/ComputingServer/branches/ComputingServer_18.06.12/docs/RasterVariableResolution_Specs.docx)
* [Formato Raster Geografici per 3D Raster Server](http://www.geoflyer.it/svn_repos/ComputingServer/branches/ComputingServer_18.06.12/formats/DbMAPRaster/doc/FormatoRaster_3DRasterServer_v111.doc)
* [rvr_demo.png](attachments/Rvr/rvr_demo.png)
* [multimesh.png](attachments/Rvr/multimesh.png)