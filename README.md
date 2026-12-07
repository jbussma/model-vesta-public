# Codereview Vesta MAIS – Actualisatie Startanalyse aardgasvrije buurten 2026 (ASA2026)

Onderzochte code: [pbl-nl/model-vesta-public](https://github.com/pbl-nl/model-vesta-public/tree/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d), branch `ActualisatieStartanalyse2026`, commit `0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d`.  
Eerste versie: 24 november 2026 · Bijgewerkt: december 2026 · Auteur: Jeroen Bussmann – Regionale Expertgroep Duurzaam Energiesysteem (REDE)

> Status (december 2026)
> De onderstaande aandachtspunten zijn met het PBL gedeeld. We zijn met elkaar in gesprek. In afwachting daarvan zijn de eerdere, voorlopige schattingen van de effecten op de uitkomsten van deze pagina gehaald, zodat het PBL eerst de gelegenheid krijgt de punten te duiden.
> Deze pagina beschrijft waar de code volgens ons afwijkt van de beschrijving in de rapportages, of van wat wij zouden verwachten. Het doel is bij te dragen aan een Startanalyse die gemeenten en andere gebruikers van de Startanalyse zo goed mogelijk ondersteunt bij hun keuzes.

## Inleiding

Dit document bevat bevindingen bij het lezen van de code van Vesta MAIS, zoals gebruikt voor de *Actualisatie Startanalyse aardgasvrije buurten 2026* (ASA2026). Er zijn twee hoofdpunten (categorie A) en tien kleinere punten (categorie B). Omdat het tabblad *Issues* op de GitHub-repository van het PBL is uitgeschakeld, zijn de bevindingen hier vastgelegd.

De Regionale Expertgroep Duurzaam Energiesysteem (REDE) is een groep bewoners in de regio Holland Rijnland die meekijkt met het energiebeleid. Aanleiding was een opvallende uitkomst voor buurten met een bestaand stadswarmtenet in Leiden en Leiderdorp. Daarna is de rest van de code nagelopen.

## Samenvatting

1. **Isolatiekosten bij woningen op een bestaand warmtenet (`A1`)**  
   Volgens het Achtergrondrapport ASA2026 (§4.1) en de Gebruikershandleiding (§4.4) worden in buurten met een bestaand warmtenet alle kosten verminderd met het aandeel woningen op dat net. In de code gebeurt dat voor bijna alle kostenposten, maar niet voor de isolatiekosten (`K08`, `K19`, `K21`). Dat kan een bewuste modelkeuze zijn, maar dan wijkt de beschrijving af van de berekening.

2. **Koude in de WKO-varianten (`A2`)**  
   Volgens het informatieblad *Koudevraag in de gebouwde omgeving* (PBL, 2025) vallen de kosten voor koudelevering buiten de vergelijking. In de code wordt in de WKO-varianten in `K13` een post voor koude opgeteld, die in de code "comfortwinst" heet. Dat gebeurt ook bij `S3c` en `S3h`, die volgens het informatieblad niet kunnen koelen.

Daarnaast zijn er kleinere punten (`B1`–`B10`): een onbeschreven opslag op elektriciteit (`B2`), koude in de selectie voor WKO-netten (`B3`), de correctie bij klimaatneutraal gas (`B4`), beheer en onderhoud van collectieve warmtepompen (`B5`), een factor in gevoeligheidsanalyse `G05` (`B6`), de pompenergie van industriële restwarmte (`B7`), de kosten voor de meterkast (`B8`), de NMDA-tarieven, waarvan de inflatiecorrectie wel is ingelezen maar niet gebruikt (`B9`), en de percentages voor de bron bij de clustering van WKO-netten (`B10`). 

De punten werken niet allemaal dezelfde kant op. Sommige maken warmtepompen relatief duurder, andere warmtenetten. Wat het gezamenlijke effect op de uitkomsten is, kan het PBL het best met een modelrun vaststellen.

## Wat is bekeken

* **Code en invoerbestanden:** repository [pbl-nl/model-vesta-public](https://github.com/pbl-nl/model-vesta-public/tree/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d), branch `ActualisatieStartanalyse2026`, commit `0f7a3e4` (kentallen, installaties, energieprijzen en bronnen).
* **Gepubliceerde buurtresultaten:** de gemeentepakketten van de ASA2026.
* **Documentatie:**
  * *Achtergrondrapport ASA2026* (PBL, oktober 2026)
  * *Gebruikershandleiding Startanalyse 2025* (PBL, maart 2025)
  * *Informatieblad Koudevraag in de gebouwde omgeving* (PBL, maart 2025, publicatie 5840)
  * *Advies van CE Delft over de validatiesessies* (maart 2025)
  * *Achtergrondrapport Startanalyse 2020* (PBL, april 2022, publicatie 4917)
  * *Functioneel Ontwerp Vesta MAIS 3.0 / 5.0* (PBL)

Niet bekeken zijn de ruimtelijke brondata (BAG-koppeling, energielabels, CBS-verbruik, bestaande netten, bronnenlijst), want die zitten niet in de openbare repository. Volgens het PBL worden er ook nabewerkingen buiten het model gedaan. Die zijn in de code niet te zien.

---

## A. Hoofdpunten

### A1. Isolatiekosten bij woningen op een bestaand warmtenet

**Locatie:** `model/stam/CalculationSchemes/LeidraadResultaten/PlanregioResults.dms` — [R_AardG (r. 15–16)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/LeidraadResultaten/PlanregioResults.dms#L15-L16), [K08 (r. 1107–1115)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/LeidraadResultaten/PlanregioResults.dms#L1107-L1115), [K19 (r. 1238)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/LeidraadResultaten/PlanregioResults.dms#L1238) en [K21 (r. 1264)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/LeidraadResultaten/PlanregioResults.dms#L1264).

**Beschrijving.** Het Achtergrondrapport ASA2026 (§4.1, p. 46–47) en de Gebruikershandleiding (§4.4, p. 34–35) beschrijven dat een buurt met een bestaand warmtenet eerst wordt doorgerekend alsof er geen net is. Daarna worden alle kosten verminderd met het aandeel woningen op het bestaande net. Voor die woningen wordt in S1 de warmte ingevuld zoals bij S2.

**Berekening.** `R_AardG = 1 - R_StadV` is het aandeel van de buurt dat nog op aardgas zit. De code vermenigvuldigt `K04`, `K05`, `K07`, `K09` en `K15` met `R_AardG`, en rekent bij een bestaand net geen transportleidingen (`K06`). Bij `K08` ontbreekt de factor:

```dms
K08_Gebouw_schil := Maatschappelijk/gebouwen/Kmi_GebouwVerbetering - Origkosten/table/K08_Gebouw_schil
```

Daardoor worden in alle varianten met label B ook de woningen op het bestaande net naar label B geïsoleerd. Het model rekent voor die woningen wel een iets lagere warmte-inkoop (`K11`), maar geen warmtepomp en geen lage-temperatuurafgifte. In de Gebruikershandleiding staat bij H01 dat de warmtevraag door isolatie ook bij bestaande warmtenetten daalt. Dat de isolatiekosten niet met het correctiepercentage worden verminderd, staat nergens beschreven.

**Gevolg voor de vergelijking.** S2 en S3 hebben naast label B ook varianten met label D, S1 niet. In een buurt met een bestaand warmtenet is S1 daardoor in feite een warmtepomp voor de woningen op aardgas, plus S2 met label B voor de woningen op het net. Wie S1 vergelijkt met een variant met label D, vergelijkt dus ook twee verschillende keuzes voor de isolatie van de woningen op het net.

**Mogelijke oplossingen.**
1. Het model aanpassen aan de beschrijving: `K08`, `K19` en `K21` vermenigvuldigen met `R_AardG`, zoals bij `K09` (voorgesteld in [PR #2](https://github.com/pbl-nl/model-vesta-public/pull/2)).
2. De beschrijving aanpassen aan het model, als het een bewuste keuze is. Dan is het voor gemeenten en andere gebruikers van de Startanalyse goed te weten dat het verschil tussen S1 en de varianten met label D in deze buurten voor een groot deel bestaat uit de isolatie tot label B van woningen die al op het bestaande net zijn aangesloten.

### A2. Koude in de WKO-varianten

**Locatie:** [PlanregioResults.dms (K13, r. 1176)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/LeidraadResultaten/PlanregioResults.dms#L1176), met opbouw in [WKOWoningData.dms (r. 186–199)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AanbodOpties/WKOWoningData.dms#L186-L199) en [WKOUtilData.dms (r. 175–184)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AanbodOpties/WKOUtilData.dms#L175-L184).

**Beschrijving.** Volgens het informatieblad *Koudevraag* (p. 6 en p. 9) worden de kosten voor koudelevering niet berekend en vallen ze buiten de vergelijking. Het Achtergrondrapport ASA2026 (§5.7.7) zegt dat de koudevraag niet integraal in de nationale kosten wordt meegenomen. Volgens Tabel 1 van het informatieblad kunnen `S3c`, `S3f` en `S3h` niet koelen.

**Berekening.** In de WKO-varianten (`S3b`, `S3c`, `S3d`, `S3g`, `S3h`) staat `KoudeBeschikbaar := true`. Het werkelijke elektriciteitsverbruik voor koeling wordt dan meegerekend: de collectieve warmtepomp (SPF 30), pompenergie en leidingverlies. Dat kan een keuze zijn, omdat koeling bijdraagt aan de regeneratie van de bron. Daarnaast bevat `K13` deze regel:

```dms
+ R_AardG * StateNaAllocatie/totaal/jaarlijks/ge/Om_ge_comfort //jaarlijkse comfortwinst nieuwe warmtenetten
```

`Om_ge_comfort` is in de code omschreven als *"jaarlijkse maatschappelijke opbrengsten in de vorm van comfort door koudelevering"*: de geleverde koude maal de eindgebruikersprijs voor elektriciteit. Die post wordt bij de kosten opgeteld. Hij staat los van het werkelijke elektriciteitsverbruik voor koeling, en ook los van de regeneratie, die als vaste opslag van 25% op de WKO-investering wordt gerekend. Tot februari 2020 stond hier een minteken.

De post is ook terug te zien in de gepubliceerde buurtresultaten: in de WKO-varianten neemt `K13` toe met de koudevraag, in de varianten zonder koude niet.

Welke varianten de post krijgen, sluit niet aan op Tabel 1: `S3c` en `S3h` krijgen hem wel, terwijl ze niet kunnen koelen. `S1`, `S3a` en `S3e` krijgen hem niet, terwijl ze wel kunnen koelen. Het informatieblad (p. 9) stelt juist voor om, als koude wordt meegewogen, de kosten van een airco op te tellen bij strategieën die níét kunnen koelen.

**Mogelijke oplossingen.**
1. De term uit `K13` halen, in lijn met het informatieblad, en `KoudeBeschikbaar` alleen gebruiken voor varianten die volgens Tabel 1 kunnen koelen (voorgesteld in [PR #2](https://github.com/pbl-nl/model-vesta-public/pull/2)).
2. Comfortwinst van koude als baat opnemen (minteken), en dan op dezelfde manier bij alle technieken die kunnen koelen, ook bij lucht-water- en bodemwarmtepompen (`S1a`, `S1b`).

---

## B. Kleinere punten

**B1. Terugvaloptie `LokalePraktijkFactor` pakt het eerste woningtype in de buurt**  
*Locatie:* [BebouwingsComponentT.dms (r. 262–270)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/TussenResultaten/BebouwingsComponentT.dms#L262-L270).  
De terugvaloptie zoekt achtereenvolgens op buurt+woningtype, buurt, wijk en gemeente. Het invoerbestand bevat echter alleen regels per buurt+woningtype. Een `rjoin` op buurtcode pakt daardoor de factor van het eerste woningtype in die buurt in plaats van een buurtgemiddelde.  
*Mogelijke oplossing:* gebruik als terugval een gewogen gemiddelde over de woningtypen in de buurt, of neem in het invoerbestand ook regels per buurt, wijk en gemeente op.

**B2. Onbeschreven opslag op elektriciteit via het landelijke warmtepompaandeel (`Kj_OpslagWP`)**  
*Locatie:* [PlanregioResults.dms (r. 1008–1018 en r. 1180)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/LeidraadResultaten/PlanregioResults.dms#L1008-L1018).  
Via `Kj_OpslagWP` komt op al het elektriciteitsgebruik in de buurt, ook het gewone huishoudelijke verbruik, een opslag van € 0,005 per kWh maal het landelijke aandeel warmtepompen in de betreffende run (`AandeelWP_NL`). Een run met veel warmtepompen (`S1`) krijgt zo een hogere opslag dan een run zonder (`S2`). De post wordt niet genoemd in het Achtergrondrapport. Mogelijk gaat het om hogere stroomprijzen in de winter, veroorzaakt door een hoger aandeel warmtepompen - dit vraagt dan wel om een onderbouwing - zeker omdat het alleen berekend wordt over het aandeel individuele warmtepompen, niet het aandeel collectieve warmtepompen en ook niet het stroomverbruik door bronnen en pompen van warmtenetten. Het kan ook een correctie zijn voor een gemiddeld hogere stroomprijs in de winter. In dat geval zou de opslag alleen over het extra verbruik door de warmtepomp berekend moeten worden, maar evenzo ook voor collectieve warmtepompen, pompenergie bij warmtebronnen en eventueel ook bronkosten (bij geothermie/TEO etc.). 
*Mogelijke oplossing:* beschrijf de opslag en de onderbouwing. Gaat het om hogere winterprijzen voor warmtepompen, reken de opslag dan per buurt over het extra stroomverbruik van warmtepompen. Gaat het om hogere winterprijzen door warmtepompen, behandel dan ook collectieve warmtepompen en bronnen op dezelfde manier.

**B3. Koude in de selectie voor WKO-clusters**  
*Locatie:* [WKO.dms (r. 30)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AanbodOpties/WKO.dms#L30), [WKOData.dms (r. 133–150)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AanbodOpties/WKOData.dms#L133-L150), [WKOIter.dms (r. 82, 170)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AanbodOpties/WKOIter.dms#L82) en de tarieven in [Basis.dms (r. 414–431)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/Runs/DefaultSettings/Basis.dms#L414-L431) (zie `B9`).  
Bij de selectie van gebouwen voor een WKO-cluster telt koude mee als opbrengst, via het vastrecht voor koude (`Oj_VastrechtK`) en een prijs per GJ koude (`Oj_Koude`). Dat koeling de bereidheid om aan te sluiten vergroot, is goed voor te stellen. `KoudeBeschikbaar` staat echter vast op `true` voor de hele WKO-module, en geldt daardoor voor alle WKO-varianten (`S3b`, `S3c`, `S3d`, `S3g`, `S3h`). Ook `S3c` en `S3h` krijgen zo koudeopbrengsten en 20% extra investering in het wijknet (`1.2 * secundairnet/Ki_wd`), terwijl ze volgens Tabel 1 van het informatieblad niet kunnen koelen. Het Functioneel Ontwerp Vesta MAIS 5.0 (2021, §7.2.2.5, p. 118) beschrijft de opslag van 20% voor gebiedsopties waar ook koude geleverd wordt, omdat delen van het tracé dan dubbel worden uitgevoerd om warmte en koude tegelijk te vervoeren. In het Achtergrondrapport ASA2026 staat de opslag niet. Bij een bronnet op 15 °C (`S3b`, `S3g`) kan via dezelfde leidingen worden gekoeld, zodat die onderbouwing daar niet goed past. Daarnaast tellen het vastrecht en de prijs per GJ allebei mee; onder het ACM-*Tarievenbesluit warmteleveranciers 2020* (§7.5) is voor koude alleen een vast jaarbedrag toegestaan.  
*Mogelijke oplossing:* maak `KoudeBeschikbaar` afhankelijk van de variant, zodat alleen de varianten die volgens Tabel 1 kunnen koelen koude krijgen, en pas `HeeftKoude` in `Classifications.dms` daarop aan.

**B4. Correctie bij de waarde van klimaatneutraal gas**  
*Locatie:* [Combineer.dms (r. 821–829)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/CombineerRuns/Combineer.dms#L821-L829).  
In `Besparing := (1d - checks/R_StadV) * (BesteGasloosVariantH16 - BesteKGvariantH16)` wordt het hele verschil in `H16` vermenigvuldigd met het aandeel woningen op aardgas (Achtergrondrapport §6.1.2). Daarmee wordt het isolatiedeel van het verschil (`A1`) wel gecorrigeerd. De andere kostenposten waren al met `R_AardG` gecorrigeerd, en worden zo dubbel gecorrigeerd. Dit raakt alleen de gevoeligheidsanalyses met klimaatneutraal gas.  
*Mogelijke oplossing:* bij aanpassing van `A1` kan de factor vervallen. Anders de correctie alleen op het isolatiedeel toepassen.

**B5. Beheer en onderhoud van de collectieve warmtepomp (`S3`)**  
*Locatie:* [WKOData.dms (r. 80–84, 118–129)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AanbodOpties/WKOData.dms#L118-L129); gelijk in [LtData.dms (r. 72–76, 100–107)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AanbodOpties/LtData.dms#L100-L107) en [TEOData.dms (r. 108–112, 145–154)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AanbodOpties/TEOData.dms#L145-L154). Ter vergelijking `S2`: [RestWarmteIteratie.dms (r. 56–61)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AanbodOpties/RestWarmteIteratie.dms#L56-L61) en [KostenBatenSchema.dms (r. 106–107)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/KostenBatenSchema.dms#L106-L107).  
In `Kj_wd_adm` staat `Kj_wd_oh_ewp` (onderhoud, 3,5%) als extra term. Hierdoor wordt het onderhoud van de collectieve warmtepomp dubbel meegerekend. De administratiekosten van de warmtepomp (`Kj_wd_adm_ewp`, 2,5%) worden wel berekend (r. 125), maar nergens gebruikt. Dit lijkt een kopieerfout.

Daarnaast bestaat `Ki_wd_eWP` (r. 80) uit de collectieve warmtepomp en het warmteoverdrachtstation (`Ki_eWP_coll + Ki_WOS`) en maakt het deel uit van `Ki_wd` (r. 84). Daardoor loopt het onderhoudspercentage voor wijkdistributie (`R_wd_onderhoud`, 1%) ook over beide, en krijgt het warmteoverdrachtstation de percentages van de warmtepomp in plaats van zijn eigen onderhoudspercentage (`R_WOS_onderhoud`, 3%).

Bij `S2` worden de percentages per onderdeel toegepast: onderhoud en administratie over de opwekking (`R_ow_onderhoud` 5%, `R_ow_admin` 2,5%), 3% onderhoud over de warmteoverdrachtstations en 1% onderhoud zonder administratie over de leidingen. In `S3` vervult de collectieve warmtepomp de rol van de opwekking.

| Per jaar, % van de investering | Kentallen (`S2`-methode) | Code (`S3`) |
|---|---|---|
| Leidingen (wijkdistributie) | 1% | 1% |
| Collectieve warmtepomp / opwekking | 3,5% + 2,5% = 6% | 1% + 3,5% + 3,5% = 8% |
| Warmteoverdrachtstation | 3% | 1% + 3,5% + 3,5% = 8% |

*Mogelijke oplossing:* splits `Ki_wd_eWP` in de warmtepomp (`P_sec_hulp * Ki_eWP_coll`) en het warmteoverdrachtstation (`P_sec_hulp * Ki_WOS`) en reken, net als bij `S2`, per onderdeel:
* `Kj_wd_oh` = `R_wd_onderhoud` × `Ki_wd_gebouw` + `R_wpColl_onderhoud` × warmtepomp + `R_WOS_onderhoud` × warmteoverdrachtstation;
* `Kj_wd_adm` = `R_wd_admin` × `Ki_wd_gebouw` + `R_wpColl_admin` × warmtepomp.

Dit in alle drie de bestanden.

**B6. Factor in gevoeligheidsanalyse `G05`**  
*Locatie:* [GebouwOptieT.dms (r. 23–28 en 165–171)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/TussenResultaten/GebouwOptieT.dms#L165-L171), [ModelObjectKentallenImport.dms (r. 53–54)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/ModelObjectKentallenImport.dms#L53-L54) en [GebouwOptie.csv (r. 31–32)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/installaties/GebouwOptie.csv#L31-L32).  
In `G05` wordt de warmtevraag voor ruimteverwarming van bestaande woningen vermenigvuldigd met een factor als het doellabel van de gebouwoptie B of D is. Daarbij spelen drie dingen:
1. Zowel bij doellabel B (r. 167) als bij doellabel D (r. 169) gebruikt de code `GA05_factor_B`. `GA05_factor_D` wordt ingelezen, maar niet gebruikt.
2. De gebiedsopties `Gebied_zK` en `Gebied_mK` hebben altijd doellabel D, ook in de B-varianten. Omdat een doellabel een minimum is (`min_elem`, r. 23–28), blijft een woning die in R2 naar B is gegaan op label B als zij in R3 aansluit. Zij valt in `G05` toch in de tak voor doellabel D. Dat geldt voor de aangesloten woningen in `S2a`, `S2b` en `S3a`–`S3e`.
3. Een woning die al op of boven het doellabel zat, krijgt de factor ook, zonder dat zij wordt geïsoleerd.

Alleen `GA05_factor_D` gebruiken bij doellabel D, zoals voorgesteld in [PR #2](https://github.com/pbl-nl/model-vesta-public/pull/2), lost punt 1 op. Maar daardoor krijgen de aangesloten woningen in de B-varianten (punt 2) de factor voor D, terwijl zij op label B zitten. Dit raakt alleen een gevoeligheidsanalyse.  
*Mogelijke oplossing:* bepaal de factor op het werkelijke label na de sprong (`SchilLabel_rel`) in plaats van op het doellabel van de optie, en pas hem alleen toe op woningen die ten opzichte van het startjaar zijn geïsoleerd.

**B7. Eenheid van de pompenergie bij industriële restwarmte**  
*Locatie:* [WarmteBronnen.dms (container Industrie, r. 195–200)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/Kengetallen/WarmteBronnen.dms#L195-L200).  
De code rekent met `0.0000025 [GJ / GJ]`, ofwel 2,5 **kJ** pompenergie per GJ warmte. Het *Functioneel Ontwerp Vesta MAIS 3.0* gaat uit van 2,5 **kWh** pompenergie per GJ warmte, oftewel 0,009 GJ/GJ.  
*Mogelijke oplossing:* vervang `0.0000025` door `0.009 [GJ / GJ]` (voorgesteld in [PR #2](https://github.com/pbl-nl/model-vesta-public/pull/2)).

**B8. Kosten voor de meterkast**  
*Locatie:* [GebouwOptieT.dms (r. 121–124 en 146–147)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/TussenResultaten/GebouwOptieT.dms#L121-L147), [AllocatieResultatenComponent.dms (r. 116–122)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AllocatieResultatenComponent.dms#L116-L122) en [PlanregioResults.dms (K09, r. 1117–1131)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/LeidraadResultaten/PlanregioResults.dms#L1117-L1131).  
Volgens het Achtergrondrapport ASA2026 (Tabel 54, p. 111) zijn de kosten voor het aanpassen van de meterkast onderdeel van de strategieën. In de code wordt `Ki_Meterkast` alleen opgeteld in `Ki_totaal` en `Ki30_totaal`. Die worden sinds januari 2020 (commit `37c7e3b`) nergens meer uitgelezen. De resultaten nemen wel `Ki30_LO`, `Ki20_LO`, `Ki15_LO`, `Ki_GV`, `Ki_LTAS` en `Ki_pm` over, maar niet `Ki_Meterkast`. Of de kosten in de gepubliceerde resultaten ontbreken, kan het PBL met een modelrun bevestigen.  
*Mogelijke oplossing:* neem `Ki_Meterkast` mee in `Ki30_LO`, of als aparte post in de allocatie en `K09`, zoals bij `Ki_pm`.

**B9. NMDA-tarieven: inflatiecorrectie ingelezen, maar niet gebruikt**  
*Locatie:* [Kengetallen.dms (r. 26 en r. 168)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/Kengetallen.dms#L26), [Basis.dms (r. 118–125 en r. 414–431)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/Runs/DefaultSettings/Basis.dms#L414-L431) en [WKOWoningData.dms (r. 187)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AanbodOpties/WKOWoningData.dms#L187).  
In 2025 zijn de NMDA-tarieven omgerekend naar euro2023 (commits `dedc14d`, 20 januari 2025, en `c479205`, 1 mei 2025). `Kengetallen.dms` leest [20250501_NMDA_Prijzen.csv](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/data/Kentallen/20250501_NMDA_Prijzen.csv) in als `src/NMDA_Prijzen`. De andere tabellen in `src` worden daarna met `for_each_nedvn` omgezet in parameters (bijvoorbeeld `container Onderhoud`, r. 168), maar voor `NMDA_Prijzen` ontbreekt die stap. De tabel wordt nergens uitgelezen. Het model rekent met de vaste waarden in de container `NMDA_Prijzen` in `Basis.dms`, met de omschrijving "Euro2018":

| Tarief | Gebruikt (euro2018) | Ingelezen, niet gebruikt (euro2023) |
|---|---|---|
| Aansluitbijdrage | € 3.594,87 | € 4.457,72 |
| Vastrecht MT | € 373,91 | € 463,66 |
| Vastrecht LT | € 208,03 | € 257,96 |
| Vastrecht koude | € 188,72 | € 234,02 |
| Meettarief | € 21,22 | € 26,31 |

De tarieven worden gebruikt als opbrengsten bij de selectie van gebouwen en buurten voor warmtenetten. Het vastrecht komt daarnaast in de nationale kosten terecht: `K15_Wnet_OenM` ([PlanregioResults.dms, r. 1210](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/LeidraadResultaten/PlanregioResults.dms#L1210)) rekent 1% van het vastrecht (`R_lv_Admin`) als administratiekosten van de leverancier, en voor bestaande warmtenetten doet `Kj_lv_admin` ([LeidraadResultaten.dms, r. 32](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/LeidraadResultaten.dms#L32)) hetzelfde. Voor `H2_Prijzen` geldt hetzelfde patroon.  
*Mogelijke oplossing:* vervang de vaste waarden in `Basis.dms` door de waarden in euro2023, of zet `NMDA_Prijzen` net als de andere kentallen om met `for_each_nedvn` en laat de verwijzingen daarop aansluiten.

**B10. Onderhouds- en administratiepercentages van de bron bij de clustering (`S3`)**  
*Locatie:* [WKOIter.dms (r. 68–70, 77–79, 155–157, 166–168, 186–188)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AanbodOpties/WKOIter.dms#L68-L79); ter vergelijking [WKO.dms (r. 139–140)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AanbodOpties/WKO.dms#L139-L140) en [TEO.dms (r. 133–136)](https://github.com/pbl-nl/model-vesta-public/blob/0f7a3e4462dbb9ec33d04ffe73a76572ef9c555d/model/stam/CalculationSchemes/AanbodOpties/TEO.dms#L133-L136).  
Bij het vormen en samenvoegen van clusters krijgen de WKO-bron (`Ki_ow_WKO`) en, bij TEO, de bronleiding (`Ki_ow_bronleiding`) de percentages voor de opwekking van MT-netten: `R_ow_onderhoud` (5%) en `R_ow_admin` (2,5%). In `WKO.dms` en `TEO.dms`, en daarmee in de nationale kosten, gelden de eigen percentages: `R_WKO_onderhoud` 2% en `R_WKO_admin` 0% voor de WKO-bron, `R_TEO_onderhoud` 4,5% en `R_TEO_admin` 0% voor TEO. De clustering rekent de bron daardoor met 7,5% per jaar in plaats van 2% of 4,5%.  
*Mogelijke oplossing:* gebruik in `WKOIter.dms` dezelfde percentages als in `WKO.dms` en `TEO.dms`.

## Bronvermelding

Jeroen Bussmann / Regionale Expertgroep Duurzaam Energiesysteem (REDE) (2026). *Codereview Vesta MAIS – Actualisatie Startanalyse aardgasvrije buurten 2026 (commit `0f7a3e4`)*. Eerste versie: 24 november 2026.

## Gebruik van AI

Claude Opus 5.5 en GPT-6.2 Astra zijn gebruikt voor de analyse van de code en de eerste versie van deze tekst. Wij hebben het onderzoek zelf aangestuurd, de punten geselecteerd en de tekst geredigeerd.
