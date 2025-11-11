# Validatieregels Extra Info

Hieronder volgt een overzicht van alle validatieregels met een omschrijving voor hoe deze momenteel getest worden.
Per regel bestaan positieve en negatieve situaties (wanneer de validatie respectievelijk moet slagen en falen), welke met bulletpoints worden aangegeven. 

Waar nodig wordt ook een visualisatie van de data weergegeven. Deze afbeeldingen zijn direct uit de actuele testdata gegenereerd.

## R.1 - Bestand bevat NLCS Objecten

### Positief

- Een bestand met 1 AprojectReferentie en 1 ander NLCS object

### Negatief

- Een bestand met alleen 1 AprojectReferentie
- Een bestand met alleen 1 NLCS object

## R.2 - Combinatie NLCS Status en Tekeningsoort

### Positief

#### Bestaande situatie

- Object met `Status` BESTAAND

#### Deelrevisie

- Object met `Status` BESTAAND
- Object met `Status` NIEUW
- Object met `Status` REVISIE
- Object met `Status` VERWIJDERD

#### Definitief ontwerp

- Object met `Status` BESTAAND
- Object met `Status` NIEUW
- Object met `Status` REVISIE
- Object met `Status` VERWIJDERD

#### Eindrevisie

- Object met `Status` BESTAAND
- Object met `Status` NIEUW
- Object met `Status` REVISIE
- Object met `Status` VERWIJDERD

### Negatief

#### Bestaande situatie

- Object met `Status` NIEUW
- Object met `Status` REVISIE
- Object met `Status` VERWIJDERD

## R.3 - Geometrie binnen Projectvlak

In de voorbeelden hieronder is vlak A (met de gestreepte omlijning) het projectvlak.

### Positief

#### Puntgeometrie

- Punt B volledig binnen projectvlak
- Punt C exact op rand van projectvlak

#### Lijngeometrie

- Lijn D volledig binnen projectvlak (in concave deel van polygon)
- Lijn E met één punt volledig binnen en één punt volledig buiten projectvlak
- Lijn F met punten volledig buiten maar ribbe binnen projectvlak
- Lijn G met één punt buiten en één punt exact op rand projectvlak 
- Lijn H met een ribbe exact op ribbe van projectvlak maar ook punten buiten projectvlak

#### Vlakgeometrie

- Vlak I volledig binnen projectvlak
- Vlak J waarvan alle punten binnen het projectvlak liggen maar een ribbe buiten het projectvlak valt
- Vlak K waarvan alle punten buiten het projectvlak liggen maar een ribbe binnen het projectvlak valt
- Vlak L sluit projectvlak volledig in

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.3/passing/passing.svg)

### Negatief

#### Puntgeometrie

- Punt B volledig buiten projectvlak

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.3/failing/point_outside.svg)

- Punt B volledig buiten projectvlak in concave deel van polygon

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.3/failing/point_outside_in_concave_area.svg)

#### Lijngeometrie

- Lijn B volledig buiten projectvlak

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.3/failing/line_fully_outside.svg)

#### Vlakgeometrie

- Vlak B volledig buiten projectvlak 

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.3/failing/area_fully_outside.svg)

## R.4 - Lijn geometrie

### Positief

#### Lijngeometrie

- Lijn B met lijnsegmenten tussen 10cm en 50m is
- Lijn B met hoek van minder dan 45 graden tussen lijnsegmenten

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.4/passing/mskabel.svg)

#### Vlakgeometrie

- Vlak B met lijnsegmenten waarvan lengte tussen 10cm en 50m is

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.4/passing/msstation.svg)

### Negatief

#### Lijngeometrie

- Lijn B met lijnsegment korter dan 10cm

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.4/failing/mskabel_line_too_short.svg)

- Lijn B met lijnsegment langer dan 50m

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.4/failing/mskabel_line_too_long.svg)

- Lijn B met hoek van meer dan 45 graden tussen lijnsegmenten

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.4/failing/mskabel_angle_too_steep.svg)

#### Vlakgeometrie

- Lijn B met lijnsegment korter dan 10cm

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.4/failing/msstation_line_too_short.svg)

