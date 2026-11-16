**Let op: Alleen versies die gepubliceerd zijn op [het repository van NLCS++](https://github.com/mijnaansluiting/NLCSpp) kunnen worden aangemaakt, mocht de versie niet bestaan faalt de hele pipeline.**

**Let op: Een 'nieuwe' versie is een delta op basis van vorige versies. Een regel die niet wordt aangepast ten opzichte van een vorige versie hoeft niet opnieuw in een versie.**
# 1. Voeg versie toe aan XML register
In `configuration/versions.xml`, voeg de versie toe aan de registry. Dit telt gelijk als manifest van de beschikbare versies
```xml
<version id="vxx.x"/>
```

# 2. Maak de folder
Hiervoor kan een duplicaat gemaakt worden van een al bestaande versie. De structuur blijft hetzelfde. De contents kunnen verwijderd worden, het gaat hier alleen om de structuur.

# 3. Implementeer de versie
Met meerdere versies is de structuur lichtelijk aangepast, 1 versie bestaat uit de volgende subfolders:
- `assets` is een auto-gegenereerde folder met SVG bestanden van bepaalde tests.
- `doc` is de folder met de documentatie. De HTML pagina is auto gegenereerd, op basis van het XML document.
- `rules` is de folder met alle regels/logica, deze is weer opgedeeld in verschillende subfolders:
  - `rules/abstract_patterns/` bevat de Schematron validaties, opgedeeld in subfolders op basis van hun categorie. **Let op: Alleen regels die aangepast/toegevoegd worden dienen in de nieuwe versie te zitten.**
  - `rules/patterns/` bevat de patterns van de regel. 
  - `rules/main.sch` is het bestand waar de regels en functies samen leven. Refereer altijd relatief naar het bestand wat geïmporteerd moet worden. Dit is nodig voor de CI/CD en zorgt voor een duidelijk versieoverzicht per bestand/regel. Zorg er ook voor dat de `active_version` op de juiste versie staat.
  ```xml
     <!-- correct -->
     <include href="../../v12.1/rules/abstract_patterns/bestand/aanwezigheid_maaiveldhoogte.sch"/>
     <!-- incorrect -->
     <include href="abstract_patterns/bestand/aanwezigheid_maaiveldhoogte.sch"/>
  ```
- `test` bevat alle data om testen te valideren. Laat `scope_validation_data/scope_template.xml` voor wat het is, zorg er alleen voor dat deze conform de XSD is.
- in `rule_validation_data`, voeg test XMLs toe. Minstens 1 falende en 1 slagende test. In een situatie waar meerdere falende situaties voor kunnen komen gaat de voorkeur uit naar meerdere bestanden. **Let op: Als er een SVG voor de testdata nodig is, zorg dat er een _ingevuld_ geometrie object in zit.**
- `xsl_functions` bevat alle XSL functies. Mocht er geen expliciete verandering nodig zijn, laat deze voor wat het is.

## Configuratie
In `configuration/sys_config.xml`, zorg dat er configuratie voor de nieuwe versie is. Als er niks aan deze veranderd, kan de meest recente versie gekopieerd worden.

# 4. Genereer de nieuwe documentatie
In `vxx.x/doc/NLCSValidatieRegels.xml` wordt nieuwe documentatie aangemaakt voor nieuwe regels, en voor regels die aangepast zijn wordt ook de relevante documentatie aangepast. Run vervolgens de volgende scripts:
```
scripts/generate_and_compare_htmls.sh vxx.x
scripts/generate_and_compare_svgs.sh vxx.x
```
Hierbij is `vxx.x` de nieuwe versie.

# 5. Maak een release
Hiervoor wordt het GitHub tag systeem gebruikt. Run het volgende in Git:

```
git checkout main && git pull
git tag vxxxx.x
git push origin vxxxx.x
```
   - Apart Versienummer (los van NLCS++): vYYYY.N.P
      - Bijvoorbeeld v2026.2.0 of v2026.2.3
      - Niet herleidbaar naar NLCS++
   - YYYY increase wanneer bij de eerste N-release die in een nieuw kalenderjaar wordt uitgebracht; N begint dan weer bij 1
   - Inhoudelijke validaties ondersteunen meerdere NLCS++ versies, welke herleidbaar zijn in een manifest o.i.d.
      - 1 softwarepackage bevordert hergebruik.
   - NLCSppValidatieRegels.xml - Aangeven per regel en scope op welke NLCS++ versies deze betrekking hebben.
   - Soorten changes i.r.t. versienummer:
      - Aanpassing Validatieregel - Increase N
      - Bugfix Validatieregel - Increase P
      - Ernst aanpassing Validatieregel - Increase P/N (discussie
      - Nieuwe validatieregel - Increase N
      - Verwijderen validatieregel - Increase N
      - Nieuwe scope --> Increase N
      - Aanpassing scope (regel/wel of niet) - Increase N
      - Verwijderen scope --> Increase N
      - Ondersteuning nieuwe versie NLCS++ - Increase N
      - Verwijdering ondersteuning oude versie NLCS++ - Increase N