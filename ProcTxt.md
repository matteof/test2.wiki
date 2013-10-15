== Generazione procedurale di Coverage Textures. ==

[[TOC]]

Allo scopo di fornire una generazione procedurale delle texture a partire da dati vettoriali di classificazione del terreno e' stato creato il processo del Computing Server '''GetProcViewMap''' contenuto nel plugin ProcViewAlogs.dll.

[[Image(proctxt.jpg)]]

=== Caricamento dei dati vettoriali ===
Il caricamento su db (Postgresql, Oracle) dei dati vettoriali classificati (ad esempio: '''ref_comu_D403.shp''' con la classificazione del territorio del Comune di Empoli) puo' avvenire tramite l' utility ogr2ogr con la stringa seguente:

{{{
ogr2ogr -update -append -f "PostgreSQL" PG:"dbname='%destDB%' host='localhost' port='5432' user='postgres' password='password'" ".\ref_comu_D403.shp" -nlt MULTIPOLYGON -sql "SELECT * FROM ref_comu_D403 " 
}}}

=== Configurazione del processo '''GetProcViewMap''' ===
La creazione in tempo reale delle texture necessita di alcune risorse grafiche per la definizione dei vari materiali, tali risorse devono essere configurate tramite un opportuno XML: '''ProceduralTextureDefs.xml'''
Inoltre si devono configurare i layer da disegnare definiti da:
 * sorgente su db;
 * materiale costitutivo che ne definisce lo stile di disegno;
Tale definizione dei layers e' contenuta nel file: '''ProceduralTextureLayerConfig.xml'''

Il processo '''GetProcViewMapAlgo''' si aspetta di trovare convenzionalmente le risorse di disegno e i suddetti files xml :
 * ProceduralTextureDefs.xml
 * ProceduralTextureLayerConfig.xml

nella cartella '''rsrc''' contenuta nella directory home del ComputingServer ( valore della variabile environment %CS_DLL_DIR%, tipicamente C:\ComputingServer\ )
 
=== File di configurazione di esempio ===
 * [http://www.geoflyer.it/trac/gmd/ComputingServer/attachment/wiki/ProcTxt/ProceduralTextureDefs.xml ProceduralTextureDefs.xml]
 * [http://www.geoflyer.it/trac/gmd/ComputingServer/attachment/wiki/ProcTxt/ProceduralTxtLayerConfig.xml ProceduralTxtLayerConfig.xml]