- Lijn B met lijnsegment langer dan 50m

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.4/failing/msstation_line_too_long.svg)

## R.5 - GisId en AssetId

### Positief

- Bestaand object met zowel `GisId` als `AssetId`
- Revisie object met zowel `GisId` als `AssetId`
- Nieuwe objecten zonder `GisId` en zonder `AssetId`
- Verwijderd object met zowel `GisId` als `AssetId`
- Bestaande AmantebuisInhoud met `AssetId` maar zonder `GisId`
- Revisie object met bewerking VERPLAATSEN zonder `AssetId` en `GisId`

### Negatief

#### Bestaand object

- Zonder `AssetId`
- Zonder `GisId`

#### Nieuw object

- Met `AssetId`
- Met `GisId`

#### Revisie object

- Zonder `AssetId`
- Zonder `GisId`

#### Verwijderd object

- Zonder `AssetId`
- Zonder `GisId`

## R.6 - Inmeetwijze en Nauwkeurigheid Assets Elec

### Positief

- MSkabel met `Nauwkeurigheid` en `Inmeetwijze`
- Amantelbuis met `Nauwkeurigheid` en `Inmeetwijze`

### Negatief

#### MSkabel

- Zonder `Inmeetwijze`
- Zonder `Nauwkeurigheid`

#### Amantelbuis

- Zonder `Inmeetwijze`
- Zonder `Nauwkeurigheid`

## R.7 - Subnettype gevuld voor LS en MS Kabel

### Positief

- MSkabel met `Subnettype`
- LSkabel met `Subnettype`
- LSmof met `Subnettype`

### Negatief

#### MSkabel

- Zonder `Subnettype`

#### LSkabel

- Zonder `Subnettype`

#### LSmof

- Zonder `Subnettype`

## R.8 - Verplichte kenmerken Kabels

### Positief

- LSkabel met `Uitvoering`, `Kabelopbouw`, `Fabrikant`, `Verbindingnummer`, `Spanningsniveau`, `FaseAanduiding`, `Aardingsysteem`, `Bovengronds` en `Functie`
- LSkabel met KEUZE ONTBREEKT LIJST voor `Uitvoering`, `OmschrijvingUitvoering`, `Kabelopbouw`, `Fabrikant`, `Verbindingnummer`, `Spanningsniveau`, `FaseAanduiding`, `Aardingsysteem`, `Bovengronds` en `Functie`
- MSkabel met `Uitvoering`, `Kabelopbouw`, `Fabrikant`, `Verbindingnummer`, `Spanningsniveau` en `FaseAanduiding`
- MSkabel met KEUZE ONTBREEKT LIJST voor `Uitvoering`, `OmschrijvingUitvoering`, `Kabelopbouw`, `Fabrikant`, `Verbindingnummer`, `Spanningsniveau` en `FaseAanduiding`
- HSkabel met `Uitvoering`, `Kabelopbouw`, `Fabrikant`, `Verbindingnummer`, `Spanningsniveau` en `FaseAanduiding`
- HSkabel met KEUZE ONTBREEKT LIJST voor `Uitvoering`, `OmschrijvingUitvoering`, `Kabelopbouw`, `Fabrikant`, `Verbindingnummer`, `Spanningsniveau` en `FaseAanduiding`

### Negatief

#### LSkabel

- Zonder `Uitvoering`
- Zonder `KabelOpbouw`
- Zonder `Fabrikant`
- Zonder `Verbindingnummer`
- Zonder `Spanningsniveau`
- Zonder `FaseAanduiding`
- Zonder `Aardingsysteem`
- Zonder `Bovengronds`
- Zonder `Functie`
- Met KEUZE ONTBREEKT IN LIJST voor `Uitvoering` maar zonder `OmschrijvingUitvoering`

#### MSkabel

- Zonder `Uitvoering`
- Zonder `KabelOpbouw`
- Zonder `Fabrikant`
- Zonder `Verbindingnummer`
- Zonder `Spanningsniveau`
- Zonder `FaseAanduiding`
- Met KEUZE ONTBREEKT IN LIJST voor `Uitvoering` maar zonder `OmschrijvingUitvoering`

#### HSkabel

