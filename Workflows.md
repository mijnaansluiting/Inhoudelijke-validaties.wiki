# Doc Validation CI

## Trigger

Aanmaken/updaten van een pull request en bij een push naar `main`.

## Stappen

1. **Run tests** 
   
   Valideert dat `doc/NLCSValidatieRegels.xml` voldoet aan de eisen van `doc/NLCSValidatieRegels.xsd`.

2. **Install dependencies** 

   Installeert de benodigde Saxon-HE (en SchXslt2) afhankelijkheden.

3. **Generate and compare HTMLs** 

   Genereert `NLCSValidatieRegels.html` en controleert of deze overeenkomt met de huidige inhoud van het bestand. 

## Voorbeeld falende run

<img width="1364" height="263" alt="image" src="https://github.com/user-attachments/assets/3cb3512c-c9f7-40fc-993d-318cfb5670cf" />

# Rule Coverage CI

## Trigger

Aanmaken/updaten van een pull request en bij een push naar `main`.

## Stappen

1. **Check rule coverage** 

   Controleert of alle regels uit `doc/NLCSValidatieRegels.xml` gedekt zijn in `validation_schemas/base/v11.sch`. Workflow faalt indien regels niet geïmplementeerd zijn en/of niet bestaande regels in het Schematron bestand aanwezig zijn.

## Voorbeeld falende run

<img width="913" height="288" alt="image" src="https://github.com/user-attachments/assets/d765f1c2-b3cd-4b00-8ac2-5dd25e2e561a" />

# Rule Validation CI

## Trigger

Aanmaken/updaten van een pull request en bij een push naar `main`.

## Stappen

1. **Install dependencies** 

   Installeert de benodigde Saxon-HE en SchXslt2 afhankelijkheden.

2. **Transpile phases to XSL** 

   Transpileert de Schematron bestanden naar een apart XSL bestand per fase (regel). Hierdoor is het mogelijk om per regel geïsoleerd te testen.  

3. **Validate templates** 

   Voert de validatie van de regel-specifieke testdata uit. Hierbij wordt voor elke regel zowel de slagende als falende testdata (respectievelijk te vinden in `templates/v11/[regelnummer]/passing` en `templates/v11/[regelnummer]/failing`) gebruikt en wordt er voor elke test een validatierapport gegenereerd. 

4. **Upload validation results**

   Upload de validatierapporten als een artifact, wat nuttig zijn bij het debuggen van de tests of workflow.

5. **Validate test reports** 
   
   Controlleert of elk validatierapport van de slagende testdata geslaagd is (geen falende asserts bevat), en elk validatierapport van de falende testdata gefaald is (op zijn minst één falende assert bevat). 

## Voorbeeld falende* run

<img width="1348" height="630" alt="image" src="https://github.com/user-attachments/assets/2d72d4aa-e686-419d-8e91-84075f1a65e1" />

_*Artifact wordt ook geüpload bij een succesvolle run._

# Scope Validation CI

## Trigger

Aanmaken/updaten van een pull request en bij een push naar `main`.

## Stappen

1. **Install dependencies** 

   Installeert de benodigde Saxon-HE en SchXslt2 afhankelijkheden.

2. **Add scope checks**

   Maakt kopieën van de bestanden in `validation_schemas/abstract_patterns` waarbij aan elke context (bijvoorbeeld `nlcs:MSkabel`) een filter wordt toegevoegd dat controleert of de validatie van de regel uitgevoerd moet worden afhankelijk van de scope van de context. Deze kopieën worden in `validation_schemas/abstract_patterns_scope_checks` opgeslagen. 

   Vervolgens wordt er een kopie gemaakt van het Schematron basisbestand `validation_schemas/base/v11.sch` die gebruikt maakt van de zojuist gekopieërde `abstract_patterns_scope_check` bestanden. Deze kopie wordt in `validation_schemas/base_scope_checks/v11.sch` opgeslagen.

3. **Transpile Schematron to XSL**

   Transpileer de Schematron bestanden met scope checks naar XSL.

4. **Validate scopes**

   Voor elke scope worden kopieën gemaakt van het `test/scope_validation_data/v11/scope_template.xml` met alle mogelijk combinaties van tekening type, status en bedrijfstoestand. Dit template bestand bevat elk NLCS++ objecttype dat gevalideerd wordt.

   Vervolgens wordt er met elke kopie een validatie uitgevoerd. Het validatierapport wordt uitgelezen om vast te leggen welke validatieregels uitgevoerd zijn (slagend dan wel falend). Deze worden vervolgens vastgelegd, samen met de regels die verwacht waren, de regels die missen en de regels die niet verwacht waren met wel uitgevoerd zijn. Als er missende of onbedoelde validatieregels aanwezig zijn wordt de dit gerapporteerd en zal de workflow falen.

## Voorbeeld falende run

<img width="1325" height="899" alt="image" src="https://github.com/user-attachments/assets/5fd19fbe-e263-4080-95f8-1b45720c2b2b" />

# Deliverables

## Trigger

Pushen van een tag, startend met `v` (bijvoorbeeld `v1.0.0`).

## Stappen

1. **Install dependencies** 

   Installeert de benodigde Saxon-HE en SchXslt2 afhankelijkheden.

2. **Add scope checks:** 

   Maakt kopieën van de bestanden in `validation_schemas/abstract_patterns` waarbij aan elke context (bijvoorbeeld `nlcs:MSkabel`) een filter wordt toegevoegd dat controleert of de validatie van de regel uitgevoerd moet worden afhankelijk van de scope van de context. Deze kopieën worden in `validation_schemas/abstract_patterns_scope_checks` opgeslagen. 

   Vervolgens wordt er een kopie gemaakt van het Schematron basisbestand `validation_schemas/base/v11.sch` die gebruikt maakt van de zojuist gekopieërde `abstract_patterns_scope_check` bestanden. Deze kopie wordt in `validation_schemas/base_scope_checks/v11.sch` opgeslagen.

3. **Transpile Schematron to XSL**

   Transpileer de Schematron bestanden met scope checks naar XSL.

4. **Bundle deliverables**

   Kopieert en verpakt de benodigde bestanden voor de release in `dist.zip`: 
   - De zojuist getranspileerde XSL-representatie van de Schematron bestanden
   - De benodigde XSL functies voor o.a. geometrie en configuratie
   - Configuratiebestanden uit `doc` en `configuration`
   - Lokalisaties (Nederlands en Engels) van de berichten voor falende asserts 

5. **Upload deliverables**

   Upload de deliverables als een artifact, wat nuttig zijn bij het debuggen van de release of workflow.

6. **Upload release**

   Upload de deliverables (naast de source code) als een release op GitHub.  

## Voorbeeld succesvolle release

<img width="1246" height="591" alt="image" src="https://github.com/user-attachments/assets/39e906f2-2a4b-4f4b-962b-7dd979e39b59" />

