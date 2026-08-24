# Waarschuwing omtrent het gebruik van de testdata

Om te begrijpen hoe de inhoudelijke validaties werken, kan het beste gebruik worden gemaakt van de [testbestanden](https://github.com/mijnaansluiting/Inhoudelijke-validaties/blob/main/test/rule_validation_data). Deze bevatten concrete voorbeelden per regelnummer wanneer de betreffende validatieregel moet slagen/falen. 

De data in de testbestanden zijn bewust zo beperkt mogelijk gehouden zodat ieder regel als losse unit getest kan worden. De testbestand bevatten dan ook enkel de NLCS++ velden die broodnodig zijn voor iedere testcase, terwijl wel nog voldaan wordt aan de eisen van de NLCS++ XSD's. Als gevolg hiervan behoren de meeste testbestanden tot geen enkele [scope](https://mijnaansluiting.github.io/Inhoudelijke-validaties/doc/NLCSValidatieRegels.html#Bestaande%20Situatie).

Bij het voorbereiden van de [releases](https://github.com/mijnaansluiting/Inhoudelijke-validaties/releases) wordt er aan elke regel een scope-check toegevoegd, waardoor elke validatieregel enkel worden afgetrapt op objecten die binnen de scope van het bestand vallen.

***

# Visualisatie testdata

Hieronder volgt een overzicht van alle validatieregels met geometrische testdata. Doormiddel van visualisaties van de testdata is het gemakkelijker te begrijpen hoe, waarmee, en waarop er exact getest wordt. Deze afbeeldingen zijn direct uit de actuele testdata gegenereerd.

Per regel bestaan positieve en negatieve situaties (wanneer de validatie respectievelijk moet slagen en falen).

## R.3 - Geometrie binnen Projectvlak

In de voorbeelden hieronder is vlak `A` (met de gestreepte omlijning) het projectvlak.

### Positief

- Punt `B` volledig binnen projectvlak
- Punt `C` exact op rand van projectvlak
- Lijn `D` volledig binnen projectvlak
- Lijn `E` met één punt volledig binnen en één punt volledig buiten projectvlak
- Lijn `F` met punten volledig buiten maar ribbe binnen projectvlak
- Lijn `G` met één punt buiten en één punt exact op rand projectvlak 
- Lijn `H` met een ribbe exact op ribbe van projectvlak maar ook punten buiten projectvlak
- Vlak `I` volledig binnen projectvlak
- Vlak `J` waarvan alle punten binnen het projectvlak liggen maar een ribbe buiten het projectvlak valt
- Vlak `K` waarvan alle punten buiten het projectvlak liggen maar een ribbe binnen het projectvlak valt
- Vlak `L` sluit projectvlak volledig in

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.3/passing/passing.svg)

- Lijn `B` waarvan de afstand tot `A` veel minder dan 1 millimeter is

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.3/passing/line_barely_touching_area.svg)

### Negatief

- Punt `B` volledig buiten projectvlak

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.3/failing/msmof_point_outside.svg)

- Punt `B` volledig buiten projectvlak in concave deel van polygon

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.3/failing/msmof_point_outside_in_concave_area.svg)

- Lijn `B` volledig buiten projectvlak

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.3/failing/mskabel_line_fully_outside.svg)

- Vlak `B` volledig buiten projectvlak 

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.3/failing/msstation_area_fully_outside.svg)

## R.4 - Lijn geometrie

### Positief

- Lijn `B` waarvan het linkersegment net minder dan 50m en rechtersegment net meer dan 10cm lang is, met een hoek van 45 graden tussen beide segmenten 

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.4/passing/mskabel.svg)

- Vlak `B` waarvan het meest linkse segment net minder dan 50m en het meest rechtse segment net meer dan 10cm lang is

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.4/passing/msstation.svg)

### Negatief

- Lijn `B` met lijnsegment korter dan 10cm aan de rechterkant

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.4/failing/mskabel_line_too_short.svg)

- Lijn `B` met lijnsegment langer dan 50m aan de rechterkant

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.4/failing/mskabel_line_too_long.svg)

- Lijn `B` met hoek van meer dan 45 graden tussen lijnsegmenten

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.4/failing/mskabel_angle_too_steep.svg)

- Lijn `B` met lijnsegmenten korter dan 10cm

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.4/failing/msstation_line_too_short.svg)

- Lijn `B` met lijnsegment langer dan 50m

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.4/failing/msstation_line_too_long.svg)

## R.20 - Topologie punt objecten Elec

### Positief

- Mof `C` aan een uiteinde van kabel `B`
- Mof `D` op een knik van kabel `B`
- Mof `E` midden op een segment van kabel `B`

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.20/passing/msmof.svg)

### Negatief

- Mof `C` niet verbonden aan een kabel

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.20/failing/msmof_disconnected.svg)

- Mof `C` verbonden met kabel `B` van een ander netvlak

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.20/failing/msmof_connected_to_lskabel.svg)

## R.21 - Geldig eindpunt kabel

