# 1. Voeg regel toe aan documentatie

In `doc/NLCSValidatieRegels.xml`, voeg de validatieregel en benodigde informatie toe:

```xml
<validatieRegel nummer="R.13" naam="Verplichte kenmerken MSoverdrachtspunt">
	<beschrijving>Ieder overdrachtspunt heeft kenmerken die gevuld moeten zijn.</beschrijving>
	<soort>Verplichte waarde</soort>
	<definitie>
		Ieder MS Overdrachtspunt moet een waarde voor de volgende kenmerken hebben:
		- Identificatie (EAN Code)]
	</definitie>
	<toelichting></toelichting>
	<validatieObjecten>
		<validatieObject><naam>MSoverdrachtspunt</naam></validatieObject>
	</validatieObjecten>
</validatieRegel>
```

Definieer vervolgens binnen welke scope(s) de regel gevalideerd moet worden en welk niveau (`Fout` of `Informerend`) ervoor geldt binnen die scope. Dit is **niet** van toepassing indien de `<soort>` van de regel _Bestand_ is:

```xml
<scope naam="Nieuwe en aangepaste objecten Deelrevisie">
	...
	<scopeValidatieRegels>
		...
		<scopeValidatieRegel><nummer>R.13</nummer><niveau>Fout</niveau></scopeValidatieRegel>
		...
	</scopeValidatieRegels>
</scope>
```

# 2. Creëer Schematron implementatie van regel

## 2.1 Abstract pattern

