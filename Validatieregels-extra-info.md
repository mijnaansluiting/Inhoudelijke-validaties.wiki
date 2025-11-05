Hier volgen alle regels en de situaties die getest worden; waar nodig wordt ook een visualisatie van de data gegeven.
Positief betekend dat deze data volgens alle Schematron regels moet slagen. Negatief betekend dat het moet falen.

***

# R.1 - [Bestand bevat NLCS Objecten](https://keronic.github.io/nlcspp_inhoudelijke_validaties_temp/doc/NLCSValidatieRegels.html#R.1)
Er worden 2 bestanden getest:

## Positief
- Een bestand met 1 `AprojectReferentie` en 1 ander NLCS object

## Negatief
- Een bestand met alleen 1 `AprojectReferentie`
- Een bestand met alleen 1 NLCS object

# R.2 - Combinatie NLCS Status en Tekeningsoort
De volgende combinaties worden getest:

## Positief
### Bestaande situatie
- Object met status `BESTAAND`

### Deelrevisie
- Object met status `BESTAAND`
- Object met status `REVISIE`
- Object met status `VERWIJDERD`

### Definitief ontwerp
- Object met status `NIEUW`
- Object met status `BESTAAND`
- Object met status `REVISIE`
- Object met status `VERWIJDERD`

### Eindrevisie
- Object met status `BESTAAND`
- Object met status `REVISIE`
- Object met status `VERWIJDERD`

## Negatief
### Bestaande situatie
- Object met status `NIEUW`
- Object met status `REVISIE`
- Object met status `VERWIJDERD`

### Deelrevisie
- Object met status `ONBEKEND`

### Definitief ontwerp
- Object met status `ONBEKEND`

### Eindrevisie
- geen

# R.3 - Geometrie binnen Projectvlak
De volgende situaties worden getest bij het valideren van de verschillende geometrietypen binnen het projectvlak:

## Puntgeometrie
### Positief
- Punt volledig binnen projectvlak
- Punt exact op rand van projectvlak

### Negatief
- Punt volledig buiten projectvlak
- Punt volledig buiten projectvlak in concave deel van polygon

