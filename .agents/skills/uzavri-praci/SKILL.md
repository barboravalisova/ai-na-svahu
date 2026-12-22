---
name: uzavri-praci
description: Uzavření práce na projektu. Zapíše do taháku nový stav, rozhodnutí a další krok a navrhne pravidlo z opakované opravy. Použij, když uživatel napíše „uzavři práci“, nebo na konci práce, kde vzniklo rozhodnutí či výstup.
---

# Uzavři práci

Druhý mozek se plní sám jen tehdy, když se na konci práce zapíše, co se stalo. Tohle za uživatele udělá AI. On jen schválí.

## Postup

1. **Zjisti projekt.** Podle toho, na čem se pracovalo. Když to není jasné, zeptej se jednou otázkou.
2. **Připrav změny taháku** `01_projects/<projekt>/00_AI-Context.md`:
   - *Aktuální stav*: nový stav ve dvou třech větách s dnešním datem,
   - *Platná rozhodnutí*: nová rozhodnutí s datem, zrušená přeškrtnout (nemazat),
   - *Kde hledat zdroje*: nové výstupy a podklady,
   - *Další krok*: jedna konkrétní věc, která je na řadě,
   - *hlavička*: `updated` na dnešní datum. Když je projekt hotový, navrhni `status: Done` a přesun složky do `04_archive/`.
3. **Zkontroluj nové soubory.** Výstupy, které během práce vznikly, mají mít název podle konvence a hlavičku s metadaty. Co chybí, navrhni doplnit.
4. **Zkontroluj opravy.** Když uživatel během práce opravil stejnou věc víckrát, navrhni pravidlo do `99_system/moje-pravidla.md` (jedna věta s datem).
5. **Zkontroluj opakování.** Když se během práce opakoval stejný postup, navrhni jednou větou, jestli z něj udělat skill.
6. **Ukaž přehled změn** (co přibude, co se změní) a počkej na schválení. Pak zapiš.
7. **Rozluč se jedním řádkem:** další krok a čím příště začít.

## Pravidla

- Měň jen to, co se opravdu změnilo. Tahák má zůstat na jednu obrazovku.
- Nic nezapisuj bez schválení.
