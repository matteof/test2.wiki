[[TOC]]

== File di configurazione Workspace (project.xml) ==
{{{
<?xml version="1.0" encoding="utf-8"?>
<Project projFile="D:\GEODATA\GeoApp1.gwp">
  <Version>2.0.10.2</Version>
  <Relationspace>
    <Relation class="CIsAlpha" id="isalpha" />
  </Relationspace>
  <Workspace>
    <Resource className="CGeoRasterSource" uniqueId="sardegna">
      <Abstract>Descrizione</Abstract>
      <Format>geogbr</Format>
      <Category>DEM</Category>
      <Url>Z:/REGIONE_SARDEGNA/dem_4m_GB_new.gbr</Url>
      <MetaData>
        <MetaDatum id="AbstractMetaDatumInstance">
		    ...
	</MetaDatum>
      </MetaData>
    </Resource>
    <Resource className="CGeoRasterSource" uniqueId="alpha_layer">
      <Format>geogbr</Format>
      <Category>IMAGE</Category>
      <Url>Z:/REGIONE_SARDEGNA/alpha.gbr</Url>
      <MetaData>
        <MetaDatum id="">
		    ...
	</MetaDatum>
      <MetaData>
    </Resource>
  </Workspace>
  <Relations>
    <Instance id="isalpha" subject="sardegna">
      <object id="alpha_layer"></object>
    </Instance>
  </Relations>
</Project>
}}}

== File di configurazione del process (process.xml) ==
{{{
<?xml version="1.0" encoding="utf-8"?>
<Process class="Rendering">
  <Version>1.0.0.1</Version>
  <MetaData>
    <MetaDatum id="AbstractMetaDatumInstance">
	    ...
    </MetaDatum>
  </MetaData>
  <Parameters>
    <Param name="param1" value="value1" type="string" />
    <Param name="Rendering" type="xml" >
		    ... Nodo XML di desrizione stile di rendering ... magari tramite OGC SLD
    </Param>
  </Parameters>
  <Resources>
    <Resource id="sardegna"/>                    ///?<-- lista delle risorse per id a cui il processo dichiara di potersi applicare
...

                                             ///OPPURE
    <Resource category="DEM" />                  ///<?-- categories di risorse a cui il processo si puo' applicare
  </Resources>
  <Relations>
    <Instance id="isalpha1">
      <LeftSide>
        <Term id="sardegna" />
      </LeftSide>
      <RightSide>
        <Term id="alpha_layer" />
      </RightSide>
    </Instance>
    <Override id="isalpha"></Override>
  </Relations>
</Process>

}}}