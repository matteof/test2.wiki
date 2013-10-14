== Generazione procedurale di Coverage Textures. ==

[[TOC]]

Allo scopo di fornire una generazione procedurale delle texture a partire da dati vettoriali di qualificazione del terreno e' stato creato il processo del Computing Server '''GetProcViewMap'''.

[[Image(proctxt.jpg)]]

=== Configurazione del processo '''GetProcViewMap''' ===
La creazione in tempo reale delle texture necessita di alcune risorse grafiche per la definizione dei vari materiali, tali risorse devono essere configurate tramite un opportuno XML: '''ProceduralTextureDefs.xml'''
Inoltre si devono configurare i layer da disegnare definiti da:
 * sorgente su db;
 * materiale costitutivo che ne definisce lo stile di disegno;
Tale definizione dei layers e' contenuta nel file: '''ProceduralTextureLayerConfig.xml'''

Il processo '''GetProcViewMapAlgo''' si aspetta di trovare le risorse di disegno e i suddetti files xml :
 * ProceduralTextureDefs.xml
 * ProceduralTextureLayerConfig.xml

Si devono trovare nella cartella '''rsrc''' contenuta nella directory home del ComputingServer ( valore della variabile environment %CS_DLL_DIR%, tipicamente C:\ComputingServer\ )
 
==== Caricamento dei dati vettoriali ====
Il caricamento su db (Postgresql, Oracle) dei dati vettoriali classificati (ad esempio: '''ref_comu_D403.shp''' con la classificazione del territorio del Comune di Empoli) puo' avvenire tramite l' utility ogr2ogr con la stringa seguente:


{{{
ogr2ogr -update -append -f "PostgreSQL" PG:"dbname='%destDB%' host='localhost' port='5432' user='postgres' password='password'" ".\ref_comu_D403.shp" -nlt MULTIPOLYGON -sql "SELECT * FROM ref_comu_D403 " 
}}}

==== !ProceduralTextureDefs ====


{{{
<?xml version="1.0" encoding="UTF-8"?>
<ProceduralTextureDefs version="1.0.0">
	<Resources>
		<Texture2D id="Farmland0028_23_S_2cm" path="Farmland0028_23_S_2cm.jpg"/>
		<Texture2D id="forest_01_10cm" path="forest_01_10cm.jpg"/>
		<Texture2D id="forest_02_10cm" path="forest_02_10cm.jpg"/>
		<Texture2D id="forest0062_1_5cm_1024" path="forest0062_1_5cm_1024.jpg"/>
		<Texture2D id="grass_long_windy_2cm" path="grass_long_windy_2cm.jpg"/>
		<Texture2D id="grass_rocks_2cm_512" path="grass_rocks_2cm_512.jpg"/>
		<Texture2D id="grass_short_1cm_2048" path="grass_short_1cm_2048.jpg"/>
		<Texture2D id="grass_short_1cm_1024" path="grass_short_1cm_1024.jpg"/>
		<Texture2D id="ground_brown_2cm_2048" path="ground_brown_2cm_2048.jpg"/>
		<Texture2D id="line_spatter_mask" path="line_spatter_mask.jpg"/>
		<Texture2D id="rounded_leaves_2cm" path="rounded_leaves_2cm.jpg"/>
		<Texture2D id="round_dark_leaves_2cm" path="round_dark_leaves_2cm.jpg"/>
		<Texture2D id="lines_shade_5" path="lines_spatter_88-40_shade_5.jpg"/>
		<Texture2D id="dry_farmland_0004_9_512" path="dry_farmland_0004_9_512.jpg"/>
		<Texture2D id="overgrown_grass_2cm_256" path="overgrown_grass_2cm_256.jpg"/>
		<Texture2D id="plowed_512" path="plowed_512.jpg"/>
		<Texture2D id="plowed_016_Offset" path="plowed/plowed_016_Offset.jpg"/>
		<Texture2D id="plowed_001_Offset" path="plowed/plowed_001_Offset.jpg"/>
		<Texture2D id="Farmland0028_001" path="Farmland0028_23_S_2cm/Farmland0028_001.jpg"/>
		<Texture2D id="Farmland0028_008" path="Farmland0028_23_S_2cm/Farmland0028_008.jpg"/>
		<Texture2D id="Farmland0038_23_S__001" path="Farmland0038_23_S/Farmland0038_23_S__001.jpg"/>
		<Texture2D id="Farmland0038_23_S__008" path="Farmland0038_23_S/Farmland0038_23_S__008.jpg"/>
		<Texture2D id="AsphaltCloseups0081_3_S_002" path="AsphaltCloseups0081_3_S/AsphaltCloseups0081_3_S_002.jpg"/>
	</Resources>
	<Procedures>
		<Procedure clamp="1" id="farmland_1" class="MyProcedureTest" externalBorder="0.5">
			<ModulateLayer clamp="1">
				<SymplexNoise name="mod_noise" clamp="1" colorScale="0.1" colorOffset="0.9" wavelengths="200" amplitudes="1" extraSeed="0"/>
				<Texture2DLayer clamp="1">
					<Transform trans="0,0" rot="0" scale="0.0625,0.0625"/>
					<Texture2D id="Farmland0028_23_S_2cm"/>
				</Texture2DLayer>
			</ModulateLayer>
		</Procedure>
		<Procedure clamp="1" id="RED" class="MyProcedureTest" internalBorder="3" internalBorderContrast="10">
			<RgbLayer clamp="1" rgb="255,0,0"/>
			<RgbLayer name="bordo blu" clamp="1" rgb="85,0,255"/>
		</Procedure>
		<Procedure clamp="1" id="plowed_1" class="MyProcedureTest" externalBorder="0.5">
			<ModulateLayer clamp="1">
				<SymplexNoise name="mod_noise" clamp="1" colorScale="0.1" colorOffset="0.9" wavelengths="150" amplitudes="1" extraSeed="0"/>
				<Texture2DLayer clamp="1">
					<Transform trans="0,0" rot="35" scale="0.05,0.05"/>
					<Texture2D id="plowed_512"/>
				</Texture2DLayer>
			</ModulateLayer>
		</Procedure>
		<Procedure clamp="1" id="dry_farmland_1" class="MyProcedureTest">
			<ModulateLayer clamp="1">
				<SymplexNoise name="mod_noise" clamp="1" colorScale="0.1" colorOffset="0.9" wavelengths="100,33" amplitudes="0.9,0.45" extraSeed="0"/>
				<Texture2DLayer clamp="1">
					<Transform trans="0,0" rot="15" scale="0.03125,0.03125"/>
					<Texture2D id="dry_farmland_0004_9_512"/>
				</Texture2DLayer>
			</ModulateLayer>
		</Procedure>
		<Procedure clamp="1" id="VITE" class="MyProcedureTest" internalBorder="4" internalBorderContrast="1.85" externalBorder="0.4">
			<MixLayer clamp="1">
				<ModulateLayer clamp="1">
					<SymplexNoise name="mod_noise" clamp="1" colorScale="0.15" colorOffset="0.85" wavelengths="100" amplitudes="1" extraSeed="0"/>
					<Texture2DLayer clamp="1">
						<Transform trans="0,0" rot="0" scale="0.03125,0.03125"/>
						<Texture2D id="grass_short_1cm_1024"/>
					</Texture2DLayer>
					<Texture2DLayer clamp="1" colorScale="0.5" colorOffset="0.5">
						<Transform trans="-11,0" rot="90" scale="0.25,0.25"/>
						<Shadow height="1" maxOffsetModule="2"/>
						<Texture2D id="lines_shade_5"/>
					</Texture2DLayer>
				</ModulateLayer>
				<ModulateLayer clamp="1">
					<SymplexNoise name="mod_noise" clamp="1" colorScale="0.08" colorOffset="0.92" wavelengths="20" amplitudes="1" extraSeed="0"/>
					<Texture2DLayer clamp="1">
						<Transform trans="0,0" rot="0" scale="0.0625,0.0625"/>
						<Texture2D id="round_dark_leaves_2cm"/>
					</Texture2DLayer>
				</ModulateLayer>
				<Texture2DLayer clamp="1">
					<Transform trans="0,0" rot="90" scale="0.0625,0.0625"/>
					<Texture2D id="line_spatter_mask"/>
				</Texture2DLayer>
			</MixLayer>
			<ModulateLayer clamp="1">
				<SymplexNoise name="mod_noise" clamp="1" colorScale="0.15" colorOffset="0.85" wavelengths="100" amplitudes="1" extraSeed="0"/>
				<Texture2DLayer clamp="1">
					<Transform trans="0,0" rot="0" scale="0.03125,0.03125"/>
					<Texture2D id="grass_short_1cm_1024"/>
				</Texture2DLayer>
			</ModulateLayer>
		</Procedure>
		<Procedure clamp="1" id="GRASS" class="MyProcedureTest" internalBorder="1.5" externalBorder="0.5">
			<ModulateLayer clamp="1">
				<SymplexNoise name="mod_noise" clamp="0" colorScale="0.05" colorOffset="0.95" wavelengths="195,80" amplitudes="1,0.5" extraSeed="0"/>
				<MixLayer clamp="1">
					<Texture2DLayer clamp="1">
						<Transform trans="0,0" rot="0" scale="0.03125,0.03125"/>
						<Texture2D id="grass_short_1cm_1024"/>
					</Texture2DLayer>
					<BrtSatContr clamp="0" brightness="1.17" saturation="1" contrast="1">
						<Texture2DLayer clamp="1">
							<Transform trans="0,0" rot="30" scale="0.033,0.033"/>
							<Texture2D id="grass_short_1cm_2048"/>
						</Texture2DLayer>
					</BrtSatContr>
					<SymplexNoise name="mix_noise" clamp="1" wavelengths="50" amplitudes="1" extraSeed="0"/>
				</MixLayer>
			</ModulateLayer>
			<SumLayer clamp="0">
				<SumLayer name="DIFF 1-0" clamp="0">
					<Texture2DLayer name="LO-RES" clamp="0">
						<Transform trans="1.7,1.66" rot="0" scale="0.081,0.081"/>
						<Texture2D id="Farmland0038_23_S__008"/>
					</Texture2DLayer>
					<Texture2DLayer name="HI-RES ALL" clamp="0" mipmapClamp="1" mipmapClampMin="0" mipmapClampMax="10">
						<Transform trans="0,0" rot="0" scale="0.01,0.01"/>
						<Texture2D id="Farmland0038_23_S__001"/>
					</Texture2DLayer>
					<Texture2DLayer name="HI-RES Minus" clamp="0" colorScale="-1" colorOffset="0" mipmapClamp="1" mipmapClampMin="3" mipmapClampMax="10">
						<Transform trans="0,0" rot="0" scale="0.01,0.01"/>
						<Texture2D id="Farmland0038_23_S__001"/>
					</Texture2DLayer>
				</SumLayer>
				<SymplexNoise clamp="0" colorScale="0.01" colorOffset="0" wavelengths="1566,21,12" amplitudes="0.25,0.25,0.25" extraSeed="0"/>
			</SumLayer>
		</Procedure>
		<Procedure clamp="1" id="ARBORETO_CONSOCIABILE" class="MyProcedureTest" externalBorder="0.5">
			<MixLayer clamp="1">
				<RgbLayer clamp="1" rgb="102,120,97"/>
				<RgbLayer clamp="1" rgb="118,138,117"/>
				<BrtSatContr clamp="1" brightness="1" saturation="1" contrast="1">
					<MixLayer clamp="1">
						<SymplexNoise clamp="1" colorScale="1" colorOffset="0.5" wavelengths="200" amplitudes="1" extraSeed="3"/>
						<SymplexNoise clamp="1" colorScale="1" colorOffset="0.5" wavelengths="-1,5" amplitudes="1" extraSeed="3"/>
						<GrayLayer clamp="1" gray="123"/>
					</MixLayer>
				</BrtSatContr>
			</MixLayer>
		</Procedure>
		<Procedure clamp="1" id="COLTIVAZIONI_ARBOREE_SPECIALIZZATE" class="MyProcedureTest" externalBorder="0.5">
			<ModulateLayer clamp="1">
				<SymplexNoise name="mod_noise" clamp="1" colorScale="0.1" colorOffset="0.9" wavelengths="100,33" amplitudes="0.9,0.45" extraSeed="0"/>
				<Texture2DLayer clamp="1">
					<Transform trans="0,0" rot="15" scale="0.1,0.1"/>
					<Texture2D id="forest_01_10cm"/>
				</Texture2DLayer>
			</ModulateLayer>
		</Procedure>
		<Procedure clamp="1" id="ERBA_INCOLTA" class="MyProcedureTest" internalBorder="1" externalBorder="0.4">
			<ModulateLayer clamp="1">
				<SymplexNoise name="mod_noise" clamp="1" colorScale="0.1" colorOffset="0.9" wavelengths="33,15" amplitudes="0.9,0.45" extraSeed="0"/>
				<BrtSatContr clamp="1" brightness="1" saturation="1" contrast="1">
					<Texture2DLayer clamp="1">
						<Transform trans="0,0" rot="0" scale="0.05,0.05"/>
						<Texture2D id="overgrown_grass_2cm_256"/>
					</Texture2DLayer>
				</BrtSatContr>
			</ModulateLayer>
			<SumLayer clamp="0">
				<SumLayer name="DIFF 1-0" clamp="0">
					<Texture2DLayer name="LO-RES" clamp="0">
						<Transform trans="1.7,1.66" rot="0" scale="0.081,0.081"/>
						<Texture2D id="Farmland0038_23_S__008"/>
					</Texture2DLayer>
					<Texture2DLayer name="HI-RES ALL" clamp="0" mipmapClamp="1" mipmapClampMin="0" mipmapClampMax="10">
						<Transform trans="0,0" rot="0" scale="0.01,0.01"/>
						<Texture2D id="Farmland0038_23_S__001"/>
					</Texture2DLayer>
					<Texture2DLayer name="HI-RES Minus" clamp="0" colorScale="-1" colorOffset="0" mipmapClamp="1" mipmapClampMin="3" mipmapClampMax="10">
						<Transform trans="0,0" rot="0" scale="0.01,0.01"/>
						<Texture2D id="Farmland0038_23_S__001"/>
					</Texture2DLayer>
				</SumLayer>
				<SymplexNoise clamp="0" colorScale="0.01" colorOffset="0" wavelengths="1566,21,12" amplitudes="0.25,0.25,0.25" extraSeed="0"/>
			</SumLayer>
		</Procedure>
		<Procedure clamp="1" id="Boschi_1" class="MyProcedureTest" externalBorder="0.5">
			<ModulateLayer clamp="1">
				<SymplexNoise name="mod_noise" clamp="1" colorScale="0.1" colorOffset="0.9" wavelengths="83,15" amplitudes="1,0.3" extraSeed="0"/>
				<BrtSatContr clamp="1" brightness="1" saturation="1" contrast="1">
					<Texture2DLayer clamp="1">
						<Transform trans="0,0" rot="0" scale="0.1,0.1"/>
						<Texture2D id="forest0062_1_5cm_1024"/>
					</Texture2DLayer>
				</BrtSatContr>
			</ModulateLayer>
		</Procedure>
		<Procedure clamp="1" id="farmland_1mr" class="MyProcedureTest" internalBorder="4" externalBorder="0.5">
			<ModulateLayer clamp="1">
				<SumLayer name="DIFF 1-0" clamp="0">
					<Texture2DLayer name="32 pix" clamp="0">
						<Transform trans="0,2" rot="0" scale="0.5,0.5"/>
						<Texture2D id="Farmland0028_008"/>
					</Texture2DLayer>
					<Texture2DLayer name="mipmap 10-0" clamp="0" mipmapClamp="1" mipmapClampMin="0" mipmapClampMax="10">
						<Transform trans="333,0" rot="0" scale="0.0625,0.0625"/>
						<Texture2D id="Farmland0028_001"/>
					</Texture2DLayer>
					<Texture2DLayer name="mipmap 10-1" clamp="0" colorScale="-1" colorOffset="0" mipmapClamp="1" mipmapClampMin="3" mipmapClampMax="10">
						<Transform trans="333,0" rot="0" scale="0.0625,0.0625"/>
						<Texture2D id="Farmland0028_001"/>
					</Texture2DLayer>
				</SumLayer>
				<BrtSatContr clamp="0" brightness="1" saturation="1" contrast="1">
					<SymplexNoise clamp="0" colorScale="0.07" colorOffset="0.99" wavelengths="633,250" amplitudes="0.5,0.5" extraSeed="0"/>
				</BrtSatContr>
			</ModulateLayer>
			<SumLayer clamp="0">
				<SumLayer name="DIFF 1-0" clamp="0">
					<Texture2DLayer name="LO-RES" clamp="0">
						<Transform trans="1.7,1.66" rot="0" scale="0.081,0.081"/>
						<Texture2D id="Farmland0038_23_S__008"/>
					</Texture2DLayer>
					<Texture2DLayer name="HI-RES ALL" clamp="0" mipmapClamp="1" mipmapClampMin="0" mipmapClampMax="10">
						<Transform trans="0,0" rot="0" scale="0.01,0.01"/>
						<Texture2D id="Farmland0038_23_S__001"/>
					</Texture2DLayer>
					<Texture2DLayer name="HI-RES Minus" clamp="0" colorScale="-1" colorOffset="0" mipmapClamp="1" mipmapClampMin="3" mipmapClampMax="10">
						<Transform trans="0,0" rot="0" scale="0.01,0.01"/>
						<Texture2D id="Farmland0038_23_S__001"/>
					</Texture2DLayer>
				</SumLayer>
				<SymplexNoise clamp="0" colorScale="0.01" colorOffset="0" wavelengths="1566,21,12" amplitudes="0.25,0.25,0.25" extraSeed="0"/>
			</SumLayer>
		</Procedure>
		<Procedure clamp="1" id="plowed_1mr" class="MyProcedureTest" internalBorder="4" externalBorder="0.5">
			<ModulateLayer clamp="1">
				<SumLayer name="DIFF 1-0" clamp="0">
					<Texture2DLayer name="32 pix" clamp="0">
						<Transform trans="0,0" rot="0" scale="0.8,0.8"/>
						<Texture2D id="plowed_016_Offset"/>
					</Texture2DLayer>
					<Texture2DLayer name="mipmap 10-1" clamp="0" mipmapClamp="1" mipmapClampMin="0" mipmapClampMax="10">
						<Transform trans="0,0" rot="0" scale="0.05,0.05"/>
						<Texture2D id="plowed_001_Offset"/>
					</Texture2DLayer>
					<Texture2DLayer name="mipmap 10-0" clamp="0" colorScale="-1" colorOffset="0" mipmapClamp="1" mipmapClampMin="4" mipmapClampMax="10">
						<Transform trans="0,0" rot="0" scale="0.05,0.05"/>
						<Texture2D id="plowed_001_Offset"/>
					</Texture2DLayer>
				</SumLayer>
				<BrtSatContr clamp="0" brightness="1" saturation="1" contrast="1">
					<SymplexNoise clamp="0" colorScale="0.07" colorOffset="0.97" wavelengths="233,500" amplitudes="0.5,0.5" extraSeed="0"/>
				</BrtSatContr>
			</ModulateLayer>
			<SumLayer clamp="0">
				<SumLayer name="DIFF 1-0" clamp="0">
					<Texture2DLayer name="LO-RES" clamp="0">
						<Transform trans="1.7,1.66" rot="0" scale="0.081,0.081"/>
						<Texture2D id="Farmland0038_23_S__008"/>
					</Texture2DLayer>
					<Texture2DLayer name="HI-RES ALL" clamp="0" mipmapClamp="1" mipmapClampMin="0" mipmapClampMax="10">
						<Transform trans="0,0" rot="0" scale="0.01,0.01"/>
						<Texture2D id="Farmland0038_23_S__001"/>
					</Texture2DLayer>
					<Texture2DLayer name="HI-RES Minus" clamp="0" colorScale="-1" colorOffset="0" mipmapClamp="1" mipmapClampMin="3" mipmapClampMax="10">
						<Transform trans="0,0" rot="0" scale="0.01,0.01"/>
						<Texture2D id="Farmland0038_23_S__001"/>
					</Texture2DLayer>
				</SumLayer>
				<SymplexNoise clamp="0" colorScale="0.01" colorOffset="0" wavelengths="1566,21,12" amplitudes="0.25,0.25,0.25" extraSeed="0"/>
			</SumLayer>
		</Procedure>
		<Procedure clamp="1" id="plowed2_mr" class="MyProcedureTest" internalBorder="4" externalBorder="0.5">
			<ModulateLayer clamp="1">
				<SumLayer name="DIFF 1-0" clamp="0">
					<Texture2DLayer name="32 pix" clamp="0">
						<Transform trans="0,0" rot="0" scale="0.8,0.8"/>
						<Texture2D id="plowed_016_Offset"/>
					</Texture2DLayer>
					<Texture2DLayer name="mipmap 10-1" clamp="0" mipmapClamp="1" mipmapClampMin="0" mipmapClampMax="10">
						<Transform trans="0,0" rot="0" scale="0.05,0.05"/>
						<Texture2D id="plowed_001_Offset"/>
					</Texture2DLayer>
					<Texture2DLayer name="mipmap 10-0" clamp="0" colorScale="-1" colorOffset="0" mipmapClamp="1" mipmapClampMin="4" mipmapClampMax="10">
						<Transform trans="0,0" rot="0" scale="0.05,0.05"/>
						<Texture2D id="plowed_001_Offset"/>
					</Texture2DLayer>
				</SumLayer>
				<BrtSatContr clamp="0" brightness="1" saturation="1" contrast="1">
					<SymplexNoise clamp="0" colorScale="0.07" colorOffset="0.97" wavelengths="233,500" amplitudes="0.5,0.5" extraSeed="0"/>
				</BrtSatContr>
			</ModulateLayer>
			<SumLayer clamp="0">
				<SumLayer name="DIFF 1-0" clamp="0">
					<Texture2DLayer name="LO-RES" clamp="0">
						<Transform trans="1.7,1.66" rot="0" scale="0.081,0.081"/>
						<Texture2D id="Farmland0038_23_S__008"/>
					</Texture2DLayer>
					<Texture2DLayer name="HI-RES ALL" clamp="0" mipmapClamp="1" mipmapClampMin="0" mipmapClampMax="10">
						<Transform trans="0,0" rot="0" scale="0.01,0.01"/>
						<Texture2D id="Farmland0038_23_S__001"/>
					</Texture2DLayer>
					<Texture2DLayer name="HI-RES Minus" clamp="0" colorScale="-1" colorOffset="0" mipmapClamp="1" mipmapClampMin="3" mipmapClampMax="10">
						<Transform trans="0,0" rot="0" scale="0.01,0.01"/>
						<Texture2D id="Farmland0038_23_S__001"/>
					</Texture2DLayer>
				</SumLayer>
				<SymplexNoise clamp="0" colorScale="0.01" colorOffset="0" wavelengths="1566,21,12" amplitudes="0.25,0.25,0.25" extraSeed="0"/>
			</SumLayer>
			<Transform trans="0,1" rot="0" scale="5,6"/>
		</Procedure>
		<Procedure clamp="1" id="Asphalt" class="MyProcedureTest" externalBorder="0.5">
			<SumLayer clamp="1">
				<GrayLayer clamp="1" gray="85"/>
				<Texture2DLayer name="mipmap 10-1" clamp="0" mipmapClamp="1" mipmapClampMin="0" mipmapClampMax="10">
					<Texture2D id="AsphaltCloseups0081_3_S_002"/>
				</Texture2DLayer>
				<Texture2DLayer name="mipmap 10-0" clamp="0" colorScale="-1" colorOffset="0" mipmapClamp="1" mipmapClampMin="5" mipmapClampMax="10">
					<Texture2D id="AsphaltCloseups0081_3_S_002"/>
				</Texture2DLayer>
				<BrtSatContr clamp="0" brightness="1" saturation="1" contrast="1">
					<SymplexNoise clamp="0" colorScale="0.029" colorOffset="0" wavelengths="133,8300,17600" amplitudes="0.25,0.25,0.25" extraSeed="0"/>
				</BrtSatContr>
			</SumLayer>
			<Transform trans="0,0" rot="0" scale="0.02,0.02"/>
		</Procedure>
		<Procedure clamp="1" id="Acqua" class="MyProcedureTest" externalBorder="0.5">
			<RgbLayer clamp="1" rgb="101,142,168"/>
		</Procedure>
	</Procedures>
</ProceduralTextureDefs>
<ProceduralVegetationTxtDefs version="1.0.0">
	<Resources>
		<Texture2D id="abete" path="abete.png" tileSize="256"/>
		<Texture2D id="abete_shadow" path="abete_shadow.jpg"/>
		<Texture2D id="tree_shadow" path="tree_shadow.jpg"/>
	</Resources>
	<VegetationProcedures>
		<VegetationProcedure id="VegProcTest" distance="13,10" varDistance="1,1" height="6" varHeight="1.5" size="8" varSize="0" tileRotation="0" varTileRotation="0" extraSeed="0" foliageWithin="1">
			<Foliage id="abete">
				<Shadow id="abete_shadow"/>
			</Foliage>
		</VegetationProcedure>
		<VegetationProcedure id="frut" distance="8,11" varDistance="1.4,1" height="6" varHeight="1.5" size="8" varSize="1.4" tileRotation="0" varTileRotation="7" extraSeed="0" foliageWithin="1">
			<Foliage id="abete">
				<Shadow id="tree_shadow"/>
			</Foliage>
		</VegetationProcedure>
		<VegetationProcedure id="bosco" distance="5.5,5.5" varDistance="2.5,2.5" height="10" varHeight="3" size="12" varSize="3.5" tileRotation="0" varTileRotation="7" extraSeed="0" foliageWithin="0">
			<Foliage id="abete">
				<Shadow id="tree_shadow"/>
			</Foliage>
		</VegetationProcedure>
		<VegetationProcedure id="bosco2" distance="8,8" varDistance="4,4" height="10" varHeight="2" size="13" varSize="2.5" tileRotation="0" varTileRotation="7" extraSeed="2" foliageWithin="0">
			<Foliage id="abete">
				<Shadow id="tree_shadow"/>
			</Foliage>
		</VegetationProcedure>
	</VegetationProcedures>
</ProceduralVegetationTxtDefs>
<ProceduralBuildingsTxtDefs version="1.0.0">
	<Resources>
		<Texture2D id="RooftilesCeramic" path="RooftilesCeramic.jpg"/>
		<Texture2D id="RooftilesCeramic0047_2_S" path="RooftilesCeramic0047_2_S.jpg"/>
		<Texture2D id="RooftilesCeramic0058_2_S" path="RooftilesCeramic0058_2_S.jpg"/>
		<Texture2D id="RoofingPlates0015_2_S" path="RoofingPlates0015_2_S.jpg"/>
		<Texture2D id="ConcreteBare0003_5_S_border" path="ConcreteBare0003_5_S/ConcreteBare0003_5_S_border.png"/>
		<Texture2D id="ConcreteBare0003_5_S" path="ConcreteBare0003_5_S/ConcreteBare0003_5_S.jpg"/>
		<Texture2D id="ConcreteBare0003_5_S_tar" path="ConcreteBare0003_5_S/ConcreteBare0003_5_S_tar.jpg"/>
		<Texture2D id="ConcreteNew0024_2_S" path="ConcreteNew0024_2_S.jpg"/>
	</Resources>
	<BuildingsProcedures>
		<BuildingsProcedure id="redRoof" extraSeed="0" height="6" varHeight="1.5" scale="0.02" flatRoof="0">
			<Roof id="RooftilesCeramic"/>
		</BuildingsProcedure>
		<BuildingsProcedure id="redRoof2" extraSeed="0" height="6" varHeight="1.5" scale="0.02" flatRoof="0">
			<Roof id="RooftilesCeramic0047_2_S"/>
		</BuildingsProcedure>
		<BuildingsProcedure id="redRoof3" extraSeed="0" height="6" varHeight="1.5" scale="0.02" flatRoof="0">
			<Roof id="RooftilesCeramic0058_2_S"/>
		</BuildingsProcedure>
		<BuildingsProcedure id="flatRoof1" extraSeed="0" height="6" varHeight="1.5" scale="0.01" flatRoof="1" flatRoofBorderSize="3">
			<Roof id="ConcreteBare0003_5_S"/>
			<Border id="ConcreteBare0003_5_S_border"/>
		</BuildingsProcedure>
		<BuildingsProcedure id="flatRoof2" extraSeed="0" height="6" varHeight="1.5" scale="0.01" flatRoof="1" flatRoofBorderSize="3">
			<Roof id="ConcreteBare0003_5_S_tar"/>
			<Border id="ConcreteBare0003_5_S_border"/>
		</BuildingsProcedure>
	</BuildingsProcedures>
</ProceduralBuildingsTxtDefs>
<ProceduralWaysTxtDefs version="1.0.0">
	<Resources/>
	<WaysProcedures>
		<WaysProcedure id="road" width="6"/>
	</WaysProcedures>
</ProceduralWaysTxtDefs>

}}}



==== !ProceduralTextureLayerConfig ====


{{{
<?xml version="1.0" encoding="UTF-8"?>
<ProceduralTextureLayerConfig>

	<DatabaseResources>
		<Database id="ProcTxtDb" format="Postgis" host="192.168.211.101" databaseName="ProcTxtDb" port="5432" user="postgres" password="password" />
	</DatabaseResources>

	<VectorDataSources>
		<VectorSource id="REF_COMU_D403" databaseId="ProcTxtDb" tableName="ref_comu_d403" srid="3003">
			<!--UnionFilterString id="SEMINATIVO_DA_FOTOINTERPRETAZIONE" filterString="cod_variet=666"/>
			<UnionFilterString id="ARBORETO_CONSOCIABILE" filterString="cod_variet=655"/>
			<UnionFilterString id="OLIVI" filterString="cod_variet=420"/-->	
		</VectorSource>						
		<VectorSource__ id="TEST_CURVE" databaseId="ProcTxtDb" tableName="newlayer" filterString="" srid="3003"/>	
	 </VectorDataSources>
	
	<Background color="128,128,128,255" lightDirection="-1,1,1.4" shadowOpacity="0.33"/>
	
	<CoverageDefinitions>
		<Coverage class="ProceduralTexture" id="SEMINATIVO_DA_FOTOINTERPRETAZIONE" 			vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=666" seedMode="random" rotationMode="maxLenSegm">
			<ProcTextureId_ id="farmland_1"/>
			<ProcTextureId id="GRASS"/>			
			<ProcTextureId id="farmland_1mr"/>
			<ProcTextureId id="plowed_1mr"/>
			<ProcTextureId_ id="plowed_1"/>
			<ProcTextureId_ id="dry_farmland_1"/>
		</Coverage>
		<Coverage class="ProceduralTexture" id="ARBORETO_CONSOCIABILE" 							vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=655" procTxtId="ARBORETO_CONSOCIABILE" seedMode="random" rotationMode="maxLenSegm"/>
		<Coverage class="ProceduralTexture" id="OLIVI" 													vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=420" procTxtId="plowed2_mr" seedMode="random" rotationMode="maxLenSegm"/>
		<Coverage class="ProceduralTexture" id="VITE" 													vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=410" procTxtId="VITE" seedMode="random" rotationMode="maxLenSegm"/>	
		<Coverage class="ProceduralTexture" id="ERBA_INCOLTA" 										vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=782" procTxtId="ERBA_INCOLTA" seedMode="random"/>					
		<Coverage class="ProceduralTexture" id="PASCOLO" 												vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=638" procTxtId="GRASS" seedMode="random"/>	
		<Coverage class="ProceduralTexture" id="BOSCHI_LATIFOGLIE" 									vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=300" procTxtId="Boschi_1" seedMode="random"/>
		<Coverage class="ProceduralTexture" id="BOSCHI_LATIFOGLIE2" 								vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=351" procTxtId="Boschi_1" seedMode="random"/>
		<Coverage class="ProceduralTexture" id="INFRASTRUTTURE_DI_TRASPORTO" 					vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=321" procTxtId="Asphalt" seedMode="random"/>
		<Coverage class="ProceduralTexture" id="TESSUTO_URBANO_RESIDENZIALE" 					vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=316" procTxtId="Asphalt" seedMode="random"/>
		<Coverage class="ProceduralTexture" id="AREE_INDUSTRIALI_E_COMMERCIALI" 				vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=320" procTxtId="Asphalt" seedMode="random"/>
		<Coverage class="ProceduralTexture" id="COLTIVAZIONI_ARBOREE_SPECIALIZZATE" 			vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=651" procTxtId="plowed2_mr" seedMode="random" rotationMode="maxLenSegm"/>
		<!--Coverage class="ProceduralTexture"  vectorLayerId="FABBRICATI_ISOLATI" procTxtId="Asphalt" seedMode="random"/-->
		<!--Coverage class="ProceduralTexture"  vectorLayerId="STALLE_E_FABBRICATI_AD_USO_ZOOTECNICO" procTxtId="Asphalt" seedMode="random"/-->
		<Coverage class="ProceduralTexture" id="AREE_A_VEGETAZIONE_BOSCHIVA_ED_ARBUSTIVA" 	vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=354" procTxtId="dry_farmland_1" seedMode="random" />		
		<Coverage class="ProceduralTexture" id="GRUPPO_DI_ALBERI" 									vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=347" procTxtId="dry_farmland_1" seedMode="random" />		
		<Coverage class="ProceduralTexture" id="CANTIERI" 												vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=326" procTxtId="Asphalt" seedMode="random"/>		
		<Coverage class="ProceduralTexture" id="CORSI_D_ACQUA" 										vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=329" procTxtId="Acqua" seedMode="local"/>		
		<Coverage class="ProceduralTexture" id="SIEPI_E_FILARI" 										vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=781" procTxtId="GRASS" seedMode="local"/>		
		<Coverage class="ProceduralTexture" id="COLTIVAZIONI_ARBOREE_PROMISCUE" 				vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=685" procTxtId="farmland_1mr" seedMode="random" rotationMode="maxLenSegm"/>		
	</CoverageDefinitions>
	
	<AboveGroundDefinitions>
		<Vegetation class="ProceduralVegTexture"  id="OLIVI" 											vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=420" procTxtId="frut" rotationMode="maxLenSegm" distance="-1,-1" varDistance="-1,-1" height="-1" varHeight="-1"/>		
		<Vegetation class="ProceduralVegTexture"  id="BOSCHI_LATIFOGLIE" 							vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=300" procTxtId="bosco" />	
		<Vegetation class="ProceduralVegTexture"  id="BOSCHI_LATIFOGLIE2" 						vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=351" procTxtId="bosco" />	
		<Vegetation class="ProceduralVegTexture"  id="COLTIVAZIONI_ARBOREE_SPECIALIZZATE" 	vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=651" procTxtId="frut" rotationMode="maxLenSegm" distance="-1,-1" varDistance="-1,-1" height="-1" varHeight="-1"/>
		<Vegetation class="ProceduralVegTexture"  id="AREE_A_VEGETAZIONE_BOSCHIVA_ED_ARBUSTIVA" vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=354" procTxtId="bosco2" />			
		<Vegetation class="ProceduralVegTexture"  id="GRUPPO_DI_ALBERI" 							vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=347" procTxtId="bosco2" />	
		<Vegetation class="ProceduralVegTexture"  id="SIEPI_E_FILARI" 								vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=781" procTxtId="bosco2" />			
		<!--Vegetation class="ProceduralVegTexture"  id="SIEPI_E_FILARI_CURVE" 						vectorLayerId="TEST_CURVE" 	overrideFilterString=""					  procTxtId="bosco" /-->		
		<Buildings  class="ProceduralBldTexture"  id="FABBRICATI_ISOLATI" 						vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=318" height="9" varHeight="9">
			<ProcTextureId id="redRoof3"/>
			<ProcTextureId id="redRoof2"/>
			<ProcTextureId id="redRoof"/>
		</Buildings>
		<Buildings  class="ProceduralBldTexture"  id="STALLE_E_FABBRICATI_AD_USO_ZOOTECNICO" vectorLayerId="REF_COMU_D403" overrideFilterString="cod_variet=319" height="9" varHeight="9">
			<ProcTextureId id="flatRoof1"/>
			<ProcTextureId id="flatRoof2"/>
		</Buildings>			
	</AboveGroundDefinitions>
	
</ProceduralTextureLayerConfig>


}}}