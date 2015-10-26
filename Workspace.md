## Workspace

(XXX macro: "TOC")

Il file workspace.xml fornisce la configurazione delle risorse accessibili per id al computing server.
Esso deve essere presente nella directory di installazione del [[ComputingServer]] (ci si aspetta che tale directory sia contenuta nella variabile CS_DLL_DIR ), dove e' presente la libreria Processor.dll (es: C:\ComputingServer\ )


### Nodo DataStore

Il nodo **Datastore** definisce una risorsa, erogabile dai drivers e quindi tipicamente di tipo raster, impiegabile nell'esecuzione degli algoritmi.

es:

    <[[DataStore]] id="mesh_err_21" url="postgres/password@PG:192.168.211.101:5432/Raster_Format?name=mesh_toscana_err;pkId=21" name="mesh_err_21" format="3drf" shared="1" />


Attributi:

* **id** : identificativo unico della risorsa;
* **url*' : url della risorsa da aprire da passare al driver (vedi '*format**);
* **name** : nome umanamente leggibile della risorsa;
* **format** : driver da impiegare ("geogbr", "3drf", "geotiff", "gdal", "tin");
* **shared*' (parametro opzionale, per default: "0" ): il raster puo' essere aperto in modalita' '*shared**, ossia condivisa tra varie richieste . 

   Vantaggi:
   * il raster resta vivo per tutta la durata di funzionamento del computing server e cosi' la sua cache delle tile caricate, che puo' essere usata da piu' richieste con ovvio miglioramento delle performances; per una discussione sugli effetti dell'apertura shared, si veda il documento di benchmark [ComputingServerBenchmark_24.02.15.docx](http://www.geoflyer.it/svn_repos/ComputingServer/!svn/bc/3007/branches/ComputingServer_18.06.12/benchmark/ComputingServerBenchmark_24.02.15.docx):

   Svantaggi:
   * il raster e' aperto in sola lettura.
### Nodo Resource

Il nodo **Resource** definisce una risorsa generica impiegabile nell'esecuzione degli algoritmi.
Possibili tipi di risorse:
* [[DataBase]];
* Mesh;
* Configurazioni vettoriali procedurali.

#### Esempi
* Resource di tipo dataBase

    <Resource id="postgres_marte" url="postgres/password@192.168.211.38:5432/Raster_Format" name="RasterFormatDb" format="3drf" className="DataBase" />

Si noti come la definizione della risorsa di tipo database sia molto simile a quella del [[DataStore]], ma nell' url NON risulta indicato l' id univoco di un preciso raster (tramite il parametro pkid=...)

* Resource di tipo mesh

    <Resource id="toscana_mesh">
    			<Url>postgres/password@PG:192.168.211.101:5432/Raster_Format?name=toscana_mesh;pkId=10</Url>
    			<Name>toscana_mesh</Name>
    			<Format>mesh</Format>
    			<[[MetaData]] className="DbMapMeshInfo"/>
    		</Resource>



Attributi
* **id** : identificativo unico della risorsa del raster;

Sottonodi:
* **Url** : url della risorsa da aprire;
* **Name** : nome umanamente leggibile della risorsa;
* **Format** : tipo di oggetto (es: "Mesh");
* **MetaData*': l'attributi '*className** designa la classe dell'oggetto.
 
## Esempio


    <Project>
    	<Workspace
    		<!-- [[DataStore]] DEM Configurati -->
    		<[[DataStore]] id="bolzano" url="postgres/password@PG:192.168.211.101:5432/Raster_Format?name=;pkId=10" name="Bolzano a 2m" format="3drf" />
    		<[[DataStore]] id="toscana" url="E:/DATI/toscana/DEM_-_Toscana_32m.tif" name="Dem Toscana" format="geotiff" />
    		<[[DataStore]] id="sardegna" url="D:/GEODATA/SARDEGNA/dem_4m_GB_new.gbr" name ="Sardegna" format="geogbr" />
    		<[[DataStore]] id="toscana3drf_32m" url="postgres/password@PG:192.168.211.101:5432/Raster_Format?name=toscana3drf_32m;pkId=6;rwmode=r" name="Toscana a 32m" format="3drf" />
    		<[[DataStore]] id="sardegna3drf_2" url="postgres/password@PG:192.168.211.101:5432/Raster_Format?name=sardegna3drf_2;pkId=5" name="Sardegna a 2m" format="3drf" />
    		<[[DataStore]] id="sardegna3drf_32" url="postgres/password@PG:192.168.211.101:5432/Raster_Format?name=sardegna3drf_32;pkId=4" name="Sardegna a 32m" format="3drf" />
    		<[[DataStore]] id="sardegna3drf_no_date" url="postgres/password@PG:192.168.211.101:5432/Raster_Format?name=sardegna3drf_no_date;pkId=1" name="Sardegna a 32m (non storicizzato)" format="3drf" />
    		<[[DataStore]] id="provincia_roma" url="postgres/password@PG:192.168.211.101:5432/Raster_Format?name=provinciaroma_date;pkId=11" name="Provincia di Roma (storicizzato)" format="3drf" />
    		<[[DataStore]] id="provincia_roma_gbr" url="E:/DATI/roma/dem_rm_mare_grande.gbr" name="Provincia di Roma (gbr)" format="geogbr" />
    		<[[DataStore]] id="italia_centrale" url="postgres/password@PG:192.168.211.101:5432/Raster_Format?name=italia_centrale;pkId=12" name="Italia centrale (storicizzato)" format="3drf" />
    	
    		<!-- Raster degli errori e rispettive risorse per la generazione delle mesh -->
    		
    		<[[DataStore]] id="mesh_toscana_err" url="postgres/password@PG:192.168.211.101:5432/Raster_Format?name=mesh_toscana_err;pkId=24" name="mesh_toscana_err" format="3drf" />
    		<Resource id="toscana_mesh">
    			<Url>postgres/password@PG:192.168.211.101:5432/Raster_Format?name=toscana_mesh;pkId=10</Url>
    			<Name>toscana_mesh</Name>
    			<Format>mesh</Format>
    			<[[MetaData]] className="DbMapMeshInfo"/>
    		</Resource>
    		
    		
    		<[[DataStore]] id="mesh_err_21" url="postgres/password@PG:192.168.211.101:5432/Raster_Format?name=mesh_toscana_err;pkId=21" name="mesh_err_21" format="3drf" />
    		<Resource id="toscana_mesh_9">
    			<Url>postgres/password@PG:192.168.211.101:5432/Raster_Format?name=toscana_mesh;pkId=9</Url>
    			<Name>toscana_mesh_9</Name>
    			<Format>mesh</Format>
    			<[[MetaData]] className="DbMapMeshInfo"/>
    		</Resource>
    		<Resource id="italia_centrale_mesh">
    			<Url>postgres/password@PG:192.168.211.101:5432/Raster_Format?name=italia_centrale_mesh;pkId=15</Url>
    			<Name>italia centrale</Name>
    			<Format>mesh</Format>
    			<[[MetaData]] className="DbMapMeshInfo"/>
    		</Resource>
    
    		<!-- [[DataBase]] Configurati -->
    		<Resource id="postgres_marte" url="postgres/password@192.168.211.38:5432/Raster_Format" name="RasterFormatDb" format="3drf"  className="DataBase" />
    	
    	</Workspace>
    </Project>

