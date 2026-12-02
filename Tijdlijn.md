## Bijlage: sinds wanneer zitten de bevindingen in de code?

Gebaseerd op de commitgeschiedenis van de branch `ActualisatieStartanalyse2026` (pbl-nl/model-vesta-public). De geschiedenis begint op 22 juli 2019, met de overname van Vesta 3.5 beta (basis van de Startanalyse 2019). Wat al in die eerste versie stond, is hier aangeduid als "uiterlijk 2019". De Startanalyse 2019 is de versie van oktober 2019 (commit `4c83c11`).

| Bevinding | In de code sinds | Commit | Toelichting |
|---|---|---|---|
| **A1** Isolatiekosten niet gecorrigeerd voor bestaand warmtenet | augustus–oktober 2019 | `4c83c11` (16-10-2019) | Ontstaan bij de invoering van de buurtcorrectie `R_AardG` voor bestaande warmtenetten in de zomer van 2019. Die werd op bijna alle posten toegepast, maar niet op de isolatiekosten (toen `K07_Gebouw_schil`). In Vesta 3.5 (juli 2019) bestond deze buurtcorrectie nog niet. Zit in alle versies sinds de Startanalyse 2019. |
| A1 (vervolg): als `K08` in de huidige vorm | voorjaar 2020 | `b6b89f9` (17-04-2020), `3878f82` (08-05-2020) | Omnummering van `K07` naar `K08`, nog steeds zonder `R_AardG`. |
| A1 (vervolg): overgenomen in `K19` en `K21` | 19-11-2024 | `ce7c6bf` | Bij de splitsing woningen/utiliteit is `K08` zonder `R_AardG` gekopieerd. |
| A1 (vervolg): `K20` en `K22` wél hersteld | 28-01-2025 | `370d9f9` | "Volgen nu dezelfde berekening als K09", met `R_AardG`. `K19` en `K21` zijn toen niet aangepast. |
| **A2** Comfortwinst koude met een plus in `K13` | 06-02-2020 | `8e1012d` | In de Startanalyse 2019 stond hier een minteken. |
| A2 (vervolg): koudeprijs naar volle elektriciteitsprijs | 23-01-2020 | `ac53b9e` | Daarvoor: elektriciteitsprijs gedeeld door het rendement van een airco. |
| **B3** Vastrecht koude in de selectie | 08-01-2020 | `e0b03bb` | Op basis van het ACM-tarievenbesluit 2020. |
| B3 (vervolg): 20% extra investering secundair net bij koude | 27-03-2020 | `79467e8` | "werkwaarde is *1.2 voor koudelevering". |
| B3 (vervolg): variant `S3c` (WKO 15/70) | januari 2020 | `fade0e3` (14-01-2020) | Voorbereiding buurt-WKO voor de nieuwe variant `S3c`. |
| **Transport** `K06` op nul bij bestaand warmtenet | 03-10-2019 | `46c43da` | Zit in de Startanalyse 2020. |
| **B1** Terugvaloptie LokalePraktijkFactor | 16-10-2024 | `2653d17` | Nieuw in de actualisatie 2025. |
| **B2** Opslag elektriciteit via landelijk warmtepompaandeel (`Kj_OpslagWP`) | 14-07-2020 | `b5f8a10` | "voorlopige aanpassingen n.a.v. waterstofsessies". |
| **B4** Dubbele correctie klimaatneutraal gas | 31-10-2025 | `6a98e30` | Nieuw in de actualisatie 2026. |
| **B5** Kopieerfout beheer en onderhoud collectieve warmtepomp | uiterlijk 2019 | `54d967c` | Stond al in Vesta 3.5 beta. |
| **B6** Verkeerde factor label D in G05 | 17-01-2025 | `24fa504` | Nieuw in de actualisatie 2025, alleen gevoeligheidsanalyse. |
| **B7** Eenhedenfout pompenergie industriële restwarmte | uiterlijk 2019 | `54d967c` | Stond al in Vesta 3.5 beta. |
| **B8** Meterkastkosten niet in de resultaten: `Ki_totaal` niet meer uitgelezen | januari 2020 | `37c7e3b` | Sindsdien worden `Ki_totaal` en `Ki30_totaal` nergens meer gebruikt. |
| B8 (vervolg): meterkastkosten toegevoegd aan `Ki_totaal` | 14-10-2024 en 19-11-2024 | `8a2d52b`, `93f492d` | Alleen in `GebouwOptieT.dms`, niet in de allocatie en `K09`. |
| Rendement collectieve warmtepompen verhoogd (SPF 3,0 naar 3,5) | 10-07-2025 | `7040040` | Wijkt af van Tabel 46 in het achtergrondrapport. |

### Samenvatting per versie

| Versie | Bevindingen die al in de code zaten |
|---|---|
| Startanalyse 2019 (oktober 2019) | A1, B5, B7, transport `K06` |
| Startanalyse 2020 (september 2020) | daarbij: A2, B2, B3, en de basis van B8 (`Ki_totaal` niet uitgelezen) |
| Actualisatie 2025 (begin 2025) | daarbij: A1 in `K19`/`K21`, B1, B6, meterkastkosten (B8) |
| Actualisatie 2026 (code tot januari 2026) | daarbij: B4, verhoogd rendement collectieve warmtepompen |

Na de Startanalyse 2020 is de openbare code van oktober 2020 tot februari 2024 niet gewijzigd. De laatste commit op de branch is van 16 januari 2026.