- Zonder `Uitvoering`
- Zonder `KabelOpbouw`
- Zonder `Fabrikant`
- Zonder `Verbindingnummer`
- Zonder `Spanningsniveau`
- Zonder `FaseAanduiding`
- Met KEUZE ONTBREEKT IN LIJST voor `Uitvoering` maar zonder `OmschrijvingUitvoering`

## R.9 - Aanlegdatum gevuld

### Positief

- MSstation met `DatumAanleg` in het verleden
- MSkabel met `DatumAanleg` in het verleden
- MSmof met `DatumAanleg` in het verleden
- MSoverdrachtspunt met `DatumAanleg` in het verleden

### Negatief

#### MSstation

- Zonder `DatumAanleg`
- `DatumAanleg` in de toekomst

#### MSkabel

- Zonder `DatumAanleg`
- `DatumAanleg` in de toekomst

#### MSmof

- Zonder `DatumAanleg`
- `DatumAanleg` in de toekomst

#### MSoverdrachtspunt

- Zonder `DatumAanleg`
- `DatumAanleg` in de toekomst

## R.10 - Verplichte kenmerken moffen

### Positief

- LSmof met `Functie`, `Verbindingnummer` en `Bovengronds`
- MSmof met `Functie`, `Verbindingnummer`, `NaamMonteur` en `CrossBondingAanwezig`
- HSmof met `Functie`, `Verbindingnummer`, `NaamMonteur` en `CrossBondingAanwezig`

### Negatief

#### LSMof

- Zonder `Functie`
- Zonder `Verbindingnummer`
- Zonder `Bovengronds`

#### MSmof

- Zonder `Functie`
- Zonder `Verbindingnummer`
- Zonder `NaamMonteur`
- Zonder `CrossBondingAanwezig`

#### HSmof

- Zonder `Functie`
- Zonder `Verbindingnummer`
- Zonder `NaamMonteur`
- Zonder `CrossBondingAanwezig`

## R.11 - Verplichte kenmerken LSoverdrachtspunt

### Positief

- LSoverdrachtspunt met `EigenRichting`, `Functie`, `FaseAanduiding` en `Aardingsysteem`

### Negatief

#### LSoverdrachtspunt

- Zonder `EigenRichting`
- Zonder `Functie`
- Zonder `FaseAanduiding`
- Zonder `Aardingsysteem` 

## R.12 - Verplichte kenmerken OVLoverdrachtspunt

### Positief

- OVLoverdrachtspunt met `Aansluitset`, `Functie`, `Spanningsniveau`, `Aansluitwijze`, `Schakeling` en `Mastnummer`

### Negatief

#### OVLoverdrachtspunt

- Zonder `Aansluitset`
- Zonder `Functie`
- Zonder `Spanningsniveau`
- Zonder `Aansluitwijze`
- Zonder `Schakeling`
- Zonder `Mastnummer`

## R.13 - Verplichte kenmerken MSoverdrachtspunt

### Positief
- MSoverdrachtspunt met `Identificatie`

### Negatief

#### MSoverdrachtspunt

- Zonder `Identificatie`

## R.14 - Verplichte kenmerken Stations en Kasten

### Positief

- LSkast met Nummer en `Functie`
- MSstation met Nummer en `Functie`
- HSstation met Nummer en `Functie`

### Negatief

#### LSkast

- Zonder `Nummer`
- Zonder `Functie`

#### MSstation

- Zonder `Nummer`
- Zonder `Functie`

#### HSstation

- Zonder `Nummer`
- Zonder `Functie`

## R.15 - Verplichte kenmerken mantelbuis

### Positief

- Amantelbuis met `Materiaal`, `Diameter` en `Thema`

### Negatief

#### Amantelbuis

- Zonder `Materiaal`
- Zonder `Diameter`
- Zonder `Thema`

## R.20 - Topologie punt objecten Elec

### Positief
- MSmof C aan een uiteinde van MSkabel B
- MSmof D op een knik van MSkabel B
- MSmof E midden op een segment van MSkabel B

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.20/passing/msmof.svg)

