== Rendering procedurale di geometrie provenieneti da servizi !DbGis ==
Da Luglio 2015 sarà possibile utilizzare geometrie fornite da servizi !DbGis come fonte per il rendering procedurale; le versioni precedenti del server supportano l'accesso diretto a geometrie Postgis e Oracle. 

Non tutti i servizi !DbGis sono adatti al rendering procedurale, data la genericità di tali servizi; ad esempio è possibile definire servizi !DbGis che non restituiscono geometrie, ma l'anagrafica di un cliente. Per questo motivo in questa pagina definiamo le caratteristiche dei servizi !DbGis pubblicabili tramite il Rendering Procedurale

=== Specifiche di un servizio !DbGis pubblicabile ===
Un servizio !DbGis può essere usato dal Server Procedurale se: 
 - Supporta un filtro spaziale.
 - Supporta in input il binding con nessun parametro oppure con un parametro di tipo ''intero'' (corrisponde alla selezione del cod_variet del modello dati di Siti Agri) da specificare al momento della definizione nell'interfaccia di configurazione dei layer del server.
 - Supporta opzionalmente un ulteriore binding con parametro di tipo ''datetime'' da specificare a runtime nella richiesta http, non a livello di configurazione.

Elencando le possibili combinazioni i servizi !DbGis renderizzabili dal procedurale sono:
 - 0 parametri di input; servizio con filtro spaziale.
 - 1 parametro di input di tipo ''intero'', il cui valore deve essere specificato nell'interfaccia di configurazione; servizio con filtro spaziale
 - 1 parametro di input di tipo ''datetime'', il cui valore può opzionalmente essere passato a runtime al server procedurale nel URL http; servizio con filtro spaziale
 - 2 parametri: 1 parametro di input di tipo ''intero'', il cui valore deve essere specificato nell'interfaccia di configurazione  + 1 parametro di input di tipo ''datetime'', il cui valore può opzionalmente essere passato a runtime al server procedurale nel URL http; servizio con filtro spaziale
