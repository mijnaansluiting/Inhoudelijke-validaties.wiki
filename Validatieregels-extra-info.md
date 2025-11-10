# Validatieregels Extra Info

Hieronder volgt een overzicht van alle validatieregels met een omschrijving voor hoe deze momenteel getest worden.
Per regel bestaan positieve en negatieve situaties (wanneer de validatie respectievelijk moet slagen en falen), welke met bulletpoints worden aangegeven. 

Waar nodig wordt ook een visualisatie van de data weergegeven. Deze afbeeldingen zijn direct uit de huidige testdata gegenereerd.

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

![](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.3/passing/passing.svg)

### Negatief

#### Puntgeometrie

- Punt B volledig buiten projectvlak

![](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.3/failing/point_outside.svg)

- Punt B volledig buiten projectvlak in concave deel van polygon

![](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.3/failing/point_outside_in_concave_area.svg)

#### Lijngeometrie

- Lijn B volledig buiten projectvlak

![](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.3/failing/line_fully_outside.svg)

#### Vlakgeometrie

- Vlak B volledig buiten projectvlak 

![](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.3/failing/area_fully_outside.svg)

## R.4 - Lijn geometrie

### Positief

#### Lijngeometrie

- Lijn B met lijnsegmenten tussen 10cm en 50m is
- Lijn B met hoek van minder dan 45 graden tussen lijnsegmenten

![](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.4/passing/mskabel.svg)

#### Vlakgeometrie

- Vlak B met lijnsegmenten waarvan lengte tussen 10cm en 50m is

![](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.4/passing/msstation.svg)

### Negatief

#### Lijngeometrie

- Lijn B met lijnsegment korter dan 10cm

![](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.4/failing/mskabel_line_too_short.svg)

- Lijn B met lijnsegment langer dan 50m

![](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.4/failing/mskabel_line_too_long.svg)

- Lijn B met hoek van meer dan 45 graden tussen lijnsegmenten

![](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.4/failing/mskabel_angle_too_steep.svg)

#### Vlakgeometrie

- Lijn B met lijnsegment korter dan 10cm

![](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.4/failing/msstation_line_too_short.svg)

- Lijn B met lijnsegment langer dan 50m

![](https://raw.githubusercontent.com/mijnaansluiting/Inhoudelijke-validaties/refs/heads/main/assets/R.4/failing/msstation_line_too_long.svg)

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
De volgende situaties worden getest:

### Positief
- MSmof correct verbonden met kabel
- MSoverdrachtspunt verbonden met kabel
![image](https://github.com/user-attachments/assets/29b0654e-029c-417b-b15a-6ac76529bd90)


### Negatief
- MSmof totaal niet verbonden met kabel
- MSmof ligt onder de kabel (andere z-coordinaat dan de kabel)
![image](https://github.com/user-attachments/assets/ed595568-3717-48a6-aadc-06d0c7011828)

## R.21 - Geldig eindpunt kabel
De volgende situaties worden getest:

### Positief
- Kabels verbonden aan zowel een correcte mof als correct station
- Kabels niet verbonden maar met status verlaten
![image](https://github.com/user-attachments/assets/4263b0c4-7e4d-4193-b976-f2b99ca0a061)

### Negatief
- Kabels niet verbonden aan geldige objecten
![image](https://github.com/user-attachments/assets/cd592764-1b1c-4f13-8dfa-a915f67dcea4)
- Kabel aan 1 eind niet verbonden
![image](https://github.com/user-attachments/assets/7347d8df-61ba-4042-8e2d-d742ee980aa7)

## R.22 - Kabels zelfde Netvlak
De volgende situaties worden getest:

### Positief
- MSkabel verbonden aan een andere MSkabel
![image](https://github.com/user-attachments/assets/cd06b43f-e6b7-4c35-8f47-77a2108b9340)

### Negatief
- MSKabel verbonden aan een LSkabel
- MSKabel verbonden aan een HSkabel
![image](https://github.com/user-attachments/assets/7f8b381d-071e-459e-b0f7-59ef079f2454z)

## R.23 - Verbonden kabels zelfde kenmerken
De volgende situaties worden getest:

### Positief
- 2 MSkabels aan elkaar verbonden met dezelfde kenmerken

### Negatief
- 2 MSkabels aan elkaar verbonden waar de Bedrijfstoestand niet met elkaar overeenkomen
- 2 MSkabels aan elkaar verbonden waar het `Spanningsniveau` niet met elkaar overeenkomen
- 2 MSkabels aan elkaar verbonden waar het `Subnettype` niet met elkaar overeenkomen
- 2 MSkabels aan elkaar verbonden waar het `Verbindingnummer` niet met elkaar overeenkomen

## R.24 - Fase MS Kabel
De volgende situaties worden getest

### Positief
### 3 Fasen
- MSkabel met een `FaseAanduiding` waar de eerste 2 characters `3x` zijn

### L1
- MSkabel met een `FaseAanduiding` waar de eerste 2 characters `1x` zijn

### L2
- MSkabel met een `FaseAanduiding` waar de eerste 2 characters `1x` zijn

### L3
- MSkabel met een `FaseAanduiding` waar de eerste 2 characters `1x` zijn

### N
- MSkabel met een `FaseAanduiding` waar de eerste 2 characters `1x` zijn
- MSkabel met een `FaseAanduiding` waar de eerste 2 characters `3x` zijn

### Negatief
### 3 Fasen
- MSkabel met een `FaseAanduiding` waar de eerste 2 characters `1x` zijn

### L1
- MSkabel met een `FaseAanduiding` waar de eerste 2 characters `3x` zijn

### L2
- MSkabel met een `FaseAanduiding` waar de eerste 2 characters `3x` zijn

### L3
- MSkabel met een `FaseAanduiding` waar de eerste 2 characters `3x` zijn

## R.25 - Verbonden kabels juiste fase
De volgende situaties worden getest:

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