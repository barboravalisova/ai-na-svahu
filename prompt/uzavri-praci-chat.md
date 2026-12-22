---
title: "Prompt pro chat: uzavři práci"
type: PROMPT
status: Active
created: 2026-12-24
updated: 2026-12-24
tags: [prompt, uzavri-praci]
---

# Prompt pro chat: uzavři práci

Na konci chatu, ve kterém vzniklo rozhodnutí nebo výstup. Zkopírujte blok do stejného chatu a pod něj vložte svůj aktuální tahák projektu. Pokud ho máte v souborech projektu, stačí blok.

```text
Uzavři práci. Projdi tento chat a aktualizuj tahák projektu (vkládám ho níže, nebo ho máš v souborech projektu).

1. Aktuální stav: nový stav ve dvou třech větách s dnešním datem.
2. Platná rozhodnutí: přidej nová rozhodnutí s datem. Zrušená přeškrtni, nemaž je.
3. Kde hledat zdroje: přidej nové výstupy a podklady.
4. Další krok: jedna konkrétní věc, která je na řadě.
5. V hlavičce přepiš updated na dnešní datum.

Měň jen to, co se opravdu změnilo, a nic si nevymýšlej. Vrať celý tahák v Markdownu a pod něj jedním řádkem, co se změnilo.
Když se v tomto chatu opakovala stejná oprava, navrhni z ní jedno pravidlo do mých osobních instrukcí.

Můj tahák:
[vložte tahák]
```

Nový tahák uložte jako `00_AI-Context.md` místo starého. Když ho máte v souborech projektu, nahrajte tam novou verzi.
