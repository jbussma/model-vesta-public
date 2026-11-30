# Codereview Vesta MAIS – Actualisatie Startanalyse aardgasvrije buurten 2026 (ASA2026)

Onderzochte code: [pbl-nl/model-vesta-public](https://github.com/pbl-nl/model-vesta-public/tree/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d), branch `ActualisatieStartanalyse2026`, commit `0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d`.  
Datum: 24 november 2026 · Auteur: Jeroen Bussmann – Regionale Expertgroep Duurzaam Energiesysteem (REDE)

## Inleiding

Dit document bevat de bevindingen van een onafhankelijke codebeoordeling van Vesta MAIS, zoals gebruikt voor de *Actualisatie Startanalyse aardgasvrije buurten 2026* (ASA2026). De beoordeling bevat 2 grote issues (categorie A) en 8 kleinere issues (categorie B). Omdat het tabblad *Issues* op de GitHub-repository van het PBL is uitgeschakeld, zijn de bevindingen hier openbaar vastgelegd.

De review is uitgevoerd door de Regionale Expertgroep Duurzaam Energiesysteem (REDE), een onafhankelijke expertgroep van bewoners in de regio Holland Rijnland. De aanleiding voor deze review was een sterk afwijkende uitkomst voor buurten met een bestaand stadswarmtenet in Leiden en Leiderdorp. Daarna is de volledige broncode nagelopen.

## Samenvatting

Twee issues (`A1` en `A2`) hebben landelijk en lokaal de grootste impact op de uitkomsten en de voorkeursstrategie per buurt. Deze zitten al sinds de eerste versie van de Startanalyse (2020) in het model. Gemeenten hebben die cijfers gebruikt voor hun plannen voor de warmtetransitie en vaak ook voor hun Transitievisie Warmte.

Samen zorgen deze issues ervoor dat het model voor naar schatting ongeveer 1 miljoen woningen een andere warmtetechniek aanwijst als optie met de laagste nationale kosten. De verschuiving gaat vooral van warmtepompen 'S1' en stadswarmte 'S2' naar strategie lage-temperatuur warmtenetten 'S3'. Dat vraagt om een herbeoordeling van de keuzes die gemeenten en andere beleidsmakers op basis van deze gegevens hebben gemaakt, en om een heranalyse van rapporten die op de Startanalyse voortbouwen.

1. **Isolatiekosten worden niet gecorrigeerd voor woningen op een bestaand warmtenet (`A1`)**  
   Bij vrijwel alle kostenposten voor nieuwe maatregelen vermenigvuldigt het model met `R_AardG` (`1 - R_StadV`), het aandeel woningen dat nog op aardgas zit. Bij de isolatiekosten (`K08`, `K19`, `K21`) ontbreekt die factor. In buurten met een bestaand net worden daardoor isolatiekosten gerekend voor álle woningen, inclusief woningen die al op het warmtenet zitten. Het gaat om 937 buurten ($\ge 50$ woningen) met in totaal 1,17 miljoen woningen, waarvan 0,43 miljoen al aangesloten. Een eerste schatting op basis van de gepubliceerde resultaten laat zien dat na correctie in circa 190 buurten (75.000 woningen) de goedkoopste strategie verschuift, meestal van stadswarmte (`S2`) naar `S3` of `S1`. Daarnaast verschuift vaak de 'robuustheid' van buurten die voor stadswarmte zijn aangemerkt.

2. **De comfortwinst door koudelevering wordt bij WKO als kostenpost opgeteld (`A2`)**

   In kostenpost `K13` staat een plusteken voor `Om_ge_comfort`. In de Startanalyse 2019 stond hier nog een minteken. Sinds een aanpassing in februari 2020 staat er een plus.

   Over hoe deze post behandeld moet worden, zijn twee lezingen mogelijk:

   Het Functioneel Ontwerp boekt de post als baat voor de gebouwgebruiker. Dan hoort er een minteken te staan. In dat geval moet de comfortwinst wel worden meegenomen bij alle technieken die koude kunnen leveren, dus ook bij de strategie met individuele warmtepomp (`S1`).
Het informatieblad Koudevraag in de gebouwde omgeving (PBL, maart 2025) stelt dat koudelevering buiten de nationale kosten valt. Dan hoort `Om_ge_comfort` helemaal niet in `K13`.

   In geen van beide lezingen is het plusteken juist.

   Het effect is groot. WKO-varianten met koeling worden € 110–225 per aangesloten woning per jaar te duur gerekend. Dat is terug te zien in de gepubliceerde resultaten: `K13` stijgt met € 38–61 per GJ koude, en niet bij varianten zonder koude.

   Een eerste schatting op basis van de gepubliceerde resultaten laat zien dat na het weglaten van de term in circa 1.300 buurten de goedkoopste strategie verandert. Ongeveer 680.000 woningen wisselen daardoor van techniek, vooral naar WKO (`S3`): circa 370.000 woningen van de warmtepomp (`S1`) en circa 230.000 van een warmtenet (`S2`). Daarmee heeft dit punt van alle bevindingen landelijk de grootste impact.

Daarnaast zijn er kleinere issues vastgesteld (`B1`–`B8`), waaronder een onbeschreven opslag op alle elektriciteit per buurt via het landelijke warmtepompaandeel (`B2`), koudeverkoop in de selectie voor WKO-netten (`B3`), een dubbele correctie bij klimaatneutraal gas (`B4`), kopieerfouten in beheer en onderhoud van collectieve warmtepompen (`B5`), een verkeerde factor in gevoeligheidsanalyse `G05` (`B6`), een eenhedenfout in de pompenergie van industriële restwarmte (`B7`) en in de laatste versies het niet meenemen van kosten voor de meterkast bij warmtepompen (`B8`).

De issues werken niet allemaal dezelfde kant op. `A1` benadeelt strategieën met een grote isolatiestap (`S1`, `S3`) in buurten met een bestaand warmtenet. `A2` en `B5` maken WKO/warmtenetten te duur (`B7` maakt industriële restwarmte iets te goedkoop). `A2` en `B2` maken warmtepompstrategieën respectievelijk te goedkoop en te duur.

## Wat is bekeken

* **Code en invoerbestanden:** Repository [pbl-nl/model-vesta-public](https://github.com/pbl-nl/model-vesta-public/tree/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d), branch `ActualisatieStartanalyse2026`, commit `0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d` (kentallen, installaties, energieprijzen en bronnen).
* **Gepubliceerde buurtresultaten:** Eerder gedownloade gemeentebestanden, waarin variant `S3g` nog als `s3g_D_WKO15_15` staat (van vóór de aanpassing van `S3g` in ASA2026).
* **Documentatie:**
  * *Concept verdiepend rapport Startanalyse 2025* (PBL, 27 februari 2025)
  * *Advies van CE Delft over de validatiesessies* (maart 2025)
  * *Informatieblad Koudevraag in de gebouwde omgeving* (PBL, maart 2025, publicatie 5840)
  * *Achtergrondrapport Startanalyse 2020* (PBL, 15 april 2022, publicatie 4917)
  * *Functioneel Ontwerp Vesta MAIS 3.0 / 5.0* (PBL)
  * *Definitief Achtergrondrapport ASA2026* (PBL, 7 oktober 2026)

De ruimtelijke brondata (BAG-koppeling, energielabels, CBS-verbruik, bestaande netten en de bronnenlijst) zitten niet in de openbare repository en zijn dus niet gecontroleerd.

---

## A. Belangrijke issues

### A1. Isolatiekosten niet gecorrigeerd voor woningen op een bestaand warmtenet

**Locatie:** `model/stam/CalculationSchemes/LeidraadResultaten/PlanregioResults.dms` — [R_AardG (r. 15–16)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/LeidraadResultaten/PlanregioResults.dms#L15-L16), [K08 (r. 1107–1115)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/LeidraadResultaten/PlanregioResults.dms#L1107-L1115), [K19 (r. 1238)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/LeidraadResultaten/PlanregioResults.dms#L1238) en [K21 (r. 1264)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/LeidraadResultaten/PlanregioResults.dms#L1264).

`R_AardG = 1 - R_StadV` geeft het aandeel van de buurt aan dat nog op aardgas zit. Het model vermenigvuldigt vrijwel alle kosten van nieuwe maatregelen met `R_AardG`, maar bij `K08` ontbreekt die factor:

```dms
K08_Gebouw_schil := Maatschappelijk/gebouwen/Kmi_GebouwVerbetering - Origkosten/table/K08_Gebouw_schil
```

Direct daaronder staat `K09` ([r. 1117–1131](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/LeidraadResultaten/PlanregioResults.dms#L1117-L1131)), waar `R_AardG` wél voor elke term staat (`Kmi_30`, `_20`, `_15`, LTAS, proceskosten en inpandige kosten). Ook `K04`, `K05`, `K07` en `K15` bevatten deze factor.

Hierdoor worden in buurten met een bestaand warmtenet isolatiekosten gerekend voor álle woningen, ook voor woningen die al op het warmtenet zitten. De energiekosten worden wel gecorrigeerd, de isolatiekosten niet. Strategieën met veel isolatie (label B: `S1`, `S3`) vallen daardoor relatief duurder uit dan strategieën met weinig isolatie (label D).

**Oplossing:** Vermenigvuldig `K08`, `K19` en `K21` met `R_AardG`, analoog aan `K09`.

### A2. Koudelevering in WKO-varianten als kosten geteld in plaats van als baat

**Locatie:** [PlanregioResults.dms (K13, r. 1176)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/LeidraadResultaten/PlanregioResults.dms#L1176), met opbouw in [WKOWoningData.dms (r. 186–199)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AanbodOpties/WKOWoningData.dms#L186-L199) en [WKOUtilData.dms (r. 175–184)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AanbodOpties/WKOUtilData.dms#L175-L184).

Kostenpost `K13` (inkoop elektriciteit) bevat deze regel met een plusteken:

```dms
+ R_AardG * StateNaAllocatie/totaal/jaarlijks/ge/Om_ge_comfort //jaarlijkse comfortwinst nieuwe warmtenetten
```

`Om_ge_comfort` is in de code gedefinieerd als *"jaarlijkse maatschappelijke opbrengsten in de vorm van comfort door koudelevering"* (geleverde koude $\times$ eindgebruikersprijs elektriciteit gedeeld door 1,00 voor woningen en 1,56 voor utiliteit). Een maatschappelijke opbrengst wordt hier dus bij een kostenpost opgeteld. In de Startanalyse 2019 stond nog een minteken; sinds februari 2020 is dit per abuis aangepast en staat er een plus.

Een regressieanalyse over 1.695 gepubliceerde buurten ($\ge 50$ woningen, geen bestaand net, $< 3\%$ utiliteit) bevestigt dit. Bij alle WKO-varianten met koude stijgt K13 met € 38–61 per GJ koude. Bij varianten zonder koude (s3a, s3e) is er geen verband. WKO-varianten met koeling worden hierdoor € 110–225 per aangesloten woning per jaar te duur gerekend. Bovendien stelt het informatieblad Koudevraag in de gebouwde omgeving (PBL, maart 2025, publicatie 5840) dat koudelevering buiten de nationale kosten valt.

**Oplossing:** Verwijder de term uit `K13` in lijn met het informatieblad, of neem haar met een minteken op als comfortbaat (mits koeling bij andere strategieën, zoals lucht-water- (S1a) en bodem-waterwarmtepompen (S1b), op gelijke wijze wordt gewaardeerd).

---

## B. Kleinere issues

   **B1. Terugvaloptie `LokalePraktijkFactor` pakt het eerste woningtype in de buurt**  
   *Locatie:* [BebouwingsComponentT.dms (r. 262–270)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/TussenResultaten/BebouwingsComponentT.dms#L262-L270).  
   De terugvaloptie zoekt achtereenvolgens op `buurt+woningtype`, buurt, wijk en gemeente, maar het invoerbestand bevat alleen regels per `buurt+woningtype`. Een `rjoin` op buurtcode pakt daardoor de factor van het eerste woningtype in die buurt in plaats van een buurtgemiddelde. Een ontbrekend woningtype krijgt zo de factor van een ander type.
   *Oplossing:* gebruik als terugval een gewogen gemiddelde over de woningtypen in de buurt, of neem in het invoerbestand ook regels per buurt, wijk en gemeente op.

   **B2. Onverklaarde opslag op alle elektriciteit per buurt via landelijk aandeel (`Kj_OpslagWP`)**  
   *Locatie:* [PlanregioResults.dms (r. 1008–1018 en r. 1180)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/LeidraadResultaten/PlanregioResults.dms#L1008-L1018).  
   Via `Kj_OpslagWP` komt op *al* het elektriciteitsgebruik in de buurt — dus ook op het gewone huishoudelijke verbruik — een opslag van € 0,005 per kWh maal het landelijke aandeel aansluitingen met een warmtepomp in die specifieke run (`AandeelWP_NL`), opgeteld bij `K13`. Doordat wordt vermenigvuldigd met het landelijke warmtepompaandeel in de gekozen run, krijgt een run met veel warmtepompen (`S1`) een hogere opslag dan een run zonder (`S2`), wat `S1` ca. € 15–20 per woning per jaar duurder maakt. De post wordt niet genoemd in het achtergrondrapport (mogelijk is het een ongedocumenteerde correctie voor hogere stroomprijzen in de winter).
   *Oplossing:* documenteer de opslag en de onderbouwing. Als het om hogere winterprijzen voor warmtepompen gaat: reken de opslag per buurt over het extra stroomverbruik van warmtepompen, in plaats van over al het stroomverbruik met het landelijke aandeel.

   **B3. Koude telt inconsistent mee bij WKO: in de selectie als opbrengst, in de nationale kosten als kosten (alle WKO-varianten; `S3c`/`S3h` zonder koude)**  
   *Locatie:* [WKO.dms (r. 30)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AanbodOpties/WKO.dms#L30), [WKOWoningData.dms (r. 31–33, 185–199)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AanbodOpties/WKOWoningData.dms#L185-L199), [WKOData.dms (r. 133–150)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AanbodOpties/WKOData.dms#L133-L150), [WKOIter.dms (r. 82, 170)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AanbodOpties/WKOIter.dms#L82) en [20250501_NMDA_Prijzen.csv](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/data/Kentallen/20250501_NMDA_Prijzen.csv).  
   Bij alle WKO-varianten (`S3b`, `S3c`, `S3d`, `S3g`, `S3h`) staat `KoudeBeschikbaar := true`. Bij de selectie van gebouwen voor het WKO-cluster telt koude dan mee als opbrengst voor het warmtebedrijf, via twee posten in de contributiemarge:
   - het maximale vastrecht voor koude van de ACM (`Oj_VastrechtK`, € 234 per jaar, Euro2023 excl. btw);
   - een opbrengst per GJ geleverde koude tegen de volle kleinverbruiksprijs voor elektriciteit (`Oj_Koude`, circa € 61–64 per GJ in 2030).
   Dat kan een bewuste keuze zijn: de opbrengst als benadering van de maatschappelijke waarde van koeling. Maar de behandeling is op drie punten niet consistent:
   - **In de nationale kosten telt dezelfde koude als kosten** (`A2`), in plaats van als baat. De koude helpt dus om een WKO-net te laten ontstaan, en maakt het daarna in de vergelijking tussen strategieën duurder.
   - **De waarde telt dubbel.** Het vastrecht en de prijs per GJ zijn twee betalingen voor dezelfde dienst. Onder de huidige regels is voor systemen waarbij koude nodig is voor de warmtelevering alleen een vast jaarbedrag toegestaan, zonder variabel tarief per GJ (ACM, *Tarievenbesluit warmteleveranciers 2020*, §7.5).
   - **Bij `S3c` en `S3h` is koeling volgens Tabel 1 van het informatieblad *Koudevraag* niet mogelijk.** Toch krijgen deze varianten koudeopbrengsten en 20% extra investering in het secundaire net (`1.2 * secundairnet/Ki_wd`).
   Ook de hoogte van de waardering is een vraag. Tot 2020 werd koude gewaardeerd tegen de vermeden kosten van een airco: de elektriciteitsprijs gedeeld door het rendement van de airco. Sinds 23 januari 2020 is dat de volle elektriciteitsprijs (commit `ac53b9e`). Het koude-vastrecht kwam op 8 januari 2020 in het model (commit `e0b03bb`). Het plusteken in `K13` volgde op 6 februari 2020 (commit `8e1012d`).

   *Gevolg:* bij WKO-varianten valt de aansluitmarge waarschijnlijk te hoog uit. Dat beïnvloedt de omvang en samenstelling van de WKO-clusters, en daarmee de nationale kosten. Hoe groot dat effect is, is uit de gepubliceerde resultaten niet af te leiden. Een vergelijking met de varianten zonder koude (`S3a`, `S3e`, `S3f`) helpt niet, omdat die door hun bron (afstand en capaciteit) op een andere manier worden begrensd. Een run waarin bij WKO de koude uit de selectie wordt gehaald, kan het laten zien.

   *Oplossing:* kies één waardering voor koude en gebruik die overal hetzelfde:
   - in de selectie één keer: óf het vastrecht koude, óf een prijs per GJ, niet beide;
   - in de nationale kosten als baat (minteken in `K13`), en dan ook bij andere technieken die kunnen koelen, zoals de lucht-waterwarmtepomp. Of, in lijn met het informatieblad *Koudevraag*, nergens: niet in de selectie en niet in de nationale kosten;
   - zet `KoudeBeschikbaar` op `false` bij `S3c` en `S3h`.

   **B4. Dubbele correctie in de berekening van de waarde van klimaatneutraal gas**  
   *Locatie:* [Combineer.dms (r. 821–829)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/CombineerRuns/Combineer.dms#L821-L829) en [PlanregioResults.dms (VraagKG, r. 46–53)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/LeidraadResultaten/PlanregioResults.dms#L46-L53).  
   In `Besparing := (1d - checks/R_StadV) * (BesteGasloosVariantH16 - BesteKGvariantH16)` zijn `H16` (op `A1` na) en de noemer `VraagKG` al met `R_AardG` gecorrigeerd. De teller krijgt die factor dus dubbel, waardoor de waarde van klimaatneutraal gas in buurten met een bestaand warmtenet te laag uitvalt, en deze buurten soms onterecht geen klimaatneutraal gas toegeweze krijgen (in ASA2026 alleen gebruikt in de gevoeligheidsanalyses van 0,5 en 1 bcm).
   *Oplossing:* laat de factor (1d - checks/R_StadV) in Besparing weg.

   **B5. Kopieerfouten in beheer en onderhoud van de collectieve warmtepomp (`S3`)**  
   *Locatie:* [WKOData.dms (r. 84, 118–129)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AanbodOpties/WKOData.dms#L118-L129); gelijk in [LtData.dms (r. 100–107)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AanbodOpties/LtData.dms#L100-L107) en [TEOData.dms (r. 145–154)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AanbodOpties/TEOData.dms#L145-L154).  
   In `Kj_wd_adm` staat `Kj_wd_oh_ewp` (onderhoud, 3,5%) in plaats van `Kj_wd_adm_ewp` (administratie, 2,5%). Bovendien bevat `Ki_wd` de warmtepomp al (`Ki_wd_gebouw + Ki_wd_eWP`), waardoor ook 1% leidingonderhoud over de warmtepomp wordt gerekend. De varianten `s3c`, `s3d`, `s3f` en `s3h` zijn daardoor 1 procentpunt per jaar (en mogelijk 2 procentpunt per jaar) van de warmtepompinvestering ($\times$ `Leercurves/OenM`) te duur.
   *Oplossing:* gebruik Kj_wd_adm_ewp in Kj_wd_adm, en reken het leidingonderhoud over Ki_wd_gebouw in plaats van Ki_wd. Doe dat in alle drie de bestanden.

   **B6. Verkeerde factor bij label D in de gevoeligheidsanalyse `G05`**  
   *Locatie:* [GebouwOptieT.dms (r. 165–171)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/TussenResultaten/GebouwOptieT.dms#L165-L171).  
   Zowel bij doellabel B (r. 167) als bij doellabel D (r. 169) gebruikt de code `GA05_factor_B`. Bij doellabel D moet dat `GA05_factor_D` zijn. De warmtevraag voor D-varianten in gevoeligheidsanalyse `G05` is daardoor circa 25–30% te laag (`G05` te gunstig); op de hoofduitkomsten heeft dit geen effect.
   *Oplossing:* gebruik GA05_factor_D bij doellabel D. 
   
   **B7. Eenhedenfout in elektrische pompenergie voor industriële restwarmte**   
   *Locatie:* [WarmteBronnen.dms (container Industrie, r. 192–200)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/Kengetallen/WarmteBronnen.dms#L192-L200).  
   De code rekent met `0.0000025 [GJ / GJ]`, terwijl in de originele bron, het *Functioneel Ontwerp Vesta MAIS 3.0* wordt uitgegaan van 2,5 kWh pompenergie per GJ warmte (2,5*0,0036 = 0,009 GJ). De rekenwaarde in de code is daarmee een factor 3.600 te laag, waardoor de variabele pompenergiekosten van restwarmte vrijwel op nul uitkomen (maakt restwarmte enkele tienden van een euro per GJ te goedkoop).
   *Oplossing:* vervang 0.0000025 door 0.009 [GJ / GJ]. 

   **B8. Kosten voor de meterkast worden wel berekend, maar komen niet door in de resultaten**    
   *Locatie:* [GebouwOptieT.dms (r. 121–124 en 146–147)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/TussenResultaten/GebouwOptieT.dms#L121-L147), [AllocatieResultatenComponent.dms (r. 116–122)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AllocatieResultatenComponent.dms#L116-L122) en [PlanregioResults.dms (K09, r. 1117–1131)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/LeidraadResultaten/PlanregioResults.dms#L1117-L1131).
   Volgens het concept-rapport (§4.12.3, Tabel 42) en het Achtergrondrapport ASA2026 (Tabel 54, p. 111) maken de kosten voor het aanpassen van de meterkast onderdeel uit van de strategieën. In de code wordt `Ki_Meterkast` (€ 1.200 / € 850 met warmtepomp, € 400 / € 300 zonder) echter alleen opgeteld in `Ki_totaal` en `Ki30_totaal`. Die twee grootheden worden sinds januari 2020 (commit `37c7e3b`) nergens meer uitgelezen. De uiteindelijke resultaten nemen wel `Ki30_LO`, `Ki20_LO`, `Ki15_LO`, `Ki_GV`, `Ki_LTAS` en `Ki_pm` over, maar niet `Ki_Meterkast`. 
   *Oplossing:* Neem Ki_Meterkast mee in Ki30_LO, of als aparte post in de allocatie en K09, zoals bij Ki_pm.
   
## Bronvermelding

Bij hergebruik of verwerking in modelupdates en rapportages graag verwijzen naar:  
Jeroen Bussmann / Regionale Expertgroep Duurzaam Energiesysteem (REDE) (2026). *Codebeoordeling Vesta MAIS – Actualisatie Startanalyse aardgasvrije buurten 2026 (commit `0f7a3e4`)*. Eerste versie: 24 november 2026.

## AI Disclosure
Claude Opus 5.5 is gebruikt voor dit repository:  voor de analyse van de code, impact assessment en de eerste versie van de beschrijving. Wij hebben het onderzoek aangestuurd, de issues geselecteerd die daadwerkelijk impact maakten en de beschrijving geredigeerd.
