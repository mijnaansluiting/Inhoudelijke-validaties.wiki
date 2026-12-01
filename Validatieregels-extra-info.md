# Waarschuwing omtrent het gebruik van de testdata

Om te begrijpen hoe de inhoudelijke validaties werken, kan het beste gebruik worden gemaakt van de [testbestanden](https://github.com/mijnaansluiting/Inhoudelijke-validaties/tree/develop/v12.1/test/rule_validation_data). Deze bevatten concrete voorbeelden per regelnummer wanneer de betreffende validatieregel moet slagen/falen. 

De data in de testbestanden zijn bewust zo beperkt mogelijk gehouden zodat ieder regel als losse unit getest kan worden. De testbestand bevatten dan ook enkel de NLCS++ velden die broodnodig zijn voor iedere testcase, terwijl wel nog voldaan wordt aan de eisen van de NLCS++ XSD's. Als gevolg hiervan behoren de meeste testbestanden tot geen enkele [scope](https://mijnaansluiting.github.io/Inhoudelijke-validaties/doc/NLCSValidatieRegels.html#Bestaande%20Situatie).

Bij het voorbereiden van de [releases](https://github.com/mijnaansluiting/Inhoudelijke-validaties/releases) wordt er aan elke regel een scope-check toegevoegd, waardoor elke validatieregel enkel worden afgetrapt op objecten die binnen de scope van het bestand vallen.

***

# Visualisatie testdata

Hieronder volgt een overzicht van alle validatieregels met geometrische testdata. Doormiddel van visualisaties van de testdata is het gemakkelijker te begrijpen hoe, waarmee, en waarop er exact getest wordt. Deze afbeeldingen zijn direct uit de actuele testdata gegenereerd.

Per regel staat eerst een algemene omschrijving van wat de regel test, gevolgd door één afbeelding per unieke testsituatie. Veel testbestanden verschillen alleen in objecttype of kenmerken (bijv. `MSkabel` vs. `LSkabel`, of `Fase` `L1` vs. `L2`) en leveren dezelfde afbeelding op; die situaties zijn onder één afbeelding samengevoegd. Bij elke afbeelding staat of de validatie moet slagen (✅) of falen (❌).

> [!NOTE]
> De afbeeldingen tonen de `Status` van objecten niet. Objecten met `Status` `VERWIJDERD` tellen bij R.20 t/m R.23, R.25, R.26 en R.39 niet als verbonden, ook als hun geometrie een ander object raakt. Waar een verwijderd object het verschil maakt, wordt het bij de afbeelding met zijn label genoemd.

## v12.1

### R.3 - Geometrie binnen Projectvlak

Iedere geometrie (punt, lijn of vlak) moet interactie hebben met het projectvlak van de `AprojectReferentie`: volledig erbinnen, op de rand, of er doorheen lopend. Alleen objecten die volledig buiten het projectvlak liggen falen. In de voorbeelden is vlak `A` (gestreepte omlijning) het projectvlak.

![R.3/passing/passing](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.3/passing/passing.svg)

- ✅ Punten, lijnen en vlakken die binnen het projectvlak liggen, de rand raken, het projectvlak kruisen of het projectvlak volledig omsluiten

![R.3/passing/line_barely_touching_area](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.3/passing/line_barely_touching_area.svg)

- ✅ Lijn die het projectvlak op minder dan 1 millimeter nadert

![R.3/failing/msmof_point_outside](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.3/failing/msmof_point_outside.svg)

- ❌ Punt volledig buiten het projectvlak

![R.3/failing/msmof_point_outside_in_concave_area](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.3/failing/msmof_point_outside_in_concave_area.svg)

- ❌ Punt buiten het projectvlak, in het concave deel van de polygoon

![R.3/failing/mskabel_line_fully_outside](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.3/failing/mskabel_line_fully_outside.svg)

- ❌ Lijn volledig buiten het projectvlak

![R.3/failing/msstation_area_fully_outside](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.3/failing/msstation_area_fully_outside.svg)

- ❌ Vlak volledig buiten het projectvlak

### R.4 - Lijn geometrie

Lijnen en de omtrek van vlakken moeten voldoen aan de inmeeteisen: ieder segment tussen twee opeenvolgende punten is minimaal 10 cm en maximaal 50 m lang. Bij lijnen mag de hoek tussen twee opeenvolgende segmenten daarnaast niet groter zijn dan 45 graden. Voor objecten binnen 1 meter van een Aaanlegtechniek wordt de segmentlengte door [R.43](#r43---lijn-geometrie-voor-aanlegtechnieken-en-nabije-objecten) gecontroleerd.

![R.4/passing/mskabel](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.4/passing/mskabel.svg)

- ✅ Lijn met segmenten net binnen de grenzen (net minder dan 50 m, net meer dan 10 cm) en een hoek van precies 45 graden

![R.4/passing/msstation](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.4/passing/msstation.svg)

- ✅ Vlak waarvan de segmenten net binnen de grenzen vallen

![R.4/failing/mskabel_line_too_short](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.4/failing/mskabel_line_too_short.svg)

- ❌ Lijn met een segment korter dan 10 cm

![R.4/failing/mskabel_line_too_long](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.4/failing/mskabel_line_too_long.svg)

- ❌ Lijn met een segment langer dan 50 m

![R.4/failing/mskabel_angle_too_steep](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.4/failing/mskabel_angle_too_steep.svg)

- ❌ Lijn met een hoek van meer dan 45 graden tussen twee segmenten

![R.4/failing/msstation_line_too_short](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.4/failing/msstation_line_too_short.svg)

- ❌ Vlak met een segment korter dan 10 cm

![R.4/failing/msstation_line_too_long](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.4/failing/msstation_line_too_long.svg)

- ❌ Vlak met een segment langer dan 50 m

### R.20 - Topologie punt objecten Elec

Puntobjecten van Elec (moffen en overdrachtspunten) mogen niet zweven, maar moeten op een kabel van het juiste netvlak liggen: MS-punten op een `MSkabel`, LS-punten en `Eaardmof` op een `LSkabel`. Het punt mag op een uiteinde, een knik of midden op een segment van de kabel liggen. Een kabel met `Status` `VERWIJDERD` telt niet mee.

![R.20/passing/msmof](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.20/passing/msmof.svg)

- ✅ Punten op een uiteinde, een knik en midden op een segment van een kabel van het juiste netvlak

![R.20/failing/msmof_disconnected](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.20/failing/msmof_disconnected.svg)

- ❌ Punt dat niet op een kabel ligt

![R.20/failing/msmof_connected_to_lskabel](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.20/failing/msmof_connected_to_lskabel.svg)

- ❌ Punt dat op een kabel van een ander netvlak ligt

![R.20/failing/msmof_connected_to_verwijderd_mskabel](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.20/failing/msmof_connected_to_verwijderd_mskabel.svg)

- ❌ Punt dat alleen op een kabel met `Status` `VERWIJDERD` ligt (kabel `C`)

### R.21 - Geldig eindpunt kabel

Beide uiteinden van een kabel moeten verbonden zijn met een object dat voor dat kabeltype een geldig eindpunt is (bijv. een mof, overdrachtspunt, `MSstation` of `LSkast`). Kabels met `Bedrijfstoestand` `VERLATEN` en uiteinden buiten het projectvlak worden niet gecontroleerd. Een object met `Status` `VERWIJDERD` is geen geldig eindpunt.

![R.21/passing/mskabel](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.21/passing/mskabel.svg)

- ✅ `MSkabel`s met uiteinden op een overdrachtspunt, een mof en een station

![R.21/passing/lskabel](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.21/passing/lskabel.svg)

- ✅ `LSkabel`s met uiteinden op overdrachtspunten, een mof, een station en een kast

![R.21/passing/eaarddraad](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.21/passing/eaarddraad.svg)

- ✅ `Eaarddraad`en met uiteinden op moffen, een aardpen, een station en een kast

![R.21/passing/mskabel_disconnected_but_verlaten](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.21/passing/mskabel_disconnected_but_verlaten.svg)

- ✅ Kabel met onverbonden uiteinden, maar met `Bedrijfstoestand` `VERLATEN`
- ❌ Kabel met onverbonden uiteinden

![R.21/passing/mskabel_disconnected_but_outside_of_area](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.21/passing/mskabel_disconnected_but_outside_of_area.svg)

- ✅ Kabel met onverbonden uiteinden die buiten het projectvlak liggen

![R.21/failing/mskabel_one_end_disconnected](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.21/failing/mskabel_one_end_disconnected.svg)

- ❌ Kabel met één geldig en één onverbonden uiteinde

![R.21/failing/lskabel_ends_at_verwijderd_lsmof](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.21/failing/lskabel_ends_at_verwijderd_lsmof.svg)

- ❌ Kabel waarvan één uiteinde op een mof met `Status` `VERWIJDERD` ligt (mof `D`)

![R.21/failing/mskabel_ends_at_verwijderd_msstation](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.21/failing/mskabel_ends_at_verwijderd_msstation.svg)

- ❌ Kabel waarvan één uiteinde op een station met `Status` `VERWIJDERD` ligt (station `D`)

### R.22 - Kabels zelfde Netvlak

Kabels die via een mof met elkaar verbonden zijn moeten van hetzelfde netvlak zijn: een `MSkabel` mag via een `MSmof` alleen met een andere `MSkabel` verbonden zijn, en een `LSkabel` via een `LSmof` alleen met een andere `LSkabel`. Moffen en kabels met `Status` `VERWIJDERD` tellen niet mee.

![R.22/passing/mskabel](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.22/passing/mskabel.svg)

- ✅ Twee kabels en een mof van hetzelfde netvlak
- ❌ Twee kabels via een mof verbonden, waarbij één kabel van een ander netvlak is (LS, MS of HS)

![R.22/passing/lskabel_to_verwijderd_mskabel_through_lsmof](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.22/passing/lskabel_to_verwijderd_mskabel_through_lsmof.svg)

- ✅ `LSkabel` `B` en `MSkabel` `C` via `LSmof` `D`, waarbij de `MSkabel` of de mof `Status` `VERWIJDERD` heeft

### R.23 - Verbonden kabels juiste kenmerken

Kabels die via een mof met elkaar verbonden zijn moeten dezelfde `Bedrijfstoestand`, `Subnettype`, `Verbindingnummer` en `Spanningsniveau` hebben. Bij een `LSmof` hangen de uitzonderingen af van de `Functie`: bij `AANSLUIT AFTAK` mogen `Subnettype` en `Spanningsniveau` verschillen, bij `COMBI LS OV` alleen `Spanningsniveau`. Een `LSkabel` aan een `LSmof` met `Functie` `AFTAK EINDMOF` moet `Subnettype` `DISTRIBUTIE` hebben. Moffen en kabels met `Status` `VERWIJDERD` tellen niet mee.

![R.23/passing/mskabel](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.23/passing/mskabel.svg)

- ✅ Twee kabels via een mof verbonden, met gelijke kenmerken
- ❌ Twee kabels via een mof verbonden, waarvan `Bedrijfstoestand`, `Spanningsniveau`, `Subnettype` of `Verbindingnummer` verschilt

![R.23/passing/lskabel_aansluit_aftak](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.23/passing/lskabel_aansluit_aftak.svg)

- ✅ Twee `LSkabel`s via een `LSmof` met `Functie` `AANSLUIT AFTAK` of `COMBI LS OV`, met verschillend `Subnettype` of `Spanningsniveau` waar dat is toegestaan
- ❌ Idem, maar met verschillende `Bedrijfstoestand` of `Verbindingnummer`, of een verschillend `Subnettype` bij `COMBI LS OV` of `VERBINDING`

![R.23/passing/lskabel_aansluit_aftak_and_verbinding](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.23/passing/lskabel_aansluit_aftak_and_verbinding.svg)

- ✅ Kabel met aan de ene kant een `AANSLUIT AFTAK` en aan de andere kant een `VERBINDING`, waarbij de kabels achter de `VERBINDING` gelijke kenmerken hebben
- ❌ Idem, maar met een verschillend `Subnettype` achter de `VERBINDING`

![R.23/passing/lskabel_aftak_eindmof](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.23/passing/lskabel_aftak_eindmof.svg)

- ✅ `LSkabel` aan een `LSmof` met `Functie` `AFTAK EINDMOF`, met `Subnettype` `DISTRIBUTIE`
- ❌ Idem, maar met `Subnettype` `AANSLUITNET`

![R.23/passing/mskabel_connected_to_verwijderd_mskabel](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.23/passing/mskabel_connected_to_verwijderd_mskabel.svg)

- ✅ Twee kabels via een mof verbonden, met verschillende kenmerken, waarbij kabel `C` `Status` `VERWIJDERD` heeft

### R.25 - Verbonden kabels juiste fase

De `FaseAanduiding` van kabels die door een mof verbonden zijn moet kloppen met het aantal kabels: bij 2 of 3 kabels moeten alle fasen gelijk zijn, bij 4 kabels moet één kabel `3 Fasen` zijn en de andere drie samen `L1`, `L2` en `L3`. Bij 1 of meer dan 4 kabels vindt geen controle plaats. Alleen `3 Fasen`, `L1`, `L2` en `L3` zijn toegestaan. Bij een `LSmof` met `Functie` `AANSLUIT AFTAK` of `COMBI LS OV` mogen de fasen verschillen. Kabels met `Status` `VERWIJDERD` tellen niet mee.

![R.25/passing/msmof_1_cable](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.25/passing/msmof_1_cable.svg)

- ✅ Mof met 1 kabel (geen controle)

![R.25/passing/msmof_2_cables_3_fasen](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.25/passing/msmof_2_cables_3_fasen.svg)

- ✅ Mof met 2 kabels met dezelfde fase
- ❌ Mof met 2 kabels met verschillende fasen, of met fase `N`

![R.25/passing/msmof_3_cables_3_fasen](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.25/passing/msmof_3_cables_3_fasen.svg)

- ✅ Mof met 3 kabels met dezelfde fase
- ✅ Mof met 2 kabels met dezelfde fase en een derde kabel met een andere fase, die `Status` `VERWIJDERD` heeft (kabel `E`)
- ❌ Mof met 3 kabels met verschillende fasen, of met fase `N`

![R.25/passing/msmof_4_cables](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.25/passing/msmof_4_cables.svg)

- ✅ Mof met 4 kabels: `3 Fasen`, `L1`, `L2` en `L3`
- ❌ Mof met 4 kabels waarbij een fase ontbreekt of dubbel voorkomt, of met fase `N`

![R.25/passing/msmof_5_cables](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.25/passing/msmof_5_cables.svg)

- ✅ Mof met 5 kabels (geen controle)

![R.25/passing/lsmof_aansluit_aftak_3_fasen_l1](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.25/passing/lsmof_aansluit_aftak_3_fasen_l1.svg)

- ✅ `LSmof` met `Functie` `AANSLUIT AFTAK` waarvan de verbonden kabels verschillende fasen hebben
- ❌ Idem, maar met fase `N`, of een `LSmof` met `Functie` `VERBINDING` waarvan de fasen verschillen

![R.25/passing/lsmof_combi_ls_ov](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.25/passing/lsmof_combi_ls_ov.svg)

- ✅ `LSmof` met `Functie` `COMBI LS OV` waarvan de verbonden kabels verschillende fasen hebben
- ❌ Idem, maar met fase `N`

### R.26 - Aantal kabels en mof functie

Het aantal kabels dat met een mof verbonden is moet passen bij de `Functie` van de mof:

- 1 kabel bij `EINDMOF`, `EINDDOP`, `LOODKOP`, `EIND GEAARD` en `AFTAK EINDMOF`
- 2 kabels bij `VERBINDING`, `ZEGELWIJZIGING`, `MANTELREPARATIE`, `AANSLUIT AFTAK` en `AFTAK NIET SPLITSEND`
- 3 kabels bij `AFTAK SPLITSEND` en `COMBI LS OV`
- 4 kabels bij `3FASE 3x1FASE`

Een kabel die door de mof heen loopt telt als 1 kabel, net als een kabel die bij de mof eindigt. Kabels met `Status` `VERWIJDERD` tellen niet mee. Een `Eaardmof` heeft geen functie, maar moet met minstens één `Eaarddraad` verbonden zijn.

![R.26/passing/msmof_eind_geaard](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.26/passing/msmof_eind_geaard.svg)

- ✅ Mof met 1 kabel bij een functie die 1 kabel vraagt, of `Eaardmof` met 1 `Eaarddraad`
- ❌ Mof met 1 kabel bij `VERBINDING`, `ZEGELWIJZIGING` of `MANTELREPARATIE`
- ❌ `Eaardmof` waarvan de enige `Eaarddraad` `Status` `VERWIJDERD` heeft (aarddraad `C`)

![R.26/passing/msmof_mantelreparatie](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.26/passing/msmof_mantelreparatie.svg)

- ✅ Mof met 2 kabels bij `VERBINDING`, `ZEGELWIJZIGING` of `MANTELREPARATIE`
- ❌ Mof met 2 kabels bij een functie die 1 kabel vraagt, of bij `AFTAK SPLITSEND` of `COMBI LS OV`
- ❌ `VERBINDING` waarvan kabel `D` `Status` `VERWIJDERD` heeft, zodat er maar 1 kabel telt

![R.26/passing/msmof_aftak_splitsend](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.26/passing/msmof_aftak_splitsend.svg)

- ✅ Mof met 3 kabels bij `AFTAK SPLITSEND` of `COMBI LS OV`
- ✅ `VERBINDING` met 3 kabels, waarvan kabel `D` `Status` `VERWIJDERD` heeft, zodat er 2 kabels tellen
- ❌ Mof met 3 kabels bij `AANSLUIT AFTAK` of `AFTAK NIET SPLITSEND` (de hoofdkabel is bij de mof gesplitst), of bij `3FASE 3x1FASE`

![R.26/passing/lsmof_aftak_niet_splitsend](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.26/passing/lsmof_aftak_niet_splitsend.svg)

- ✅ `AANSLUIT AFTAK` of `AFTAK NIET SPLITSEND` op een doorlopende kabel `C`, met een aftakkende kabel `D` (2 kabels)
- ❌ `AFTAK SPLITSEND` op een doorlopende kabel: die telt als 1 kabel, dus 2 kabels in plaats van 3

![R.26/passing/msmof_3fase_3x1fase](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.26/passing/msmof_3fase_3x1fase.svg)

- ✅ `3FASE 3x1FASE` met 4 kabels

![R.26/failing/eaardmof](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.26/failing/eaardmof.svg)

- ❌ `Eaardmof` zonder `Eaarddraad`, of een mof zonder `Functie`

### R.36 - Afstand mantelbuis tot inhoud

De inhoud van een `Amantelbuis` (de objecten gekoppeld via `AmantelbuisInhoud`) moet over de hele lengte binnen 1 meter van de mantelbuis liggen. De controle gaat ervan uit dat een mantelbuis zichzelf niet kruist.

![R.36/passing/single_line](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.36/passing/single_line.svg)

- ✅ Inhoud exact op een mantelbuis van 1 segment

![R.36/passing/single_line_offset](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.36/passing/single_line_offset.svg)

- ✅ Inhoud binnen 1 m van een mantelbuis van 1 segment

![R.36/passing/multi_line](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.36/passing/multi_line.svg)

- ✅ Inhoud exact op een mantelbuis van meerdere segmenten

![R.36/passing/multi_line_offset](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.36/passing/multi_line_offset.svg)

- ✅ Inhoud binnen 1 m van een mantelbuis van meerdere segmenten

![R.36/passing/u_turn](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.36/passing/u_turn.svg)

- ✅ Inhoud exact op een mantelbuis in een U-bocht

![R.36/passing/u_turn_offset](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.36/passing/u_turn_offset.svg)

- ✅ Inhoud binnen 1 m van een mantelbuis in een U-bocht

![R.36/passing/complex](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.36/passing/complex.svg)

- ✅ Inhoud met zeer veel coördinaten, waaronder opeenvolgend dezelfde coördinaat

![R.36/passing/ends_at_same_position](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.36/passing/ends_at_same_position.svg)

- ✅ Inhoud die op exact hetzelfde punt eindigt als de mantelbuis

![R.36/passing/exact_same_position](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.36/passing/exact_same_position.svg)

- ✅ Inhoud met exact dezelfde coördinaten als de mantelbuis

![R.36/failing/single_line](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.36/failing/single_line.svg)

- ❌ Inhoud niet volledig binnen 1 m van een mantelbuis van 1 segment

![R.36/failing/multi_line](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.36/failing/multi_line.svg)

- ❌ Inhoud niet volledig binnen 1 m van een mantelbuis van meerdere segmenten

![R.36/failing/u_turn](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.36/failing/u_turn.svg)

- ❌ Inhoud niet volledig binnen 1 m van een mantelbuis in een U-bocht

### R.39 - Mof verbonden kabels gelijk verbindingnummer

Kabels die met een `MSmof` of `LSmof` verbonden zijn moeten hetzelfde `Verbindingnummer` hebben als de mof zelf. Kabels met `Status` `VERWIJDERD` tellen niet mee.

![R.39/passing/msmof](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.39/passing/msmof.svg)

- ✅ Mof en verbonden kabel met hetzelfde `Verbindingnummer`
- ❌ Mof en verbonden kabel met een verschillend `Verbindingnummer`

![R.39/passing/msmof_verwijderd_kabel](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.39/passing/msmof_verwijderd_kabel.svg)

- ✅ Mof en kabel `C` met hetzelfde `Verbindingnummer`, en kabel `D` met een ander `Verbindingnummer` die `Status` `VERWIJDERD` heeft

### R.43 - Lijn geometrie voor Aanlegtechnieken en nabije objecten

Een `Aaanlegtechniek` en de kabels, aarddraden en mantelbuizen die binnen 1 meter van een `Aaanlegtechniek` liggen, moeten voldoen aan de inmeeteisen voor segmentlengte: ieder segment is minimaal 10 cm en maximaal 50 m lang. De hoek tussen segmenten wordt voor deze objecten door [R.4](#r4---lijn-geometrie) gecontroleerd.

![R.43/passing/aaanlegtechniek](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.43/passing/aaanlegtechniek.svg)

- ✅ `Aaanlegtechniek` met segmenten net binnen de grenzen

![R.43/passing/mskabel](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.43/passing/mskabel.svg)

- ✅ Object binnen 1 m van een `Aaanlegtechniek`, met segmenten binnen de grenzen

![R.43/failing/aaanlegtechniek_line_too_short](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.43/failing/aaanlegtechniek_line_too_short.svg)

- ❌ `Aaanlegtechniek` met een segment korter dan 10 cm

![R.43/failing/aaanlegtechniek_line_too_long](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.43/failing/aaanlegtechniek_line_too_long.svg)

- ❌ `Aaanlegtechniek` met een segment langer dan 50 m

![R.43/failing/eaarddraad_line_too_short](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.43/failing/eaarddraad_line_too_short.svg)

- ❌ Object binnen 1 m van een `Aaanlegtechniek` met een segment korter dan 10 cm

![R.43/failing/amantelbuis_line_too_long](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/v12.1/assets/R.43/failing/amantelbuis_line_too_long.svg)

- ❌ Object binnen 1 m van een `Aaanlegtechniek` met een segment langer dan 50 m
