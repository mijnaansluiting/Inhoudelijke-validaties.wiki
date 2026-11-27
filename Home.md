# Inhoudelijke Validaties van NLCS++ Netbeheer

## Concept

NLCS++ Netbeheer ondersteunt de verschillende fasen van het aanlegproces: van het aanleveren van de bestaande situatie tot de eindrevisie. Context voor het uitvoeren van inhoudelijke validaties is daarom van belang. 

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
Met versie v2026.1 is het versienummer van de inhoudelijke validaties niet meer gekoppeld aan de NLCS++ Netbeheer versie. Vanaf deze versie zijn de inhoudelijke validaties geschikt gemaakt om gelijktijdig meerdere NLCS++ Netbeheer versies te ondersteunen.

In `configuration/versions.xml` staan de NLCS++ versies die ondersteund worden door de Inhoudelijke Validatie software. Bij een release waar er een nieuwe NLCS++ Netbeheer versie wordt ondersteund, moet deze toegevoegd worden aan dit manifest.

De versienummering van de software volgt het volgende patroon: v**YYYY**.**N**.**P**

- **YYYY** increase wanneer bij de eerste N-release die in een nieuw kalenderjaar wordt uitgebracht; **N** begint dan weer bij 1.
- Soorten changes i.r.t. versienummer:
  -Aanpassing Validatieregel - Increase **N**
  - Bugfix Validatieregel/scope - Increase **P**
  - Ernst aanpassing Validatieregel - Increase **N**
  - Nieuwe validatieregel - Increase **N**
  - Verwijderen validatieregel - Increase **N**
  - Nieuwe scope - Increase **N**
  - Aanpassing scope (regel/wel of niet) - Increase **N**
  - Verwijderen scope - Increase **N**
  - Ondersteuning nieuwe versie NLCS++ Netbeheer - Increase **N**
  - Verwijdering ondersteuning oude versie NLCS++ Netbeheer - Increase **N**
