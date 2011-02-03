= Minutes of Meetings =

[[TOC]]

This section contains the minutes of meetings for the development of this project.[[BR]]
Every minute must follow the same scheme.
[[BR]]
[[BR]]

= Date: 02 Feb 2011 =
Orario: 9:30 - 11.30[[BR]]
'''Oggetto: introdurre le principali questioni riguardo il progetto Computing Server.'''[[BR]]
Presenti: Oreste, Matteo, Marco, Giorgio.[[BR]]

== Obiettivi ==
Il progetto si basa sulle esperienze del !GeoWerks e del 3DToolKit[[BR]]
L'obiettivo è di sviluppare una applicazione (o una libreria ?) che permetta di eseguire operazioni di elaborazione del !GeoWerks ( e del 3DToolkit ?). Il CS funzionerà su un server e dovrà essere in grado di gestire efficacemente numerose richieste contemporaneamente.[[BR]]

== Natura del Computing Server ==
In fase di progettazione bisognerà stabilire la natura del prodotto: una libreria-SDK, in analogia al 3DToolKit, o un'applicazione che esegue dei comandi? Un CS-applicazione faciliterebbe l'utilizzo con WPS-OGC, uno più libreria potrebbe avere altri utilizzi interni ( refactoring del !GeoWerks)[[BR]]

== Requisiti tecnici essenziali ==
-  Cross-Platform (Windows-Linux): Il CS dovrà funzionare su server Windows e linux.

-  32-64 bit: L'obiettivo è il funzionamento sia a 64 bit che a 32, in caso di problemi si privilegerà il 64bit. Il CS verrà sviluppato a 64 bit. Questo comporterà installazione windows7 a 64 bit e eventuale acquisto nuovi computer.

-  Concorrenza: Gestire più richieste in contemporanea, parallelizzare le operazioni per velocizzare. Questioni riguardo gestione concorrente per utilizzo memoria, CPU, accesso disco.

== Problematiche ==
- Natura del CS e livello di "profondità": da definire, legato agli scopi del progetto

- Gestione della memoria: numerose richieste e concorrenza, evitare frammentazione della memoria

- migrazione da IPL: 64bit forza l'abbandono dell'IPL. L'alternativa considerata è l'IPP. E' possibile utilizzare il layer IPL implementato utilizzando l'IPP, con varie limitazioni/problematiche.

- nuovo formato raster: gestire immagini molto grande, ridotto numero di files, bounds aggiornabili "dinamicamente" in tutte le direzioni. Ci sono documenti preliminari.

- vettoriali: opportuno mantenere l'utilizzo della gdal?

- vettoriali remoti: necessaria gestione di vettoriali remoti. La parte di I-O potrebbe essere contenuta in una libreria separata?

- funzionalità del 3DToolKit: le funzionalità del 3DToolKit verranno in qualche modo inseriti nel CS

- necessità di definire i file supportati ( rasters, vettoriali, TIN ? )

== Future indagini ==
- Indagare come i sistemi Erdas Apollo-Imagine gestiscono la concorrenza delle richieste: multiprocesso, multithread?