![image](https://github.com/user-attachments/assets/12d90a90-1411-4edb-a497-255b7be808dc)

## Lijngeometrie
### Positief
- Lijn volledig binnen projectvlak (in concave deel van polygon)
- Lijn met één punt volledig binnen en één punt volledig buiten projectvlak
- Lijn met punten volledig buiten maar ribbe binnen projectvlak
- Lijn met één punt buiten en één punt exact op rand projectvlak 
- Lijn met een ribbe exact op ribbe van projectvlak maar ook punten buiten projectvlak

### Negatief
- Lijn volledig buiten projectvlak

![image](https://github.com/user-attachments/assets/b53620bd-2136-4aa2-89a4-33eb23a1cb8b)

## Vlakgeometrie
### Positief
- Vlak volledig binnen projectvlak
- Vlak waarvan alle punten binnen het projectvlak liggen maar een ribbe buiten het projectvlak valt
- Vlak waarvan alle punten buiten het projectvlak liggen maar een ribbe binnen het projectvlak valt
- Vlak sluit projectvlak volledig in

### Negatief
- Vlak volledig buiten projectvlak 

![image](https://github.com/user-attachments/assets/176c8398-e885-4564-bcc8-0f780b5c90d4)

# R.4 - Lijn geometrie
De volgende situaties worden getest op lijnen en polygons

## Lijngeometrie
### Positief
* Lijnsegmenten tussen 10cm en 50m
* Hoeken tussen lijnsegmenten <45 graden
![image](https://github.com/mijnaansluiting/Inhoudelijke-validaties/blob/main/doc/screenshots/r4/r4_line_correct.png)

### Negatief
* Lijnsegmenten >50m
![image](https://github.com/mijnaansluiting/Inhoudelijke-validaties/blob/main/doc/screenshots/r4/r4_line_too_long.png)

* Lijnsegmenten < 10 cm
![image](https://github.com/mijnaansluiting/Inhoudelijke-validaties/blob/main/doc/screenshots/r4/r4_line_too_short.png)

* Hoeken tussen lijnsegmenten >45 graden
![image](https://github.com/mijnaansluiting/Inhoudelijke-validaties/blob/main/doc/screenshots/r4/r4_line_too_steep.png)

## Polygongeometrie
### Positief
* Lijnsegmenten tussen 10cm en 50m
![image](https://github.com/mijnaansluiting/Inhoudelijke-validaties/blob/main/doc/screenshots/r4/r4_polygon_correct.png)

### Negatief
* Lijnsegment >50m
![image](https://github.com/mijnaansluiting/Inhoudelijke-validaties/blob/main/doc/screenshots/r4/r4_polygon_line_too_long.png)

* Lijnsegment <10cm
![image](https://github.com/mijnaansluiting/Inhoudelijke-validaties/blob/main/doc/screenshots/r4/r4_polygon_line_too_short.png)

_Note: In deze foto zijn 4 punten aanwezig, door de korte afstand lijkt het op 3_

# R.5 - GisId en AssetId
De volgende situaties worden getest:
## Positief
- Bestaand object met zowel GisId als AssetId
- Revisie object met zowel GisId als AssetId
- Nieuwe objecten zonder GisId en zonder AssetId
- Verwijderd object met zowel GisId als AssetId

## Negatief
### Bestaand object
- Zowel geen GisId als AssetId
- Geen GisId; wel een AssetId
- Wel een GisId; geen AssetId

### Nieuw object
- Zowel een GisId als AssetId

### Revisie object
- Zowel geen GisId als AssetId

### Verwijderd object
- Zowel geen GisId als AssetId

# R.6 - Inmeetwijze en Nauwkeurigheid Assets Elec
De volgende situaties worden getest:
## Positief
- Alle objecten hebben Nauwkeurigheid en Inmeetwijze

## Negatief
- Geen Nauwkeurigheid; wel Inmeetwijze
- Wel Nauwkeurigheid; geen Inmeetwijze
- Zowel geen Nauwkeurigheid als Inmeetwijze

# R.7 - Subnettype gevuld voor LS en MS Kabel
De volgende situaties worden getest:

## Positief
- Object met Subnettype

## Negatief
- Object zonder Subnettype

# R.8 - Verplichte kenmerken Kabels
De volgende situaties worden getest:

## Positief
- LSkabel met alle attributen ingevuld
- MSkabel met alle attributen ingevuld
- HSkabel met alle attributen ingevuld

## Negatief
### LSkabel
- LSkabel zonder Aardingsysteem
- LSkabel zonder Bovengronds
- LSkabel zonder Fabrikant
- LSkabel zonder FaseAanduiding
- LSkabel zonder Functie
- LSkabel zonder KabelOpbouw
- LSkabel zonder met "KEUZE ONTBREEKT IN LIJST" voor Uitvoering waar het OmschrijvingUitvoering attribuut vervolgens niet is ingevuld
- LSkabel zonder Spanningsniveau
- LSkabel zonder Uitvoering
- LSkabel zonder Verbindingsnummer

### MSkabel
- MSkabel zonder Aardingsysteem
- MSkabel zonder Bovengronds
- MSkabel zonder Fabrikant
- MSkabel zonder FaseAanduiding
- MSkabel zonder Functie
- MSkabel zonder KabelOpbouw
- MSkabel zonder met "KEUZE ONTBREEKT IN LIJST" voor Uitvoering waar het OmschrijvingUitvoering attribuut vervolgens niet is ingevuld
- MSkabel zonder Spanningsniveau
- MSkabel zonder Uitvoering
- MSkabel zonder Verbindingsnummer

### HSkabel
- HSkabel zonder Aardingsysteem
- HSkabel zonder Bovengronds
- HSkabel zonder Fabrikant
- HSkabel zonder FaseAanduiding
- HSkabel zonder Functie
- HSkabel zonder KabelOpbouw
- HSkabel zonder met "KEUZE ONTBREEKT IN LIJST" voor Uitvoering waar het OmschrijvingUitvoering attribuut vervolgens niet is ingevuld
- HSkabel zonder Spanningsniveau
- HSkabel zonder Uitvoering
- HSkabel zonder Verbindingsnummer

# R.9 - Aanlegdatum gevuld
De volgende situaties worden getest:

## Positief
- Objecten met een ingevulde DatumAanleg waar de datum in de toekomst ligt

## Negatief
### MSkabel
- MSkabel zonder DatumAanleg
- MSkabel met een DatumAanleg in het verleden

### MSmof
- MSmof zonder DatumAanleg
- MSmof met een DatumAanleg in het verleden

### MSoverdrachtspunt
- MSoverdrachtspunt zonder DatumAanleg
- MSoverdrachtspunt met een DatumAanleg in het verleden

### MSstation
- MSstation zonder DatumAanleg
- MSstation met een DatumAanleg in het verleden

# R.10 - Verplichte kenmerken moffen
De volgende situaties worden getest:

## Positief
- LSmof met alle verplichte velden ingevuld
- MSmof met alle verplichte velden ingevuld
- HSmof met alle verplichte velden ingevuld

## Negatief
### LSMof
- LSmof zonder Functie
- LSmof zonder Bovengronds
- LSmof zonder Verbindingnummer

### MSmof
- MSMof zonder CrossBondingAanwezig
- MSmof zonder Functie
- MSmof zonder NaamMonteur
- MSmof zonder Verbindingnummer

### HSmof
- HSMof zonder CrossBondingAanwezig
- HSmof zonder Functie
- HSmof zonder NaamMonteur
- HSmof zonder Verbindingnummer

# R.11 - Verplichte kenmerken LSoverdrachtspunt
De volgende situaties worden getest:

## Positief
- LSoverdrachtspunt met alle verplichte velden ingevuld

## Negatief
- LSoverdrachtspunt zonder EigenRichting
- LSoverdrachtspunt zonder Functie
- LSoverdrachtspunt zonder FaseAanduiding
- LSoverdrachtspunt zonder Aardingsysteem 

# R.12 - Verplichte kenmerken OVLoverdrachtspunt
De volgende situaties worden getest:

## Positief
- OVLoverdrachtspunt met alle verplichte waarden ingevuld

## Negatief
- OVLoverdrachtspunt zonder Aansluitset
- OVLoverdrachtspunt zonder Mastnummer

# R.13 - Verplichte kenmerken MSoverdrachtspunt
De volgende situaties worden getest:

## Positief
- MSoverdrachtspunt met alle verplichte waarden ingevuld

## Negatief
-MSoverdrachtspunt zonder Identificatie

# R.14 - Verplichte kenmerken Stations en Kasten
De volgende situaties worden getest:

## Positief
- LSkast met alle verplichte waarden ingevuld
- MSstation met alle verplichte waarden ingevuld
- HSstation met alle verplichte waarden ingevuld

## Negatief
### LSkast
- LSkast zonder Nummer
- LSkast zonder Functie

### MSstation
- MSstation zonder Nummer
- MSstation zonder Functie

### HSstation
- HSstation zonder Nummer
- HSstation zonder Functie

# R.15 - Verplichte kenmerken mantelbuis
De volgende situaties worden getest:

## Positief
- Amantelbuis met alle verplichte waarden ingevuld

## Negatief
- Amantelbuis zonder Materiaal
- Amantelbuis zonder Diameter
- Amantelbuis zonder Thema

# R.20 - Topologie punt objecten Elec
De volgende situaties worden getest:

## Positief
- MSmof correct verbonden met kabel
- MSoverdrachtspunt verbonden met kabel
![image](https://github.com/user-attachments/assets/29b0654e-029c-417b-b15a-6ac76529bd90)


## Negatief
- MSmof totaal niet verbonden met kabel
- MSmof ligt onder de kabel (andere z-coordinaat dan de kabel)
![image](https://github.com/user-attachments/assets/ed595568-3717-48a6-aadc-06d0c7011828)

# R.21 - Geldig eindpunt kabel
De volgende situaties worden getest:

## Positief
- Kabels verbonden aan zowel een correcte mof als correct station
- Kabels niet verbonden maar met status verlaten
![image](https://github.com/user-attachments/assets/4263b0c4-7e4d-4193-b976-f2b99ca0a061)

## Negatief
- Kabels niet verbonden aan geldige objecten
![image](https://github.com/user-attachments/assets/cd592764-1b1c-4f13-8dfa-a915f67dcea4)
- Kabel aan 1 eind niet verbonden
![image](https://github.com/user-attachments/assets/7347d8df-61ba-4042-8e2d-d742ee980aa7)

# R.22 - Kabels zelfde Netvlak
De volgende situaties worden getest:

## Positief
- MSkabel verbonden aan een andere MSkabel
![image](https://github.com/user-attachments/assets/cd06b43f-e6b7-4c35-8f47-77a2108b9340)

## Negatief
- MSKabel verbonden aan een LSkabel
- MSKabel verbonden aan een HSkabel
![image](https://github.com/user-attachments/assets/7f8b381d-071e-459e-b0f7-59ef079f2454z)

# R.23 - Verbonden kabels zelfde kenmerken
De volgende situaties worden getest:

## Positief
- 2 MSkabels aan elkaar verbonden met dezelfde kenmerken

## Negatief
- 2 MSkabels aan elkaar verbonden waar de Bedrijfstoestand niet met elkaar overeenkomen
- 2 MSkabels aan elkaar verbonden waar het Spanningsniveau niet met elkaar overeenkomen
- 2 MSkabels aan elkaar verbonden waar het Subnettype niet met elkaar overeenkomen
- 2 MSkabels aan elkaar verbonden waar het Verbindingnummer niet met elkaar overeenkomen

# R.24 - Fase MS Kabel
De volgende situaties worden getest

## Positief
### 3 Fasen
- MSkabel met een FaseAanduiding waar de eerste 2 characters `3x` zijn

### L1
- MSkabel met een FaseAanduiding waar de eerste 2 characters `1x` zijn

### L2
- MSkabel met een FaseAanduiding waar de eerste 2 characters `1x` zijn

### L3
- MSkabel met een FaseAanduiding waar de eerste 2 characters `1x` zijn

### N
- MSkabel met een FaseAanduiding waar de eerste 2 characters `1x` zijn
- MSkabel met een FaseAanduiding waar de eerste 2 characters `3x` zijn

## Negatief
### 3 Fasen
- MSkabel met een FaseAanduiding waar de eerste 2 characters `1x` zijn

### L1
- MSkabel met een FaseAanduiding waar de eerste 2 characters `3x` zijn

### L2
- MSkabel met een FaseAanduiding waar de eerste 2 characters `3x` zijn

### L3
- MSkabel met een FaseAanduiding waar de eerste 2 characters `3x` zijn

# R.25 - Verbonden kabels juiste fase
De volgende situaties worden getest:

## Positief
- 1 kabel
  - Waar de test altijd slaagt, want hier wordt geen controle op uitgevoerd
- 2 kabels waarbij allebei de kabels dezelfde FaseAanduiding hebben
  - Dit wordt voor zowel `3 Fasen`, `L1`, `L2` en `L3` getest
- 3 kabels waarbij alle de kabels dezelfde FaseAanduiding hebben
  - Dit wordt voor zowel `3 Fasen`, `L1`, `L2` en `L3` getest
- 4 kabels waar 1 kabel `3 Fasen` als FaseAanduiding heeft en de andere hebben een FaseAanduiding `L1`, `L2` en `L3`
- 5 kabels
  - Waar de test altijd slaagt, want hier wordt geen controle op uitgevoerd

## Negatief
- 2 kabels waar 1 kabel de FaseAanduiding `N` heeft
- 2 kabels waar de twee kabels andere FaseAanduiding hebben
- 3 kabels waar 1 kabel de FaseAanduiding `N` heeft
- 3 kabels waar de drie kabels andere FaseAanduiding hebben
- 4 kabels waar 1 kabel de FaseAanduiding `N` heeft
- 4 kabels waar de combinatie `L1`, `L2` en `L3` niet volledig terug komen in de FaseAanduidingen

# R.26 - Aantal kabels en mof functie
De volgende situaties worden getest:

## Positief
- Een aftak mof waar 2 kabels aan zijn verbonden
  - 1 hiervan heeft status `NIEUW` en de andere heeft status `BESTAAND`
- Een aftak mof waar 3 kabels aan zijn verbonden
  - Hier hebben alle kabels de status `NIEUW`
- Een eindmof met 1 verbonden kabel
- Een einddop met 1 verbonden kabel
- Een loodkop mof met 1 verbonden kabel
- Een Eind Geaard mof met 1 verbonden kabel
- Een verbindingsmof met 2 verbonden kabels
  - Hier hebben allebei kabels dezelfde FaseAanduiding
- Een verbindingsmof met 3 verbonden kabels
  - Hier hebben de kabels FaseAanduiding `L1`, `L2` of `L3`. Deze moeten alle 3 1x voorkomen
- Een Zegelwijzing mof met 2 verbonden kabels
  - Hier hebben allebei kabels dezelfde FaseAanduiding
- Een Zegelwijziging mof met 3 verbonden kabels
  - Hier hebben de kabels FaseAanduiding `L1`, `L2` of `L3`. Deze moeten alle 3 1x voorkomen
- Een mantelreparatie mof met 2 verbonden kabels
  - Hier hebben allebei kabels dezelfde FaseAanduiding
- Een mantelreparatie mof met 3 verbonden kabels
  - Hier hebben de kabels FaseAanduiding `L1`, `L2` of `L3`. Deze moeten alle 3 1x voorkomen

## Negatief
- Een aftakmof op 2 kabels
  - Deze hebben allebei de status `BESTAAND`
- Een aftakmof op 3 kabels
  - Deze hebben alle 3 de status `NIEUW`
- Een eindmof met 0 verbonden kabels
- Een loodkop mof met 2 verbonden kabels
- Een einddop met 0 verbonden kabels
- Een eind geaard mof met 0 verbonden kabels
- Een verbindingsmof met 2 verbonden kabels
  - Hier hebben de kabels een andere FaseAanduiding
- Een verbindingsmof met 3 verbonden kabels
  - Hier hebben de kabels FaseAanduiding `L1` en `L2`
- Een Zegelwijzing mof met 2 verbonden kabels
  - Hier hebben de kabels een andere FaseAanduiding
- Een Zegelwijziging mof met 3 verbonden kabels
  - Hier hebben de kabels FaseAanduiding `L1` en `L2`
- Een mantelreparatie mof met 2 verbonden kabels
  - Hier hebben de kabels een andere FaseAanduiding
- Een mantelreparatie mof met 3 verbonden kabels
  - Hier hebben de kabels FaseAanduiding `L1` en `L2`

# R.27 - Mantelbuis past in mantelbuis
De volgende situaties worden getest:

## Positief
- Een Amantelbuis met bijbehorende AmantelbuisInhoud waar de diameter groter is dan die van de inhoud

## Negatief
- Een Amantelbuis met bijbehorende AmantelbuisInhoud waar de diameter kleiner is dan die van de inhoud

# R.28 - Mantelbuis Inhoud aanwezig
De volgende situaties worden getest:

## Positief
- Een Amantelbuis met Status `IN BEDRIJF` met bijbehorende AmantelbuisInhoud
- Een Amantelbuis met Status `RESERVE` zonder bijbehorende AmantelbuisInhoud

## Negatief
- Een Amantelbuis met Status `IN BEDRIJF` zonder bijbehorende AmantelbuisInhoud
- Een Amantelbuis met Status `RESERVE` met bijbehorende AmantelbuisInhoud

# R.29 - Verplaatsing goed vastgelegd
De volgende situaties worden getest:

## Positief
- MSkabel met goed vastgelegde verplaatsing
- LSkabel met goed vastgelegde verplaatsing

## Negatief
- LSkabel met status `VERWIJDERD` waar alsnog een verplaatsing voor is gedocumenteerd
- LSkabel waar geen GisId match voor is om de verplaatsing mee te documenteren
- MSkabel met status `VERWIJDERD` waar alsnog een verplaatsing voor is gedocumenteerd
- MSkabel waar geen GisId match voor is om de verplaatsing mee te documenteren

# R.30 - Mantelbuis Inhoud referenties
De volgende situaties worden getest:

## Positief
- Een mantelbuis met correcte referenties naar de inhoud en de mantelbuisinhoud

## Negatief
- Een mantelbuisInhoud waar het inhoudID veld refereert naar de desbetreffende Mantelbuis
- Een mantelbuisInhoud waar de MantelbuisID niet naar een mantelbuis refereert
- Een mantelbuisInhoud waar het ObjectTypeInhoud niet matched met het InhoudID
  - Het ID verwijst naar een LSkabel, maar het object met het desbetreffende ID is een MSkabel