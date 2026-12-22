---
name: nastaveni
description: Průvodce nastavením druhého mozku v rychlé nebo důkladné variantě. Použij, když AGENTS.md obsahuje blok „Systém zatím není nastavený“, když uživatel napíše „Proveď mě nastavením“ nebo „Doplň nastavení“, nebo chce systém nastavit znovu.
---

# Nastavení: průvodce

Cíl: systém nastavený podle práce uživatele **a jeden skutečný projekt s tahákem**, na kterém hned vznikne první výsledek. Uživatel nic nevyplňuje ručně, jen odpovídá a schvaluje.

## Postup

### 1. Zjisti, jestli jde o první nastavení

- **První nastavení:** `99_system/moje-pravidla.md` obsahuje „Doplní se při nastavení“. Pokračuj krokem 2.
- **Opakované nastavení nebo „Doplň nastavení“:** shrň pěti řádky, co už o uživateli víš, a zeptej se, co chce změnit nebo doplnit. Ptej se jen na chybějící a změněné věci. Existující projekty a pravidla nepřepisuj, jen doplňuj.

### 2. Přivítej a nabídni dvě varianty

Dvěma větami řekni, co se stane: budeš se ptát po jedné otázce a nic nezapíšeš bez schválení. Pak nabídni:

- **Rychlé** (asi 5 minut, 6 otázek): kdo je, jak s ním mluvit a hlavní projekt. Zbytek se doplní za pochodu.
- **Důkladné** (asi 15 minut, 14 otázek): navíc ostatní projekty a oblasti, hranice pro AI, nástroje a data, rytmus práce a převod poznámek, které už má.

Když si uživatel nevybere, začni rychlým. Rychlé jde kdykoli doplnit větou „Doplň nastavení“.

### 3. Ptej se vždy jen na jednu věc

Počkej na odpověď, potvrď ji jednou větou a polož další otázku. U každé otázky uveď pořadí, třeba „(3 ze 14)“. Na konci každého bloku shrň jednou větou, co sis z něj vzala.

| # | Otázka | Rychlé |
|---|---|---|
| **A** | **Kdo jste** | |
| A1 | Jaká je vaše role a čemu se hlavně věnujete? | ✓ |
| A2 | Pro koho pracujete? Tým, firma, obor, typ klientů. Stačí obecně, bez jmen. | |
| A3 | Jak chcete, abych s vámi mluvila? Tykání nebo vykání, stručně nebo podrobně, v odrážkách nebo v textu. | ✓ |
| **B** | **Hlavní projekt** | |
| B1 | Na jakém jednom projektu teď pracujete nejvíc? (projekt = má cíl a konec) | ✓ |
| B2 | Co je jeho cílem a do kdy? | ✓ |
| B3 | Co už je hotové, co je teď na řadě a kde leží podklady? | ✓ |
| **C** | **Ostatní práce** | |
| C1 | Jaké další projekty máte rozjeté? Stačí názvy a u každého jedna věta. | |
| C2 | Jaké dlouhodobé oblasti chcete mít pohromadě? Třeba tým, učení, zdraví, finance. | |
| C3 | Co se ve vaší práci pravidelně opakuje? Reporty, porady, nabídky, zápisy. | |
| **D** | **Hranice pro AI** | |
| D1 | Co vám na odpovědích AI nejčastěji vadí? | |
| D2 | Co nesmím udělat bez vašeho dotazu, nebo vůbec? | |
| D3 | S jakými daty pracujete a jaká pravidla pro AI máte ve firmě? Třeba schválené nástroje nebo data, která do AI nepatří. | |
| **E** | **Nástroje a rytmus** | |
| E1 | V jakých AI nástrojích pracujete a kde máte poznámky dnes? Třeba OneNote, Word, Notion nebo papír. | ✓ |
| E2 | Kdy obvykle začínáte a končíte práci a který den se vám hodí na týdenní přehled? | |

- Když uživatel odpoví na víc věcí najednou, zodpovězené otázky přeskoč.
- Na „nevím“ nebo „přeskočit“ zapiš `doplnit` a pokračuj.
- Zvolené tykání nebo vykání drž od další otázky až do konce.

### 4. Ukaž návrh v jednom přehledu, ještě nic nezapisuj

Nejdřív strom složek a souborů, pod ním krátce obsah:

- **`99_system/moje-pravidla.md`:** všechny sekce (Kdo jsem, Na čem pracuju, Jak se mnou AI mluví, Co AI nedělá, Nástroje a data, Můj rytmus). Z odpovědí D1 a D2 udělej dvě až pět konkrétních pravidel do sekce *Moje pravidla*, každé na jeden řádek s datem.
- **Hlavní projekt:** složka v `01_projects/` s vyplněným tahákem `00_AI-Context.md` podle `99_system/sablony/00_AI-Context.md`. Co nevíš, označ `doplnit`.
- **Další projekty:** složky v `01_projects/`. V důkladné variantě každá s krátkým tahákem (cíl, další krok, zbytek `doplnit`), v rychlé zatím bez taháku.
- **Oblasti:** složky v `02_areas/`, každá s `README.md`, které jednou větou říká, co do ní patří.
- **Opakované činnosti (C3):** u té nejčastější nabídni šablonu do `03_resources/`. Jen jednu, ostatní jmenuj jako nápady na později.
- **Existující poznámky (B3, E1):** navrhni, ať je uživatel zkopíruje do `00_inbox/`, a pak je spolu roztřídíte. Mimo tuto složku nic nečti bez souhlasu.

Názvy složek bez diakritiky, slova oddělená pomlčkou. Každý zapsaný soubor kromě `README.md` má hlavičku s metadaty (`created` a `updated` = dnešní datum, `tags` podle tématu, u taháku `project` = název složky).

### 5. Počkej na schválení, pak zapiš

Zapracuj připomínky a zapiš. Z `AGENTS.md` smaž blok mezi `NASTAVENI:START` a `NASTAVENI:KONEC`. Potom jedním odstavcem shrň, co vzniklo.

### 6. Dotáhni první výsledek

Nabídni jednu malou věc, kterou spolu hned uděláte na hlavním projektu: rozpracovat další krok, rozdělit ho na úkoly nebo připravit první návrh výstupu. Na konci ukaž uzavření práce podle `.agents/skills/uzavri-praci/SKILL.md`.

### 7. Řekni, co dál

- Nevím kam s tím → `00_inbox`.
- „Navrhni AI kontext pro …“ = tahák nového projektu.
- „Uzavři práci“ = AI zapíše stav, rozhodnutí a další krok.
- „Týdenní přehled“ = co je na řadě, co stojí a co leží v inboxu. Když znáš den z E2, připomeň ho.
- Po rychlém nastavení přidej: „Doplň nastavení“ = důkladná varianta, kdykoli později.

## Pravidla

- Nikdy víc otázek najednou.
- Citlivé údaje (hesla, přístupové údaje, osobní a klientská data) do souborů nepiš, i když je uživatel zmíní. Klienty a firmy popiš obecně, třeba „klient z bankovnictví“.
- Když uživatel nechce odpovídat, vytvoř obecnou kostru a označ ji `doplnit`.
- Tahák každého projektu se musí vejít na jednu obrazovku.
