---
title: "Jmenná konvence a metadata"
type: SYSTEM
status: Active
created: 2026-12-24
updated: 2026-12-24
tags: [system]
---

# Jmenná konvence a metadata

AI nejdřív čte názvy a hlavičky, teprve potom obsah. Dobrý název a hlavička jí ušetří otevírání desítek souborů.

## Důležité a znovupoužitelné soubory

`YYYY-MM-DD__TYP__Kratky-nazev__vX.Y.md`

Příklad: `2026-12-05__TEMPLATE__Kick-off__v1.0.md`

| Část | Proč |
|---|---|
| Datum | Soubory se seřadí samy a AI pozná, co je nové. |
| Typ | AI ví, jestli čte šablonu, prompt, nebo zápis. |
| Název | Krátký a čitelný i bez otevření. |
| Verze | Poslední platnou poznáte na první pohled. |

## Typy

`PROJECT` · `NOTE` · `MEETING` · `DECISION` · `PROMPT` · `SKILL` · `TEMPLATE` · `SYSTEM`

## Inbox

Jednodušší názvy, roztřídí se později: `2026-12-05__meeting-dump.md`

## Pevné názvy

- `00_AI-Context.md` · tahák každého projektu

## Pravidla

- Bez diakritiky a mezer, slova oddělená pomlčkou.
- Žádné `final`, `final2`, `final_opravdu`. Od toho je verze.

## Hlavička s metadaty

Hlavička patří vždy do taháku `00_AI-Context.md` a dále do poznámek, zápisů, rozhodnutí, promptů, šablon a systémových souborů. Nepatří do `README.md`, skillů a syrových vstupů v inboxu: ty ji dostanou až při roztřídění. Obsidian ji ukáže jako **Properties**, AI z ní pozná, co soubor je, aniž ho musí celý číst.

```yaml
---
title: "Krátký název"
type: NOTE
status: Active
created: 2026-12-24
updated: 2026-12-24
tags: []
project: ""
---
```

| Pole | Co do něj patří |
|---|---|
| `title` | čitelný název, klidně s diakritikou |
| `type` | jeden z typů výše |
| `status` | `Draft` (rozpracované) · `Active` (platí) · `Done` (hotové) · `Archived` (v archivu) |
| `created` | datum vzniku, nemění se |
| `updated` | datum poslední změny, AI ho přepíše při každé úpravě |
| `tags` | 1–3 štítky malými písmeny, např. `[nabidka, klient]` |
| `project` | nepovinné: složka projektu, ke kterému soubor patří, např. `onboarding-operatoru` |

Šablony najdete v `99_system/sablony/`: tahák projektu a obecná poznámka.
