> [!IMPORTANT]  
> In dit document, wordt vaak `vxx.x` of `VersieNummer` gebruikt; dit is <u>**altijd**</u> de NLCS++ versie, zoals v12.1, <u>**niet**</u> de release versie van de inhoudelijke validatie software**

> [!NOTE]
> Hieronder is een gedetailleerd stappenplan om zelf inhoudelijke validatie te implementeren binnen je applicatie. Een aantal uitgewerkte voorbeelden zijn in [een aparte repository](https://github.com/krn-sytse/Inhoudelijke-validaties-examples) ter inspiratie te vinden. 

# Stappenplan validatie

## 1. Download release

Download de [meest recente release](https://github.com/mijnaansluiting/Inhoudelijke-validaties/releases/latest) van de NLCS++ inhoudelijk validatie. Unzip deze:

```console
dist
├───configuration
├───localization
└───vxx.x
    ├───doc
    ├───rules
    └───xsl_functions
        ├───geometry_functions
        ├───global_functions
        └───helper_functions
```

## 2. Configureer validatie

Pas `configuration/user_config.xml` aan, de volgende eigenschappen zijn beschikbaar:
- Language: `nl` of `en`

## 3. Valideer NLCS++ bestand

Gebruik een XSLT 2.0+ processor om een NLCS++ bestand te valideren. Gebruik hiervoor `dist/vxx.x/rules/transpiled_phases/main_scope_checks.xsl` in combinatie met de NLCS++ XML. De output maakt gebruik van de Schematron Validation Report Language (`.svrl.xml`). 

Hieronder een voorbeeld van valideren met [Saxon-HE](https://github.com/Saxonica/Saxon-HE):

```console
java -jar saxon-he.jar -xsl:vxx.x/rules/transpiled_phases/main_scope_checks.xsl -s:path/to/nlcspp.xml -o:path/to/nlcspp_report.svrl.xml
```

## 4. Verwerk validatierapport

In het onderstaande voorbeeld wordt het volgende (incomplete) NLCS++ object gevalideerd:

```xml
<MSkabel>
  <ID>6301</ID>
  <Status>NIEUW</Status>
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

Het rapport bevat informatie over de uitgevoerde validaties en gedetailleerde informatie of de falende validaties. Hieronder is een sectie uit een rapport met falende validaties:

```xml
...
<svrl:fired-rule context="//nlcs:MSkabel[ma:rule-within-scope-for-object(4, .)] | //nlcs:LSkabel[ma:rule-within-scope-for-object(4, .)] | //nlcs:Eaarddraad[ma:rule-within-scope-for-object(4, .)] | //nlcs:Aaanlegtechniek[ma:rule-within-scope-for-object(4, .)] | //nlcs:Amantelbuis[ma:rule-within-scope-for-object(4, .)]"/>
<svrl:failed-assert id="line-geometry-line-segments-meet-length-demand" test="empty($geometries)" location="/Q{NS_NLCSnetbeheer}NLCSnetbeheer[1]/Q{NS_NLCSnetbeheer}MSkabel[1]">
  <svrl:property-reference property="scope">
    <svrl:text>Deelrevisie nieuwe objecten</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="rule-number">
    <svrl:text>4</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="severity">
    <svrl:text>Fout</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="object-type">
    <svrl:text>MSkabel</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="object-id">
    <svrl:text>B</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="geometries">
    <svrl:text>
      <gml:LineString srsDimension="3" srsName="EPSG:7415">
        <gml:posList>
          21.3 21.0 -0.80
          71.3 21.1 -0.80 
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

### 4.1 Afgetrapte regel

In de bovenste regel zien we dat er een regel is afgetrapt:

```xml
<svrl:fired-rule context="//nlcs:MSkabel[ma:rule-within-scope-for-object(4, .)] | //nlcs:LSkabel[ma:rule-within-scope-for-object(4, .)] | //nlcs:Eaarddraad[ma:rule-within-scope-for-object(4, .)] | //nlcs:Aaanlegtechniek[ma:rule-within-scope-for-object(4, .)] | //nlcs:Amantelbuis[ma:rule-within-scope-for-object(4, .)]"/>
```

### 4.2 Gefaalde validatie

Direct hieronder staat een `svrl:failed-assert` element; het object voldoet niet aan de eisen van de regel:

```xml
<svrl:failed-assert id="line-geometry-line-segments-meet-length-demand" test="empty($geometries)" location="/Q{NS_NLCSnetbeheer}NLCSnetbeheer[1]/Q{NS_NLCSnetbeheer}MSkabel[1]">
...
</svrl:failed-assert>
```

### 4.3 Validatiebericht

Binnen de `svrl:failed-assert` is meer gedetailleerde informatie over het falen van de validatie te vinden. Bij het onderste `svrl:text` element is het bericht te vinden met een omschrijving van de oorzaak van de falende validatie:
```xml
<svrl:text>
  Een lijnsegment is korter dan 10cm of langer dan 50m.
</svrl:text>
```

### 4.4 Validatie eigenschappen

Naast het bericht worden er `svrl:property-reference` elementen gegenereerd die meer gedetailleerde informatie over de gefaalde validatie geven:
```xml
<svrl:property-reference property="scope">
  <svrl:text>Deelrevisie nieuwe objecten</svrl:text>
</svrl:property-reference>
<svrl:property-reference property="rule-number">
  <svrl:text>4</svrl:text>
</svrl:property-reference>
<svrl:property-reference property="severity">
  <svrl:text>Fout</svrl:text>
</svrl:property-reference>
<svrl:property-reference property="object-type">
  <svrl:text>MSkabel</svrl:text>
</svrl:property-reference>
<svrl:property-reference property="object-id">
  <svrl:text>B</svrl:text>
</svrl:property-reference>
<svrl:property-reference property="geometries">
  <svrl:text>
    <gml:LineString srsDimension="3" srsName="EPSG:7415">
      <gml:posList>
        21.3 21.0 -0.80
        71.3 21.1 -0.80 
      </gml:posList>
    </gml:LineString>
  </svrl:text>
</svrl:property-reference>
```
Hiervoor zijn de volgende waarden mogelijk:
| Veld                 | Omschrijving                                                                                | Verplicht? |
| -------------------- | ------------------------------------------------------------------------------------------- | ---------- |
| `scope`              | De scope waarbinnen de regel gevalideerd is                                                 | ✓*         |
| `rule-number`        | Het nummer van de validatieregel                                                            | ✓          |
| `severity`           | Het niveau van de gefaalde validatie binnen zijn scope (`Fout` of `Informerend`)            | ✓          |
| `object-type`        | Het object type waarop de validatie heeft plaatsgevonden                                    | ✓*         |
| `object-id`          | Het object ID van het object waarop de validatie heeft plaatsgevonden                       | ✓*         |
| `geometries`         | De geometrie(ën) waarop de validatie gefaald is                                             |            |
| `overlap-point`      | De geometrie(ën) van het punt/de punten waar verbonden objecten elkaar raken, bijv. een mof |            |
| `missing-attributes` | Een `attribute` element per kenmerk dat ontbreekt of leeg is                                |            |

_* Met uitzondering voor regels van soort Bestand ([R.1](https://mijnaansluiting.github.io/Inhoudelijke-validaties/doc/NLCSValidatieRegels.html#R.1), [R.2](https://mijnaansluiting.github.io/Inhoudelijke-validaties/doc/NLCSValidatieRegels.html#R.2), [R.35](https://mijnaansluiting.github.io/Inhoudelijke-validaties/doc/NLCSValidatieRegels.html#R.35) en [R.40](https://mijnaansluiting.github.io/Inhoudelijke-validaties/doc/NLCSValidatieRegels.html#R.40)). Deze dekken de structuur van het document, niet de objecten zelf. Als gevolg hiervan zijn de status en bedrijfstoestand niet vast te stellen en hebben deze regels dus geen scope._

## 5. Voorbeelden rapportage

Hieronder zijn een aantal voorbeelden van gedeeltelijke NLCS++ validatiebestanden en de corresponderende rapportage te vinden.

### 5.1 Voorbeeld: `overlap-point`

Regels die controleren of verbonden objecten bij elkaar passen, zoals [R.22](https://mijnaansluiting.github.io/Inhoudelijke-validaties/doc/NLCSValidatieRegels.html#R.22) en [R.23](https://mijnaansluiting.github.io/Inhoudelijke-validaties/doc/NLCSValidatieRegels.html#R.23), geven een `overlap-point` mee. Dit is de `Geometry` van de mof(fen) waar de verbonden kabels elkaar raken, zodat de locatie van het probleem direct te vinden is.

In het onderstaande voorbeeld is een MSkabel via een MSmof verbonden met een LSkabel:

```xml
<LSkabel>
  <ID>B</ID>
  <Status>NIEUW</Status>
  <Bedrijfstoestand>IN BEDRIJF</Bedrijfstoestand>
  ...
  <Geometry>
    <gml:LineString srsDimension="3" srsName="EPSG:7415">
      <gml:posList>
         40  40 0
         80 120 0
        320 200 0
        400 280 0
      </gml:posList>
    </gml:LineString>
  </Geometry>
</LSkabel>

<MSkabel>
  <ID>C</ID>
  <Status>NIEUW</Status>
  <Bedrijfstoestand>IN BEDRIJF</Bedrijfstoestand>
  ...
  <Geometry>
    <gml:LineString srsDimension="3" srsName="EPSG:7415">
      <gml:posList>
        200 160 0
        280 120 0
        400 120 0
      </gml:posList>
    </gml:LineString>
  </Geometry>
</MSkabel>

<MSmof>
  <ID>D</ID>
  <Status>NIEUW</Status>
  <Bedrijfstoestand>IN BEDRIJF</Bedrijfstoestand>
  ...
  <Geometry>
    <gml:Point srsDimension="3" srsName="EPSG:7415">
      <gml:pos>200 160 0</gml:pos>
    </gml:Point>
  </Geometry>
</MSmof>
```

Dit levert het volgende op in het rapport. De `geometries` bevat de geometrie van de verbonden kabel van het verkeerde netvlak (de LSkabel), de `overlap-point` de geometrie van de MSmof waar de kabels elkaar raken:

```xml
<svrl:fired-rule context="//nlcs:MSkabel[ma:rule-within-scope-for-object(22, .)]"/>
<svrl:failed-assert id="mskabel-connected-to-hskabel-or-lskabel" test="$all_connections_are_valid" location="/Q{NS_NLCSnetbeheer}NLCSnetbeheer[1]/Q{NS_NLCSnetbeheer}MSkabel[1]">
  <svrl:property-reference property="scope">
    <svrl:text>Deelrevisie nieuwe objecten</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="rule-number">
    <svrl:text>22</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="severity">
    <svrl:text>Informerend</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="object-type">
    <svrl:text>MSkabel</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="object-id">
    <svrl:text>C</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="geometries">
    <svrl:text>
      <Geometry xmlns="NS_NLCSnetbeheer">
        <gml:LineString srsDimension="3" srsName="EPSG:7415">
          <gml:posList>
             40  40 0
             80 120 0
            320 200 0
            400 280 0
          </gml:posList>
        </gml:LineString>
      </Geometry>
    </svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="overlap-point">
    <svrl:text>
      <Geometry xmlns="NS_NLCSnetbeheer">
        <gml:Point srsDimension="3" srsName="EPSG:7415">
          <gml:pos>200 160 0</gml:pos>
        </gml:Point>
      </Geometry>
    </svrl:text>
  </svrl:property-reference>
  <svrl:text>
    Kabels die via een mof verbonden zijn met elkaar moeten van hetzelfde netvlak zijn.
    Verwachtte enkel MSkabel elementen, maar kwam 0 HSkabel en 1 LSkabel element(en) tegen.
  </svrl:text>
</svrl:failed-assert>
```

### 5.2 Voorbeeld: `missing-attributes`

Regels van soort Verplichte waarde (zoals [R.10](https://mijnaansluiting.github.io/Inhoudelijke-validaties/doc/NLCSValidatieRegels.html#R.10)) en [R.40](https://mijnaansluiting.github.io/Inhoudelijke-validaties/doc/NLCSValidatieRegels.html#R.40) geven een `missing-attributes` mee. Alle ontbrekende of lege kenmerken van een object worden in één `svrl:failed-assert` gerapporteerd, met per kenmerk een `attribute` element.

In het onderstaande voorbeeld ontbreken bij de MSmof meerdere verplichte kenmerken:

```xml
<MSmof>
  <ID>D</ID>
  <Status>NIEUW</Status>
  <Bedrijfstoestand>IN BEDRIJF</Bedrijfstoestand>
  <Geometry>
    <gml:Point srsDimension="3" srsName="EPSG:7415">
      <gml:pos>200 160 0</gml:pos>
    </gml:Point>
  </Geometry>
</MSmof>
```

Dit levert het volgende op in het rapport:

```xml
<svrl:fired-rule context="//nlcs:MSmof[ma:rule-within-scope-for-object(10, .)] | //nlcs:HSmof[ma:rule-within-scope-for-object(10, .)]"/>
<svrl:failed-assert id="mof-has-required-attributes" test="empty($missing_attributes)" location="/Q{NS_NLCSnetbeheer}NLCSnetbeheer[1]/Q{NS_NLCSnetbeheer}MSmof[1]">
  <svrl:property-reference property="scope">
    <svrl:text>Deelrevisie nieuwe objecten</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="rule-number">
    <svrl:text>10</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="severity">
    <svrl:text>Fout</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="object-type">
    <svrl:text>MSmof</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="object-id">
    <svrl:text>D</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="missing-attributes">
    <svrl:text>
      <attribute>Functie</attribute>
      <attribute>Verbindingnummer</attribute>
      <attribute>NaamMonteur</attribute>
      <attribute>CrossBondingAanwezig</attribute>
    </svrl:text>
  </svrl:property-reference>
  <svrl:text>
    De kenmerken Functie, Verbindingnummer, NaamMonteur, CrossBondingAanwezig zijn niet aanwezig.
  </svrl:text>
</svrl:failed-assert>
```
 