- MSoverdrachtspunt C aan een uiteinde van MSkabel B
- MSoverdrachtspunt D op een knik van MSkabel B
- MSoverdrachtspunt E midden op een segment van MSkabel B

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.20/passing/msoverdrachtspunt.svg)

### Negatief

#### MSmof

- C niet verbonden aan een MSkabel

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.20/failing/msmof_totally_disconnected.svg)

- C ligt onder MSkabel B (andere z-coordinaat dan de kabel)

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.20/failing/msmof_height_disconnected.svg)

- C verbonden aan LSkabel B

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.20/failing/msmof_connected_to_lskabel.svg)

#### MSoverdrachtspunt

- C niet verbonden aan een MSkabel

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.20/failing/msoverdrachtspunt_totally_disconnected.svg)

- C ligt onder MSkabel B (andere z-coordinaat dan de kabel)

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.20/failing/msoverdrachtspunt_height_disconnected.svg)

- C verbonden aan LSkabel B

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.20/failing/msoverdrachtspunt_connected_to_lskabel.svg)

## R.21 - Geldig eindpunt kabel

### Positief
- MSkabel B met uiteinden verbonden met MSoverdrachtspunt D en MSmof E
- MSkabel C met uiteinden verbonden met MSmof E en MSstation F

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.21/passing/mskabel.svg)

- MSkabel B met onverbonden uiteinden maar met `Bedrijfstoestand` VERLATEN

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.21/passing/mskabel_disconnected_but_verlaten.svg)

- MSkabel B met onverbonden uiteinden maar liggend buiten projectvlak A

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.21/passing/mskabel_disconnected_but_outside_of_area.svg)

### Negatief

#### MSkabel

- B met onverbonden uiteinden

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.21/failing/mskabel_both_ends_disconnected.svg)

- B met 1 uiteinde verbonden met MSoverdrachtspunt C en 1 onverbonden uiteinde

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.21/failing/mskabel_one_end_disconnected.svg)

## R.22 - Kabels zelfde Netvlak

In deze situatie wordt voor alle voorbeelden uitgegaan van dezelfde tekening:

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.22/passing/mskabel.svg)

### Positief
- MSkabel B verbonden met MSkabel C via MSmof D

### Negatief

#### MSkabel

- B verbonden met LSkabel C via LSmof D
- B verbonden met HSkabel C via LSmof D

## R.23 - Verbonden kabels zelfde kenmerken

In deze situatie wordt voor alle voorbeelden uitgegaan van dezelfde tekening:

![image](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.23/passing/mskabel.svg)

### Positief

- MSkabel B verbonden met MSkabel C via MSmof D, beide kabels hebben een overeenkomende `Bedrijfstoestand`, `Spanningsniveau`, `Subnettype` en `Verbindingnummer`

### Negatief

#### MSkabel

- B verbonden met MSkabel C via MSmof D, maar `Bedrijfstoestand` komt niet overeen
- B verbonden met MSkabel C via MSmof D, maar `Spanningsniveau` komt niet overeen
- B verbonden met MSkabel C via MSmof D, maar `Subnettype` komt niet overeen
- B verbonden met MSkabel C via MSmof D, maar `Verbindingnummer` komt niet overeen

## R.24 - Fase MS Kabel

### Positief

- MSkabel met `FaseAanduiding` _3 FASEN_ waar de eerste 2 characters van `Uitvoering` _3x_ zijn
- MSkabel met `FaseAanduiding` _3 FASEN_ en `Uitvoering` _KEUZE ONTBREEKT IN LIJST_ waar de eerste 2 characters van `OmschrijvingUitvoering` _3x_ zijn
- MSkabel met `FaseAanduiding` _L1_ waar de eerste 2 characters van `Uitvoering` _1x_ zijn
- MSkabel met `FaseAanduiding` _L1_ en `Uitvoering` _KEUZE ONTBREEKT IN LIJST_ waar de eerste 2 characters van `OmschrijvingUitvoering` _1x_ zijn
- MSkabel met `FaseAanduiding` _L2_ waar de eerste 2 characters van `Uitvoering` _1x_ zijn
- MSkabel met `FaseAanduiding` _L2_ en `Uitvoering` _KEUZE ONTBREEKT IN LIJST_ waar de eerste 2 characters van `OmschrijvingUitvoering` _1x_ zijn
- MSkabel met `FaseAanduiding` _L3_ waar de eerste 2 characters van `Uitvoering` _1x_ zijn
- MSkabel met `FaseAanduiding` _L3_ en `Uitvoering` _KEUZE ONTBREEKT IN LIJST_ waar de eerste 2 characters van `OmschrijvingUitvoering` _1x_ zijn
- MSkabel met `FaseAanduiding` _N_ en `Uitvoering` _KEUZE ONTBREEKT IN LIJST_ en `OmschrijvingUitvoering` _Onbekend_

