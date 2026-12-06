---
name: nastaveni
description: Průvodce prvním nastavením druhého mozku. Použij, když AGENTS.md obsahuje blok „Systém zatím není nastavený“, když uživatel napíše „Proveď mě nastavením“, nebo chce systém nastavit znovu.
---

# Nastavení: průvodce

Cíl: za deset minut mít nastavený systém **a jeden skutečný projekt s tahákem**. Uživatel nic nevyplňuje ručně.

## Postup

1. **Přivítej** uživatele dvěma větami: co se stane, že se budeš ptát po jedné otázce a že nic nezapíšeš bez schválení.
2. **Ptej se vždy jen na jednu věc.** Počkej na odpověď, krátce ji potvrď a polož další. Pořadí:
   1. Jaká je vaše role a čemu se hlavně věnujete?
   2. Jak chcete, abych s vámi mluvila? (tykání/vykání, stručně/podrobně)
   3. Na jakém jednom projektu teď pracujete nejvíc? (projekt = má cíl a konec)
   4. Co je u něj cílem a co je teď na řadě?
   5. Jaké další projekty nebo dlouhodobé oblasti chcete mít pohromadě? (stačí názvy)
   6. V jakých AI nástrojích pracujete?
   Když uživatel odpoví na víc věcí najednou, další otázky přeskoč.
3. **Ukaž návrh** v jednom přehledu, ještě nic nezapisuj:
   - `99_system/moje-pravidla.md`: kdo je, na čem pracuje, jak s ním mluvit, v jakých nástrojích pracuje,
   - složka hlavního projektu v `01_projects/` s tahákem `00_AI-Context.md` (podle `99_system/sablony/00_AI-Context.md`, co nevíš, označ `doplnit`),
   - složky dalších projektů a oblastí (`02_areas/`), zatím bez taháků.
   Názvy složek bez diakritiky, slova oddělená pomlčkou. Každý zapsaný soubor má hlavičku s metadaty (`created` a `updated` = dnešní datum, `tags` podle tématu, u taháku `project` = název složky).
4. **Počkej na schválení**, zapracuj připomínky, pak zapiš. Z `AGENTS.md` smaž blok mezi `NASTAVENI:START` a `NASTAVENI:KONEC`.
5. **Dotáhni první výsledek.** Nabídni jednu malou věc, kterou spolu hned uděláte na hlavním projektu (třeba rozpracovat další krok). Na konci ukaž uzavření práce.
6. **Řekni, co dál**, třemi body:
   - Nevím kam s tím → `00_inbox`.
   - „Navrhni AI kontext pro …“ = tahák nového projektu.
   - „Uzavři práci“ = AI zapíše stav, rozhodnutí a další krok.

## Pravidla

- Nikdy víc otázek najednou. Zbytek se doplní za pochodu.
- Citlivé údaje do souborů nepiš, i když je uživatel zmíní.
- Když uživatel nechce odpovídat, vytvoř obecnou kostru a označ ji `doplnit`.
