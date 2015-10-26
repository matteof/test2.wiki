(XXX macro: "TOC")

## File di configurazione Workspace (project.xml)

    <?xml version="1.0" encoding="utf-8"?>
    <Project projFile="D:\GEODATA\GeoApp1.gwp">
      <Version>2.0.10.2</Version>
      <Relationspace>
        <Relation class="CHasAlpha" relationId="hasalpha" />
      </Relationspace>
      <Workspace>
        <Resource className="CGeoRasterSource" uniqueId="sardegna">
          <Abstract>Descrizione</Abstract>
          <Format>geogbr</Format>
          <Category>DEM</Category>
          <Category>...</Category>               /// other categories
          <Url>Z:/REGIONE_SARDEGNA/dem_4m_GB_new.gbr</Url>
          <[[MetaData]]>
            <[[MetaDatum]] id="AbstractMetaDatumInstance">
    		    ...
    	</MetaDatum>
          </MetaData>
        </Resource>
        <Resource className="CGeoRasterSource" uniqueId="alpha_layer">
          <Format>geogbr</Format>
          <Category>IMAGE</Category>
          <Url>http://remote/REGIONE_SARDEGNA_alpha.gbr</Url>
          <[[MetaData]]>
            <[[MetaDatum]] id="defaultCrs">EPSG:3003</MetaDatum> /// in order to provide an override, or default, for remote, or readonly (i.e: cannot add .xml metas) resources.
    		    ...
          <[[MetaData]]>
        </Resource>
      </Workspace>
      <Relations>
        <Instance relationId="hasalpha" subject="sardegna">
          <Object id="alpha_layer"></object>
        </Instance>
      </Relations>
    </Project>


## File di configurazione del process (process.xml)

    <?xml version="1.0" encoding="utf-8"?>
    <Process class="Rendering">
      <Version>1.0.0.1</Version>
      <[[MetaData]]>
        <[[MetaDatum]] id="AbstractMetaDatumInstance">
    	    ...
        </MetaDatum>
      </MetaData>
      <Parameters>
        <Param name="param1" value="value1" type="string" />
        <Param name="Rendering" type="xml" >
    		    ... Nodo XML di decsrizione stile di rendering ... magari tramite OGC SLD
        </Param>
      </Parameters>
      <Resources>
        <Resource id="sardegna"/>                    ///?<-- lista delle risorse per id a cui il processo dichiara di potersi applicare
    ...
    
                                                     ///OPPURE (MUTUAMENTE ESCLUSIVO)
        <Resource category="DEM" />                  ///<?-- categories di risorse a cui il processo si puo' applicare
      </Resources>
      <Relations>
        <Instance relationId="hasalpha" resourceId="sardegna">
          <Object resourceId="alpha_layer2"></Object>
        </Instance>
      </Relations>
    </Process>
    


### Note
In discussioni successive e' stato definito che l' istanza di relazione e' IDENTIFICATA dalla coppia (pair):

"RISORSA SOGGETTO" , "ID DELLA RELAZIONE"

Una certa risorsa puo' avere solo una istanza di un tipo di relazione.

La risorsa in genere, sara' identificata tramite un [[ResourceId]]:


    typedef string [[ResourceId]];


La classe di appartenenza della relazione sara' identificata tramite un [[RelationId]]:



    typedef string [[RelationId]];


Tale coppia, dal nome convenzionale di [[RelationInstanceId]] , sara' rappresentata dalla pair STL:


    typedef pair<ResourceId,RelationId> [[RelationInstanceId]];

Il contenitore dell'istanze di relazione sara' quindi rappresentatato
come una mappa :


    map<RelationInstanceId , vector<ResourceId> > mRelations


#### Esempio
se si vuol sapere se il layer "sardegna" ha un Alpha (relazione: "hasalpha") :


    mRelations.find( pair( "sardegna", "hasalpha" ))

