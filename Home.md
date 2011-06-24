'''''Copyright Notice'''. 
All information contained in this site is privileged, confidential, reserved and subject to copyright. [[BR]]
If you have reached this site in error, please notify the webadmin immediately and leave the site.[[BR]]
Any unauthorized use of the contents of this site is prohibited.''[[BR]][[BR]]

= Computing Server Project =
[[TOC(heading="Table of Contents")]]

Questa e' la pagina ufficiale del progetto '''Computing Server'''. [[BR]]

[wiki:MinutesOfMeetings "> Minutes of Meetings"]

[wiki:PixImage "> CPixImage class documentation"]

[wiki:IppDocumentation "> Ipp documentation"]

[wiki:Diagrams "> Diagrams"]


== Dispatching delle Richieste ed escuzione algoritmi ==

Il dispatcher traduce una richiesta in una invocazione di funzione, servendosi dell' AlgoAuthority che traduce l'identificativo del processo nel suo puntatore a funzione scriptabile.
La funzione scriptabile wrappa la funzione intrinseca vera e propria ("privata"), su cui si puo' pensare di non imporre vincoli di uniformita'.

L'algoritmo esegue il suo programma associato ad una _certa_ richiesta, questo da' la possibilita' di sapere lo stato e interrompere richieste asincrone.

La inProgressCallback durante lo svolgimento del calcolo viene invocata periodicamente ed ha il seguente scopo:

* esprimere lo stato di progresso del calcolo dell'algoritmo sulla particolare richiesta;
* verificare che la particolare richiesta non abbia ricevuto ordine di abort;

Questo meccanismo presuppone che ProgressCallback comunichi con un certo oggetto, il ''gestore delle richeste in corso'', per notificargli lo stato di avanzamento ed esser informato circa possibili abort ricevuti dall'esterno.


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