Implementeer de regel als een Schematron abstract pattern in `validation_schemas/abstract_patterns/v12/[regelsoort]/[regelnaam].sch`. Hierbij is het belangrijk om rekening te houden met het volgende:
- De regel moet abstract zijn (`abstract="true"`)
- Geeft de properties die van belang zijn voor het validatierapport mee. Zie [hier](https://github.com/mijnaansluiting/Inhoudelijke-validaties/wiki/Toepassen-Inhoudelijke-Validatie#4-verwerk-validatierapport) voor de mogelijke waarden
- Gebruik messages (in `localization/messages.xml`) om lokalisatie van de validatieberichten toe te passen. Maak hiervoor gebruik van `ma:get-translation('message-id')` of `ma:get-translation-and-replace-placeholders('message-id', ['Foo', 'Bar'])`. 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<pattern xmlns ="http://purl.oclc.org/dsdl/schematron" id="verplichte-kenmerken-msoverdrachtspunt" abstract="true">
    <rule context="//nlcs:MSoverdrachtspunt">
        <assert id="v12-msoverdrachtspunt-has-identification"
            test="ma:element-exists-and-not-empty(nlcs:Identificatie)"
            properties="scope rule-number severity object-type object-id">
            <value-of select="ma:get-translation-and-replace-placeholders('attribute-not-present', ['Identificatie'])"/>
        </assert>
    </rule>
</pattern>
```

## 2.2 Pattern

Maak `validation_schemas/patterns/v12/[regelnummer].sch` aan, die het zojuist gecreëerde abstract pattern implementeert. Hierbij is het belangrijk om rekening te houden met het volgende:
- Om het abstract pattern correct te implementeren moet het `is-a` attribuut overeenkomen met het `id` van het abstract pattern
- Zorg ervoor dat voor elke waarde van `properties` in het abstract pattern een parameter wordt gezet

```xml
<?xml version="1.0" encoding="UTF-8"?>
<pattern xmlns="http://purl.oclc.org/dsdl/schematron"
    id="R.13"
    is-a="verplichte-kenmerken-msoverdrachtspunt">
    <param name="rule_number" value="13"/>
    <param name="scope" value="ma:scope-name(.)"/>
    <param name="severity" value="ma:rule-severity-within-scope(13, .)"/>
    <param name="object_type" value="name(.)"/>
    <param name="object_id" value="nlcs:Handle"/>
</pattern>
```

## 2.3 Phase en include

Voeg de phase toe aan het Schematron basisbestand in `validation_schemas/base/v12.sch`. Hierbij is het belangrijk om rekening te houden met het volgende:
- Het attributen `id` (van phase) en `pattern` (van active) moeten overeenkomen met het `id` van de pattern

```xml
<phase id="R.13">
    <active pattern="R.13"/>
</phase>
```

Zorg er daarnaast voor de referenties naar het pattern en abstract pattern aanwezig zijn.

```xml
<include href="../patterns/v12/R.13.sch"/>

<include href="../abstract_patterns/v12/verplichte_waarde/verplichte_kenmerken_msoverdrachtspunt.sch"/>
```

# 3. Testdata toevoegen

## 3.1 Slagende tests

Creëer de map `templates/v12/[regelnummer]/passing`, en voeg hieraan XML bestanden toe om te valideren. Hierbij is het belangrijk om rekening te houden met het volgende:
- De testdata moet slagend zijn; aan alle eisen van de betreffende regel moet worden voldaan
- Probeer zo veel mogelijk edge cases te testen
- Het is niet vereist om de testdata op te splitsen in losse bestanden
- De testdata moet voldoen aan de [gepubliceerde NLCS++ XSD](https://github.com/mijnaansluiting/NLCSpp/actions/workflows/deploy.yml)
- Voeg geen velden/elementen toe die niet relevant zijn voor de test

## 3.2 Falende tests

Creëer de map `templates/v12/[regelnummer]/failing`, en voeg hieraan XML bestanden toe om te valideren. Hierbij is het belangrijk om rekening te houden met het volgende:
- De testdata moet falend zijn
- Probeer zo veel mogelijk edge cases te testen
- Het is van belang om de testdata op te splitsen in losse bestanden per edge case om te isoleren of en waar mislukte tests plaatsvinden
- De testdata moet voldoen aan de [gepubliceerde NLCS++ XSD](https://github.com/mijnaansluiting/NLCSpp/actions/workflows/deploy.yml)
- Voeg geen velden/elementen toe die niet relevant zijn voor de test

## 3.3 Lokaal testen

Om lokaal te testen zijn er momenteel 3 opties:

### A. Saxon-HE + SchXslt2

Run dit script lokaal om de Saxon-HE en SchXslt2 dependencies te installeren:

```console
scripts/install_dependencies.sh
```

Voer vervolgens deze commando's uit om test lokaal uit te voeren:

```console
# Transpileer Schematron naar XSL 
java -jar saxon-he.jar -xsl:wrappers/transpile_phase_wrapper.xsl -s:validation_schemas/base/v12.sch -o:validation_schemas/base/v12.xsl phase=R.13

# Genereer validatierapport
java -jar saxon-he.jar -xsl:validation_schemas/base/v12.xsl -s:templates/v12/R.13/passing/passing.xml -o:R.13.svrl.xml
# Of
java -jar saxon-he.jar -xsl:validation_schemas/base/v12.xsl -s:templates/v12/R.13/failing/failing.xml -o:R.13.svrl.xml
``` 

Hiermee wordt het validatierapport `R.13.svrl.xml` genereerd. Zie [hier](https://github.com/mijnaansluiting/Inhoudelijke-validaties/wiki/Toepassen-Inhoudelijke-Validatie#4-verwerk-validatierapport) voor meer details over het validatierapport.

### B. SchXslt CLI

Download de [SchXslt CLI](https://codeberg.org/SchXslt/schxslt/src/branch/main#command-line), plaats deze in de root van de repository en voer het volgende commando uit:

```console
java -jar schxslt-cli.jar -s validation_schemas/base/v12.sch -d templates/v12/R.13/passing/passing.xml -p R.13 -v
# Of
java -jar schxslt-cli.jar -s validation_schemas/base/v12.sch -d templates/v12/R.13/failing/failing.xml -p R.13 -v
```

Het validatierapport wordt geprint in de terminal, beginnend met `[valid]` of `[invalid]`.

### C. VS Code extension + SchXslt-CLI

Download de [SchXslt CLI](https://codeberg.org/SchXslt/schxslt/src/branch/main#command-line), plaats deze in de root van de repository. Installeer de [NLCS++ Schematron test suite](https://github.com/krn-sytse/nlcspp-schematron-test-suite?tab=readme-ov-file#known-issues).

Open het test tabblad en trap de test af door op het play-icoontje te klikken:

<img width="433" height="771" alt="image" src="https://github.com/user-attachments/assets/ea7b5452-e3c6-4d25-b21c-daf842f874e3" />

Het validatierapport wordt met kleur geprint in de terminal, beginnend met `[valid]` of `[invalid]`.

## 3.4 Testautomatisering

Testbestanden worden automatisch gevalideerd in de CI pipeline. Zie [hier](https://github.com/mijnaansluiting/Inhoudelijke-validaties/wiki/Workflows#rule-validation-ci) voor meer details.