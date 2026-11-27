# Welkom op de Wiki van de Inhoudelijke Validaties van NLCS++ Netbeheer

## Concept

NLCS++ ondersteunt de verschillende fasen van het aanlegproces: van het aanleveren van de bestaande situatie tot de eindrevisie. Context voor het uitvoeren van inhoudelijke validaties is daarom van belang. 

Voor het creëren van deze context bestaat er binnen de software de entiteit **Scope**. De attributen Tekeningtype, Status en de Bedrijfstoestand vormen de basis van een Scope. Aan een Scope zijn de **Validatieregels** gekoppeld met de bijbehorende **Ernst** (fout, waarschuwing, informerend). Een Validatieregel geeft de definitie van de betreffende controle. Elke validatieregel is uniek genummerd en is gekoppeld aan de objecttypes die gevalideerd worden (**Validatieobjecten**). Het onderstaande figuur illustreert schematisch de relaties tussen deze entiteiten.

<img width="452" height="92" alt="image" src="https://github.com/user-attachments/assets/36324e3e-41b1-4221-a6c3-f0eddf5af0c6" />

Aan een tekeningtype kunnen meerdere Scopes gekoppeld zijn. Dit geldt bijvoorbeeld voor het tekeningtype _Deelrevisie_.

Definities van de verschillende scopes en validatieregels zijn vastgelegd in [NLCSValidatieRegels.xml](https://github.com/mijnaansluiting/Inhoudelijke-validaties/blob/main/doc/NLCSValidatieRegels.xml). Deze zijn [hier](https://mijnaansluiting.github.io/Inhoudelijke-validaties/doc/NLCSValidatieRegels.html) in leesbare vorm terug te vinden. 

Dit concept, samen met de hiervoor genoemde definities, zijn verwerkt in de software van de inhoudelijke validaties. 

## Implementatie

Op de pagina [_Toepassen Inhoudelijk Validatie_](https://github.com/mijnaansluiting/Inhoudelijke-validaties/wiki/Toepassen-Inhoudelijke-Validatie) staat een gedetailleerd stappenplan om zelf inhoudelijke validatie te implementeren binnen je applicatie. Een aantal uitgewerkte voorbeelden zijn in [een aparte repository](https://github.com/krn-sytse/Inhoudelijke-validaties-examples) ter inspiratie te vinden. 

## Testbestanden

Om de werking van elke validatieregel te testen zijn er [testbestanden](https://github.com/mijnaansluiting/Inhoudelijke-validaties/blob/main/test/rule_validation_data). Deze testbestanden kunnen ontwikkelaars extra context bieden bij het integreren van de software in hun oplossing. Extra informatie over de testbestanden, waaronder visualisaties van de testdata, zijn op de pagina [_Validatieregels extra info_](https://github.com/mijnaansluiting/Inhoudelijke-validaties/wiki/Validatieregels-extra-info) te vinden. 

## Versiebeheer

In `configuration/versions.xml` staan de NLCS++ versies die ondersteund worden door de Inhoudelijke Validatie software. Bij de release van een nieuwe NLCS++ versie moet deze toegevoegd worden aan dit manifest. Als er versies in dit manifest staan die geen folder hebben, dan faalt de pipeline. Ook faalt de pipeline als er folders voor versies in staan die niet geregistreerd staan in het manifest.

De versienummering van deze software volgt het volgende patroon:
- Apart Versienummer (los van NLCS++): vYYYY.N.P
  - Bijvoorbeeld v2026.2.0 of v2026.2.3
- Niet herleidbaar naar NLCS++
- YYYY increase wanneer bij de eerste N-release die in een nieuw kalenderjaar wordt uitgebracht; N begint dan weer bij 1
  Inhoudelijke validaties ondersteunen meerdere NLCS++ versies, welke herleidbaar zijn in een manifest o.i.d.
  1 softwarepackage bevordert hergebruik.
- NLCSppValidatieRegels.xml - Aangeven per regel en scope op welke NLCS++ versies deze betrekking hebben.
- Soorten changes i.r.t. versienummer:
  -Aanpassing Validatieregel - Increase N
  - Bugfix Validatieregel - Increase P
  - Ernst aanpassing Validatieregel - Increase P/N (discussie
  - Nieuwe validatieregel - Increase N
  - Verwijderen validatieregel - Increase N
  - Nieuwe scope --> Increase N
  - Aanpassing scope (regel/wel of niet) - Increase N
  - Verwijderen scope --> Increase N
  - Ondersteuning nieuwe versie NLCS++ - Increase N
  - Verwijdering ondersteuning oude versie NLCS++ - Increase N