### Positief

- MSkabel `B` met uiteinden verbonden met MSoverdrachtspunt `D` en MSmof `E`
- MSkabel `C` met uiteinden verbonden met MSmof `E` en MSstation `F`

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.21/passing/mskabel.svg)

- LSkabel `B` met uiteinden verbonden met LSoverdrachtspunt `E` en LSmof `F`
- LSkabel `C` met uiteinden verbonden met LSmof `F` en OVLoverdrachtspunt `G`
- LSkabel `D` met uiteinden verbonden met MSstation `H` en LSkast `I`

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.21/passing/lskabel.svg)

- Eaarddraad `B` met uiteinden verbonden met MSmof `F` en LSmof `G`
- Eaarddraad `C` met uiteinden verbonden met LSmof `G` en Eaardmof `H`
- Eaarddraad `D` met uiteinden verbonden met Eaardpen `I` en MSstation `J`
- Eaarddraad `E` met uiteinden verbonden met LSkast `K` en MSstation `L`

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.21/passing/eaarddraad.svg)

- Kabel `B` met onverbonden uiteinden maar met `Bedrijfstoestand` VERLATEN

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.21/passing/mskabel_disconnected_but_verlaten.svg)

- Kabel `B` met onverbonden uiteinden maar liggend buiten projectvlak `A`

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.21/passing/mskabel_disconnected_but_outside_of_area.svg)

### Negatief

- Kabel `B` met beide uiteinden onverbonden

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.21/failing/mskabel_both_ends_disconnected.svg)

- Kabel `B` met 1 geldig eindpunt `C`, maar 1 eindpunt onverbonden 

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.21/failing/mskabel_one_end_disconnected.svg)

## R.22 - Kabels zelfde Netvlak

### Positief

- Kabel `B`, kabel `C` en mof `D` van hetzelfde netvlak

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.22/passing/mskabel.svg)

### Negatief

- Kabel `B` en mof `D` van zelfde netvlak, maar kabel `C` van ander netvlak

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.22/failing/mskabel_to_lskabel_through_msmof.svg)

## R.23 - Verbonden kabels zelfde kenmerken

### Positief

- Kabel `B` verbonden met kabel `C` via mof `D`, beide kabels hebben een overeenkomende `Bedrijfstoestand`, `Spanningsniveau`, `Subnettype` en `Verbindingnummer`

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.23/passing/mskabel.svg)

### Negatief

- Kabel `B` verbonden met kabel `C` via mof `D`, maar `Bedrijfstoestand` komt niet overeen
- Kabel `B` verbonden met kabel `C` via mof `D`, maar `Spanningsniveau` komt niet overeen
- Kabel `B` verbonden met kabel `C` via mof `D`, maar `Subnettype` komt niet overeen
- Kabel `B` verbonden met kabel `C` via mof `D`, maar `Verbindingnummer` komt niet overeen

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.23/failing/mskabel_bedrijfstoestand_mismatch.svg)

## R.25 - Verbonden kabels juiste fase

### Positief

- Mof `B` met 1 verbonden kabel `C` waarvan de `FaseAanduiding` `N` is

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.25/passing/msmof_1_cable.svg)

- Mof `B` met 2 verbonden kabels `C` en `D` waarvan de `FaseAanduiding` gelijk zijn

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.25/passing/msmof_2_cables_3_fasen.svg)

- Mof `B` met 3 verbonden kabels `C`, `D` en `E` waarvan de `FaseAanduiding` gelijk zijn

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.25/passing/msmof_3_cables_3_fasen.svg)

- Mof `B` met 4 verbonden kabels `C`, `D`, `E` en `F` waarvan de `FaseAanduiding` respectievelijk `3 Fasen`, `L1`, `L2` en `L3` zijn  

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.25/passing/msmof_4_cables.svg)

- Mof `B` met 5 verbonden kabels `C`, `D`, `E`, `F` en `G` waarvan de `FaseAanduiding` respectievelijk `3 Fasen`, `L1`, `L2`, `L3` en `L3` zijn  

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.25/passing/msmof_5_cables.svg)


### Negatief

- Mof `B` met 2 verbonden kabels `C` en `D` waarvan de `FaseAanduiding` `N` is
- Mof `B` met 2 verbonden kabels `C` en `D` waarvan de `FaseAanduiding` niet gelijk zijn

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.25/failing/msmof_2_cables.svg)

- Mof `B` met 3 verbonden kabels `C`, `D` en `E` waarvan de `FaseAanduiding` `N` is
- Mof `B` met 3 verbonden kabels `C`, `D` en `E` waarvan de `FaseAanduiding` niet gelijk zijn

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.25/failing/msmof_3_cables.svg)

- Mof `B` met 4 verbonden kabels `C`, `D`, `E` en `F` waarvan de `FaseAanduiding` `N` is
- Mof `B` met 2 verbonden kabels `C`, `D`, `E` en `F` waarvan de `FaseAanduiding` respectievelijk `3 Fasen`, `L1`, `L2` en `L1` zijn

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.25/failing/msmof_4_cables.svg)

