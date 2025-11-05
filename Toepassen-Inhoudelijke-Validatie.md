# 1. **Download release**

Download de [meest recente release](https://github.com/keronic/nlcspp_inhoudelijke_validaties_temp/releases/latest) van de NLCS++ inhoudelijk validatie. Unzip deze:

```console
dist
├───configuration
├───doc
├───localization
└───src
    ├───base
    └───xsl_functions
        ├───geometry_functions
        ├───global_functions
        └───helper_functions
```

# 2. **Configureer validatie**

Pas `configuration/user_config.xml` aan, de volgende eigenschappen zijn beschikbaar:
- Language: `nl` of `en`

# 3. **Valideer NLCS++ bestand**

Gebruik een XSLT 2.0+ processor om een NLCS++ bestand te valideren. Gebruik hiervoor `src/base/v[VERSIENUMMER].xsl` in combinatie met de NLCS++ XML. De output maakt gebruik van de Schematron Validation Report Language (`.svrl.xml`). 

Hieronder een voorbeeld van valideren met [Saxon-HE](https://github.com/Saxonica/Saxon-HE):

```console
java -jar saxon-he.jar -xsl:src/base/v12.xsl -s:path/to/nlcspp.xml -o:path/to/nlcspp_report.svrl.xml
```

# 4. **Verwerk validatierapport**

In het onderstaande voorbeeld wordt het volgende (incomplete) NLCS++ object gevalideerd:

```xml
<MSkabel>
    <Handle>6301</Handle>
    <Status>BESTAAND</Status>
    <Bedrijfstoestand>IN BEDRIJF</Bedrijfstoestand>
    ...
    <Geometry>
        <gml:LineString
            srsDimension="3"
            srsName="EPSG:7415">
            <gml:posList>
                21.0 21.0 -0.80
                21.3 21.0 -0.80
                71.3 21.1 -0.80
            </gml:posList>
        </gml:LineString>
    </Geometry>
</MSkabel>
```

Het rapport bevat informatie over de uitgevoerde validaties en gedetailleerde informatie of de falende validaties. Hieronder is een snippet uit een rapport met falende validaties:

```xml
...
<svrl:fired-rule context="//nlcs:MSkabel[keronic:rule-within-scope-for-object(4, .)]"/>
<svrl:failed-assert id="line-geometry-line-segments-meet-length-demand" test="empty($line_segments_not_meeting_length_demands)" location="/Q{NLCSnetbeheer}NLCSnetbeheerType[1]/Q{NLCSnetbeheer}MSkabel[1]">
  <svrl:property-reference property="scope">
    <svrl:text>Bestaande Situatie alle bedrijfstoestanden</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="rule-number">
    <svrl:text>4</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="object-type">
    <svrl:text>MSkabel</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="object-id">
    <svrl:text>6301</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="geometries">
    <svrl:text>
      <gml:LineString srsDimension="3" srsName="EPSG:7415">
        <gml:posList>
          21.3 21 -0.8 
          71.3 21.1 -0.8
        </gml:posList>
      </gml:LineString>
    </svrl:text>
  </svrl:property-reference>
  <svrl:text>
    Een lijnsegment is korter dan 10cm of langer dan 50m.
  </svrl:text>
</svrl:failed-assert>
...
```

## 4.1 Afgetrapte regel

In de bovenste regel zien we dat er een regel is afgetrapt, in dit geval voor een `MSkabel`:
```xml
<svrl:fired-rule context="//nlcs:MSkabel[keronic:rule-within-scope-for-object(4, .)]"/>"/>
```

## 4.2 Gefaalde validatie

Direct hieronder staat een `svrl:failed-assert` element; het object voldoet niet aan de eisen van de regel:
```xml
<svrl:failed-assert id="line-geometry-line-segments-meet-length-demand" test="empty($line_segments_not_meeting_length_demands)" location="/Q{NLCSnetbeheer}NLCSnetbeheerType[1]/Q{NLCSnetbeheer}MSkabel[1]">
...
</svrl:failed-assert>
```

## 4.3 Validatiebericht

Binnen de `svrl:failed-assert` is meer gedetailleerde informatie over het falen van de validatie te vinden. Bij het onderste `svrl:text` element is het bericht te vinden met een omschrijving van de oorzaak van de falende validatie:
```xml
<svrl:text>
  Een lijnsegment is korter dan 10cm of langer dan 50m.
</svrl:text>
```

## 4.4 Validatie eigenschappen

Naast het bericht worden er `svrl:property-reference` elementen gegenereerd die meer gedetailleerde informatie over de gefaalde validatie geven:
```xml
<svrl:property-reference property="scope">
  <svrl:text>Bestaande Situatie alle bedrijfstoestanden</svrl:text>
</svrl:property-reference>
<svrl:property-reference property="rule-number">
  <svrl:text>4</svrl:text>
</svrl:property-reference>
<svrl:property-reference property="object-type">
  <svrl:text>MSkabel</svrl:text>
</svrl:property-reference>
<svrl:property-reference property="object-id">
  <svrl:text>6301</svrl:text>
</svrl:property-reference>
<svrl:property-reference property="geometries">
  <svrl:text>
    <gml:LineString srsDimension="3" srsName="EPSG:7415">
      <gml:posList>
        21.3 21 -0.8 
        71.3 21.1 -0.8
      </gml:posList>
    </gml:LineString>
  </svrl:text>
</svrl:property-reference>
```
Hiervoor zijn de volgende waarden mogelijk:
| Veld          | Omschrijving | Verplicht? |
| ---           | ---          |:---:       |
| `scope`       | De [scope](https://keronic.github.io/nlcspp_inhoudelijke_validaties_temp/doc/NLCSValidatieRegels.html#Bestaande%20Situatie%20alle%20bedrijfstoestanden) waarbinnen de regel gevalideerd is | ✓* |
| `rule-number` | Het [nummer](https://keronic.github.io/nlcspp_inhoudelijke_validaties_temp/doc/NLCSValidatieRegels.html#R.1) van de validatieregel (zonder 'R.') | ✓ |
| `severity`    | Het niveau van de gefaalde validatie binnen zijn scope (`Fout` of `Informerend`)| ✓ |
| `object-type` | Het object type waarop de validatie heeft plaatsgevonden | ✓* |
| `object-id`   | Het object ID van het object waarop de validatie heeft plaatsgevonden | ✓* |
| `geometries`  | De geometrie(ën) waarop de validatie gefaald is | |

_* Met uitzondering voor [R.1](https://keronic.github.io/nlcspp_inhoudelijke_validaties_temp/doc/NLCSValidatieRegels.html#R.1), deze dekt de structuur van het document, niet de objecten zelf._