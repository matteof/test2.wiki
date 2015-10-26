(XXX macro: "TOC")
## Materiali
I materiali disponibili per il rendering procedurale sono definiti nel file allegato:
[[ProceduralTextureDefs]].xml

### Procedure
I nodi Procedure identificano (vedi attributo 'id') materiali utilizzati per il "disegno" del terreno.
Quindi dopo un preambolo per il caricamento delle immagini troverai che la prima procedura/materiale disponibile è: "farmland_1".
Elenco qui i materiali disponibili per la rasterizzazione del terreno:
*	farmland_1
*	GRASS_DEAD
*	GRASSMULTIRES_BING_004
*	GRASSMULTIRES_BING_003
*	RASSMULTIRES_BING_002
*	GRASSMULTIRES_BING_001
*	plowed_1
*	dry_farmland_1
*	VITE
*	GRASS
*	ARBORETO_CONSOCIABILE
*	COLTIVAZIONI_ARBOREE_SPECIALIZZATE   
*	ERBA_INCOLTA
*	Boschi_1
*	farmland_1mr
*	farmland_2mr
*	plowed_1mr
*	plowed_2mr
*	plowed2_mr
*	plowed2_2mr
*	Asphalt
*	Acqua
*	Acqua2

(Le differenze a volte sono minime)

### [[VegetationProcedure]]
I nodi [[VegetationProcedure]] identificano (vedi attributo 'id') i materiali utilizzati per la vegetazione sopra il terreno (ossia che proietta ombra).
Dopo i nodi Procedure i troverai che la prima procedura/materiale per la vegetazione  disponibile è: "VegProcTest".
Elenco qui le procedure vegetali disponibili:

    [[VegProcTest]]
    fruit
    bosco
    bosco3
    bosco2

<[[BuildingsProcedures]]>
I nodi [[BuildingsProcedures]] identificano (vedi attributo 'id') i materiali utilizzati per gli edifici.


## Mapping con particelle
Il mapping tra particella e materiale devi modificare il file che allego:
[[ProceduralTxtLayerConfig]].xml

Attualmente questo file è unico e contiene tutti i mapping (ossia per tutte le tabelle caricate nel DB).
In futuro creeremo un "progetto" per ogni tabella di interesse.

Per modificare il mapping devi modificare i nodi:


    <Coverage.../>


e


    <Vegetation .../>


### Tabelle
Il nodo <[[VectorSource]]> definisce il mapping tra un db/tabella e un identificatore ("id").

### Coverage  
Questo nodo definisce il mapping tra una WHERE sulla tabella impostata nel nodo <[[VectorSource]]> e un materiale.
Ad esempio il nodo:


    <Coverage class="ProceduralTexture" id="a" vectorLayerId="proc_samples" overrideFilterString="id=1" procTxtId="farmland_1" seedMode="random" rotationMode="maxLenSegm"/>


definisce che per tutte le geometrie con "id=1" nella tabella "proc_samples" il materiale di coverage (ossia di rasterizzazione del terreno) da usare è "farmland_1".

(La WHERE è nell'attributo overrideFilterString)

### Vegetation
Questo nodo definisce il mapping tra una WHERE sulla tabella impostata nel nodo <[[VectorSource]]> e la vegetazione da "sovrapporre" al coverage del terreno.
Ad esempio il nodo:


    <Vegetation class="ProceduralVegTexture"  id="OLIVI"                                             vectorLayerId="ref_comu_e263" overrideFilterString="cod_variet=420" procTxtId="frut" rotationMode="maxLenSegm" distance="-1,-1" varDistance="-1,-1" height="-1" varHeight="-1"/>       


definisce che per tutte le geometrie con "cod_variet=651" nella tabella "ref_comu_e263" la vegetazione è del tipo definito nella procedura "frut" con una certa regolarità definita dagli attributi distance, varDistance, height, varHeight.

### Buildings
Questo nodo definisce il mapping tra una WHERE sulla tabella impostata nel nodo <[[VectorSource]]> e la procedura degli edifici.
Ad esempio il nodo:

    <Buildings  class="ProceduralBldTexture"  id="FABBRICATI_ISOLATI" 
                 vectorLayerId="ref_comu_e263" overrideFilterString="cod_variet=318" height="9" varHeight="9">
                <[[ProcTextureId]] id="redRoof3"/>
                <[[ProcTextureId]] id="redRoof2"/>
                <[[ProcTextureId]] id="redRoof"/>
            </Buildings>    

definisce che per tutte le geometrie con "cod_variet=318" nella tabella "ref_comu_e263" in fase di rasterizzazione si possono usare (in modo casuale) le tre procedure "redRoof3", "redRoof2", "redRoof".

Come puoi vedere è possibile definire il mapping tra più materiali ed un'unica WHERE. Questo permette di generare una certa casualità (però ripetibile, ossia se rivedi la mappa due volte il risultato è lo stesso), per evitare che codici di coltivazioni molto usati risultino estremamente monotoni (ad esempio "arabile").

### Ways

[[attachments/ProcTxtConf/proc_roads.jpg]]

Questo nodo definisce il mapping tra una WHERE sulla tabella impostata nel nodo <[[VectorSource]]> e la procedura delle strade.
Sono stati aggiunti i parametri: **priority*' per determinare l'ordine di disegno, '*roadwayWidth** per definire la larghezza della strada.

Ad esempio il nodo:


    <Ways class="ProceduralWayTexture"  id="cycleway_asphalt" vectorLayerId="OSM_NETHERLAND"
    overrideFilterString="(highway='cycleway') AND (surface IS NULL OR surface='asphalt') AND (layer IS NULL OR layer !='-1')"
    procTxtId="CYCLEWAY" seedMode="local" roadwayWidth="5.25" priority="210"/>


definisce una strada ciclabile asfaltata di larghezza 5.25 (m, vedi **roadwayWidth="5.25"**).


[Link di esempio di generazione procedurale delle strade:](http://www.geoflyer.it/stoc3/DbMAP_CsWps/view_proc_olanda.jsp?serverUrl=http://www.geoflyer.it/stoc3/3draster_deegree-wps/)
* [ProceduralTextureDefs.xml](attachments/ProcTxtConf/ProceduralTextureDefs.xml)
* [ProceduralTxtLayerConfig.xml](attachments/ProcTxtConf/ProceduralTxtLayerConfig.xml)
* [proc_roads.jpg](attachments/ProcTxtConf/proc_roads.jpg)