## R.26 - Aantal kabels en mof functie

### Positief

- Mof `B` met functie `EIND GEAARD`, `EINDDOP`, `EINDMOF` of `LOODKOP` met 1 verbonden kabel `C`

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.26/passing/msmof_eind_geaard.svg)

- Mof `B` met functie `MANTELREPARATIE`, `VERBINDING` of `ZEGELWIJZIGING` met 2 verbonden kabels `C` en `D`

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.26/passing/msmof_mantelreparatie.svg)

- Mof `B` met functie `AFTAK SPLITSEND` met 2 verbonden kabels `C` en `D` waarvan de `Status` respectievelijk `BESTAAND` en `NIEUW` zijn

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.26/passing/msmof_aftak_existing_cable.svg)

- Mof `B` met functie `AFTAK SPLITSEND` met 3 verbonden kabels `C` en `D` waarvan de `Status` `NIEUW` is

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.26/passing/msmof_aftak.svg)

- Mof `B` met functie `3FASE 3x1FASE` met 4 verbonden kabels `C`, `D`, `E` en `F`

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.26/passing/msmof_3fase_3x1fase.svg)

- Eaardmof `B` verbonden met Eaarddraad `C`

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.26/passing/eaardmof.svg)

### Negatief

- Mof `B` met functie `EIND GEAARD`, `EINDDOP`, `EINDMOF` of `LOODKOP` met 2 verbonden kabel `C` en `D`

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.26/failing/msmof_eind_geaard.svg)

- Mof `B` met functie `MANTELREPARATIE`, `VERBINDING` of `ZEGELWIJZIGING` met 1 verbonden kabels `C`

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.26/failing/msmof_mantelreparatie.svg)

- Mof `B` met functie `AFTAK SPLITSEND` met 2 verbonden kabels `C` en `D` waarvan de `Status` `BESTAAND` is

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.26/failing/msmof_aftak_existing_cable.svg)

- Mof `B` met functie `AFTAK SPLITSEND` met 2 verbonden kabels `C` en `D` waarvan de `Status` `NIEUW` is

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.26/failing/msmof_aftak.svg)

- Mof `B` met functie `3FASE 3x1FASE` met 3 verbonden kabels `C`, `D` en `E`

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.26/failing/msmof_3fase_3x1fase.svg)

- Eaardmof `B` zonder verbonden Eaardraad

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.26/failing/eaardmof.svg)

## R.36 - Afstand mantelbuis tot inhoud

### Positief

- Mantelbuis `C` (bestaand uit 1 segment) waarvan inhoud `B` exact op de mantelbuis ligt

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.36/passing/single_line.svg)

- Mantelbuis `B` (bestaand uit 1 segment) waarvan inhoud `C` binnen 1m van de mantelbuis ligt

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.36/passing/single_line_offset.svg)

- Mantelbuis `B` (bestaand uit meerdere segmenten) waarvan inhoud `C` exact op de mantelbuis ligt

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.36/passing/multi_line.svg)

- Mantelbuis `C` (bestaand uit meerdere segmenten) waarvan inhoud `B` binnen 1m van de mantelbuis ligt

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.36/passing/multi_line_offset.svg)

- Mantelbuis `C` (in U-bocht) waarvan inhoud `B` exact op de mantelbuis ligt

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.36/passing/u_turn.svg)

- Mantelbuis `C` (in U-bocht) waarvan inhoud `B` binnen 1m van de mantelbuis ligt

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.36/passing/u_turn_offset.svg)

- Mantelbuis `C` waarvan inhoud `B` zeer veel coördinated bevat, waaronder sequentieel hetzelfde coordinaat

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.36/passing/complex.svg)

- Mantelbuis `C` waarvan inhoud `B` op exact hetzelfde punt eindigt

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.36/passing/ends_at_same_position.svg)

- Mantelbuis `C` waarvan inhoud `B` exact dezelfde coödinaten heeft

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.36/passing/exact_same_position.svg)

### Negatief

- Mantelbuis `B` (bestaand uit 1 segment) waarvan inhoud `C` niet geheel binnen 1m van de mantelbuis ligt

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.36/failing/single_line.svg)

- Mantelbuis `C` (bestaand uit meerdere segmenten) waarvan inhoud `B` niet geheel binnen 1m van de mantelbuis ligt

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.36/failing/multi_line.svg)

- Mantelbuis `C` (in U-bocht) waarvan inhoud `B` niet geheel binnen 1m van de mantelbuis ligt

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.36/failing/u_turn.svg)

## R.39 - Mof verbonden kabels gelijk verbindingnummer

### Positief

- Mof `B` verbonden met kabel `C`, beide met hetzelfde `Verbindingnummer`

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.39/passing/msmof.svg)

### Negatief

- Mof `B` verbonden met kabel `C`, met elk een ander `Verbindingnummer`

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/develop/assets/R.39/passing/msmof.svg)