---
name: ai-kontext
description: Navrhne tahák projektu 00_AI-Context.md (cíl, stav, rozhodnutí, zdroje, další krok). Použij, když uživatel zakládá projekt, projekt nemá tahák, nebo napíše „navrhni AI kontext“.
---

# AI kontext: tahák projektu

Tahák je jedna obrazovka, ze které AI i nový kolega pochopí projekt dřív, než otevřou jediný dokument.

## Postup

1. **Rozhlédni se, ale nečti všechno.** Projdi názvy souborů a složek projektu a jejich metadata. Otevři nejvýš 3 soubory, které vypadají nejdůležitěji (nejnovější rozhodnutí, zadání, poslední zápis).
2. **Zjisti, co chybí.** Pro každou z pěti částí taháku si řekni, jestli ji víš ze souborů. Na chybějící se zeptej, nejvýš pěti otázkami najednou.
3. **Navrhni tahák** podle šablony níže. Co nevíš, označ `doplnit`. Nic si nevymýšlej.
4. **Ukaž návrh a počkej na schválení.** Teprve potom zapiš `00_AI-Context.md` do složky projektu.
5. **Navrhni název** případných dalších souborů podle `99_system/jmenna-konvence.md`.

## Šablona

```markdown
---
title: "<Název projektu>"
type: PROJECT
status: Active
created: <dnešní datum>
updated: <dnešní datum>
tags: [<1–3 štítky>]
project: "<nazev-slozky>"
---

# <Název projektu> · AI Context

## Cíl
Proč projekt existuje a co má být výsledkem. 1–2 věty.

## Aktuální stav
Kde jsme dnes, ve dvou třech větách. Datum poslední aktualizace.

## Platná rozhodnutí
- Co je domluvené (s datem).
- Co už neplatí (přeškrtnout, nemazat).

## Kde hledat zdroje
- Odkazy na pár podkladů, kterým se dá věřit.

## Další krok
- [ ] Jedna konkrétní věc, která je na řadě.
```

## Pravidla

- Tahák má být krátký: když se nevejde na obrazovku, zkrať ho.
- Nejnovější rozhodnutí má přednost před starými poznámkami.
- Při aktualizaci měň jen to, co se změnilo, a vždy uveď datum. V hlavičce přepiš `updated`.
- Tahák bez hlavičky s metadaty doplň o hlavičku (po schválení).

## Ukázka

Projekt „Nákup vánočních dárků 2026“:

```markdown
---
title: "Nákup vánočních dárků 2026"
type: PROJECT
status: Active
created: 2026-12-01
updated: 2026-12-06
tags: [rodina, vanoce]
project: "nakup-darku-2026"
---

# Nákup vánočních dárků 2026 · AI Context

## Cíl
Mít dárky pro celou rodinu do 20. 12. a vejít se do rozpočtu.

## Aktuální stav (6. 12.)
Hotovo 5 z 9 dárků. Zbývají děti a tchyně.

## Platná rozhodnutí
- Rozpočet 12 000 Kč (1. 12.).
- Dětem zážitky místo hraček (3. 12.).
- ~~Kupujeme jen v kamenných obchodech~~ (zrušeno 5. 12.)

## Kde hledat zdroje
- seznam-darku.md
- 2026-12-03__NOTE__Napady-zazitky__v1.0.md

## Další krok
- [ ] Do pátku vybrat zážitek pro děti.
```
