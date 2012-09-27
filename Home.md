'''''Copyright Notice'''. 
All information contained in this site is privileged, confidential, reserved and subject to copyright. [[BR]]
If you have reached this site in error, please notify the webadmin immediately and leave the site.[[BR]]
Any unauthorized use of the contents of this site is prohibited.''[[BR]][[BR]]


= 3D Raster Server =

 * [wiki:3dRasterServerSpec Specifiche e documenti] di planning del progetto 3D Raster Server.
 * [wiki:3dRasterServerInstall Istruzioni di installazione] 
 * [wiki:CsProcessletIntoDegreeTre Debug]

[[BR]]
[[BR]]

= Computing Server Project =

Questa e' la pagina ufficiale del progetto '''Computing Server'''. [[BR]]

[wiki:MinutesOfMeetings "> Minutes of Meetings"]

[wiki:PixImage "> CPixImage class documentation"]

[wiki:IppDocumentation "> Ipp documentation"]

[wiki:Diagrams "> Diagrams"]


== Dispatching delle Richieste ed esecuzione algoritmi ==

Il dispatcher traduce una richiesta in una invocazione di funzione, servendosi dell' AlgoAuthority che traduce l'identificativo del processo nel suo puntatore a funzione scriptabile.
La funzione scriptabile wrappa la funzione intrinseca vera e propria ("privata"), su cui si puo' pensare di non imporre vincoli di uniformita'.

L'algoritmo esegue il suo programma associato ad una _certa_ richiesta, questo da' la possibilita' di sapere lo stato e interrompere richieste asincrone.

La inProgressCallback durante lo svolgimento del calcolo viene invocata periodicamente ed ha il seguente scopo:

* esprimere lo stato di progresso del calcolo dell'algoritmo sulla particolare richiesta;
* verificare che la particolare richiesta non abbia ricevuto ordine di abort;

Questo meccanismo presuppone che ProgressCallback comunichi con un certo oggetto, il ''gestore delle richeste in corso'', per notificargli lo stato di avanzamento ed esser informato circa possibili abort ricevuti dall'esterno.

=== Caricamento dei Plugins contenenti Drivers (Geo)RasterLib ===
Nel seguito di questa sezione si useranno indifferentemente i termini '''modulo''' e '''plugin''' come sinonimi, mentre il '''driver''' e' il contenuto del plugin che deve essere registrato presso la libreria caricante {{{(Geo)RasterLib}}}.
La libreria {{{(Geo)RasterLib}}} esegue il caricamento dei plugin all'atto della inizializzazione della libreria, ossia nel metodo: {{{Init(Geo)RasterLib}}}.
I moduli presi in esame come plugins contenenti drivers devono avere il nome che termina in {{{Driver}}} e devono essere contenuti nelle directory indicate dai metodi, rispettivamente:
*  per la RasterLib, nella directory {{{inPluginDirectory}}}:
{{{ 
int InitRasterLib( const char* diskCachePath,
                         int diskCacheSizeMB, 
                         int memoryCacheSizeMB, 
                         void* otherParams, 
                         const char* inPluginDirectory); 
}}}
* per la GeoRasterLib, nella lista di directories {{{inPluginDirectories}}}:
{{{ 
int InitGeoRasterLib( const char* inProjDirPath,
                            const char* diskCachePath,
                            int diskCacheSizeMB, 
                            int memoryCacheSizeMB, 
                            void* otherParams,
                            const char** inPluginDirectories);
}}}

Un plugin per poter essere caricato e scaricato correttamente dalla RasterLib deve esportare le seguenti funzioni con linking {{{C}}}:

* {{{ int CcSdkDriverRegisterPlugin( void* inModuleHandle ); }}} ha lo scopo di notificare al plugin la sua registrazione; la libreria RasterLib comunica al plugin il suo handle platform dependent di registrazione (HMODULE per WIN32, void* per linux); e' responsabilita' del plugin mantenere memoria del proprio handle assegnato;
in tale funzione il plugin registra presso il singleton di libreria CDriverMgr la lista dei drivers esportati (in generale e' ammesso che un plugin esponga piu' di un driver).
* {{{ int CcSdkDriverUnregisterPlugin(); }}} ha lo scopo di notificare l' evento di scaricamento al plugin;

Il plugin {{{GeoRasterLib}}} ha l' ulteriore seguente vincolo: il modulo deve esportare una funzione con linking {{{C}}} di nome {{{CcSdkGeoRasterLibDriverPlugin}}}, in modo da dichiarare alla libreria caricante {{{(GeoRasterLib}}} il fatto che il modulo contiene drivers di tipo geografico; in caso contrario il plugin non sara' riconosciuto come di tipo {{{GeoRasterLib}}} e verra' immediatamente scaricato.
Si noti che la {{{GeoRasterLib}}}, oltre al caricamento e inizializzazione dei drivers, eseguiti anche dalla sottostante RasterLib, effettua le seguenti ulteriori operazioni di pulizia:
* rimuove dalla lista dei drivers disponibili, i drivers non di tipo geografico: si noti che il driver impiegato per la cache puo' venire rimosso dalla lista dei drivers disponibili (se non di tipo geografico), in tal caso non potra' essere usato nelle normali operazioni di gestione dei RasterSource da parte dell' applicazione client, ma viene comunque usato per le operazioni di caching da parte della libreria {{{(Geo)RasterLib}}};
* scarica i plugins NON segnati come {{{GeoRasterLib}}} (ossia che non esportano la segnatura della funzione {{{CcSdkDriverUnregisterPlugin}}}, eventualmente eccettuato quello che espone il driver di cache (nel caso non sia geografico) ;

E' conveniente, ma ovviamente non necessario, porre in fase di stesura del driver tutto il codice preposto al caricamento/scaricamemento del modulo (ossia le sopraviste funzioni {{{CcSdkDriverRegisterPlugin}}}, {{{CcSdkDriverUnregisterPlugin}}}, l'eventuale {{{CcSdkGeoRasterLibDriverPlugin}}} e l'instanziazione di tutte le variabili globali di modulo, in un file a parte, indicativamente {{{ModuleMain.cpp}}}.

=== Caricamento degli algoritmi ===

L'aggiunta di algoritmi da plugin viene fatta tramite l'invocazione da parte dell' AlgoAuthority di una funzione esposta dal particolare plugin (.dll):

{{{
// dll
CcSdkRegisterAlgoPlugin( AlgoAuthority* inAlgoMgr )//// provide the algo install when dll is loaded.
}}}

il linking dinamico di tale funzione si vuole venga fatto, da parte dell' AlgoAuthority:
* richesta dell' indirizzo tramite {{{ procAddress  = GetProcAddress( algoPluginDllHandle, "CcSdkRegisterAlgoPlugin" );}}}, che deve essere esposta dall dll; 
* casting al tipo opportuno {{{(int(*)( AlgoAuthority* inAlgoMgr ))( procAddress ) }}}
* invocazione, che provvedera' all'aggiunta degli algoritmi contenuti nella dll, presso la AlgoAuthority;

{{{
//scriptable Api

int	Algo( Request* inReqContext, 
				const string& inDataInputs,
				const string& inResponseParams, 
				string& outResponse,
				string& outAlgoLog,
				ProgressCallback* inProgressCallback );///< returns error code


typedef int ProgressCallback( Request* inReqContext, char* outLog, double* outPerc );

// private intrinsic API
int PrivAlgo( Request* inReqContext, Callback* inProgressCallback, ... );



Algo *RetrieveAlgoByName( const string& inAlgo );
Register( Algo* inAlgo, const string& inAlgoNs, const string& inAlgoId, const string& inAlgoDescription );
}}}