### Negatief

#### MSkabel

- Met `FaseAanduiding` _3 FASEN_ waar de eerste 2 characters van `Uitvoering` _1x_ zijn
- Met `FaseAanduiding` _3 FASEN_ en `Uitvoering` _KEUZE ONTBREEKT IN LIJST_ waar de eerste 2 characters van `OmschrijvingUitvoering` _1x_ zijn
- Met `FaseAanduiding` _L1_ waar de eerste 2 characters van `Uitvoering` _3x_ zijn
- Met `FaseAanduiding` _L1_ en `Uitvoering` _KEUZE ONTBREEKT IN LIJST_ waar de eerste 2 characters van `OmschrijvingUitvoering` _3x_ zijn
- Met `FaseAanduiding` _L2_ waar de eerste 2 characters van `Uitvoering` _3x_ zijn
- Met `FaseAanduiding` _L2_ en `Uitvoering` _KEUZE ONTBREEKT IN LIJST_ waar de eerste 2 characters van `OmschrijvingUitvoering` _3x_ zijn
- Met `FaseAanduiding` _L3_ waar de eerste 2 characters van `Uitvoering` _3x_ zijn
- Met `FaseAanduiding` _L3_ en `Uitvoering` _KEUZE ONTBREEKT IN LIJST_ waar de eerste 2 characters van `OmschrijvingUitvoering` _3x_ zijn

## R.25 - Verbonden kabels juiste fase

### Positief
- 1 kabel
  - Waar de test altijd slaagt, want hier wordt geen controle op uitgevoerd
- 2 kabels waarbij allebei de kabels dezelfde `FaseAanduiding` hebben
  - Dit wordt voor zowel `3 Fasen`, `L1`, `L2` en `L3` getest
- 3 kabels waarbij alle de kabels dezelfde `FaseAanduiding` hebben
  - Dit wordt voor zowel `3 Fasen`, `L1`, `L2` en `L3` getest
- 4 kabels waar 1 kabel `3 Fasen` als `FaseAanduiding` heeft en de andere hebben een `FaseAanduiding` `L1`, `L2` en `L3`
- 5 kabels
  - Waar de test altijd slaagt, want hier wordt geen controle op uitgevoerd

### Negatief
- 2 kabels waar 1 kabel de `FaseAanduiding` `N` heeft
- 2 kabels waar de twee kabels andere `FaseAanduiding` hebben
- 3 kabels waar 1 kabel de `FaseAanduiding` `N` heeft
- 3 kabels waar de drie kabels andere `FaseAanduiding` hebben
- 4 kabels waar 1 kabel de `FaseAanduiding` `N` heeft
- 4 kabels waar de combinatie `L1`, `L2` en `L3` niet volledig terug komen in de FaseAanduidingen

## R.26 - Aantal kabels en mof `functie`
De volgende situaties worden getest:

### Positief
- Een aftak mof waar 2 kabels aan zijn verbonden
  - 1 hiervan heeft status NIEUW en de andere heeft ``StatusS` BESTAAND
- Een aftak mof waar 3 kabels aan zijn verbonden
  - Hier hebben alle kabels de `Status` NIEUW
- Een eindmof met 1 verbonden kabel
- Een einddop met 1 verbonden kabel
- Een loodkop mof met 1 verbonden kabel
- Een Eind Geaard mof met 1 verbonden kabel
- Een verbindingsmof met 2 verbonden kabels
  - Hier hebben allebei kabels dezelfde `FaseAanduiding`
- Een verbindingsmof met 3 verbonden kabels
  - Hier hebben de kabels `FaseAanduiding` `L1`, `L2` of `L3`. Deze moeten alle 3 1x voorkomen
- Een Zegelwijzing mof met 2 verbonden kabels
  - Hier hebben allebei kabels dezelfde `FaseAanduiding`
- Een Zegelwijziging mof met 3 verbonden kabels
  - Hier hebben de kabels `FaseAanduiding` `L1`, `L2` of `L3`. Deze moeten alle 3 1x voorkomen
- Een mantelreparatie mof met 2 verbonden kabels
  - Hier hebben allebei kabels dezelfde `FaseAanduiding`
- Een mantelreparatie mof met 3 verbonden kabels
  - Hier hebben de kabels `FaseAanduiding` `L1`, `L2` of `L3`. Deze moeten alle 3 1x voorkomen

### Negatief
- Een aftakmof op 2 kabels
  - Deze hebben allebei de `Status` BESTAAND
- Een aftakmof op 3 kabels
  - Deze hebben alle 3 de `Status` NIEUW
- Een eindmof met 0 verbonden kabels
- Een loodkop mof met 2 verbonden kabels
- Een einddop met 0 verbonden kabels
- Een eind geaard mof met 0 verbonden kabels
- Een verbindingsmof met 2 verbonden kabels
  - Hier hebben de kabels een andere `FaseAanduiding`
- Een verbindingsmof met 3 verbonden kabels
  - Hier hebben de kabels `FaseAanduiding` `L1` en `L2`
- Een Zegelwijzing mof met 2 verbonden kabels
  - Hier hebben de kabels een andere `FaseAanduiding`
- Een Zegelwijziging mof met 3 verbonden kabels
  - Hier hebben de kabels `FaseAanduiding` `L1` en `L2`
- Een mantelreparatie mof met 2 verbonden kabels
  - Hier hebben de kabels een andere `FaseAanduiding`
- Een mantelreparatie mof met 3 verbonden kabels
  - Hier hebben de kabels `FaseAanduiding` `L1` en `L2`

## R.27 - Mantelbuis past in mantelbuis
De volgende situaties worden getest:

### Positief
- Een Amantelbuis met bijbehorende AmantelbuisInhoud waar de diameter groter is dan die van de inhoud

### Negatief
- Een Amantelbuis met bijbehorende AmantelbuisInhoud waar de diameter kleiner is dan die van de inhoud

## R.28 - Mantelbuis Inhoud aanwezig
De volgende situaties worden getest:

### Positief
- Een Amantelbuis met Status `IN BEDRIJF` met bijbehorende AmantelbuisInhoud
- Een Amantelbuis met Status `RESERVE` zonder bijbehorende AmantelbuisInhoud

### Negatief
- Een Amantelbuis met Status `IN BEDRIJF` zonder bijbehorende AmantelbuisInhoud
- Een Amantelbuis met Status `RESERVE` met bijbehorende AmantelbuisInhoud

## R.29 - Verplaatsing goed vastgelegd
De volgende situaties worden getest:

### Positief
- MSkabel met goed vastgelegde verplaatsing
- LSkabel met goed vastgelegde verplaatsing

### Negatief
- LSkabel met status `VERWIJDERD` waar alsnog een verplaatsing voor is gedocumenteerd
- LSkabel waar geen `GisId` match voor is om de verplaatsing mee te documenteren
- MSkabel met status `VERWIJDERD` waar alsnog een verplaatsing voor is gedocumenteerd
- MSkabel waar geen `GisId` match voor is om de verplaatsing mee te documenteren

## R.30 - Mantelbuis Inhoud referenties
De volgende situaties worden getest:

### Positief
- Een mantelbuis met correcte referenties naar de inhoud en de mantelbuisinhoud

### Negatief
- Een mantelbuisInhoud waar het inhoudID veld refereert naar de desbetreffende Mantelbuis
- Een mantelbuisInhoud waar de MantelbuisID niet naar een mantelbuis refereert
- Een mantelbuisInhoud waar het ObjectTypeInhoud niet matched met het InhoudID
  - Het ID verwijst naar een LSkabel, maar het object met het desbetreffende ID is een MSkabel