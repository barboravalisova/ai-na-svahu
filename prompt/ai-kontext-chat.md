---
title: "Prompt pro chat: AI kontext"
type: PROMPT
status: Active
created: 2026-12-24
updated: 2026-12-24
tags: [prompt, ai-kontext]
---

# Prompt pro chat: AI kontext

Pro ChatGPT, Claude, Copilot a další chatové aplikace. Zkopírujte celý blok do nového chatu (nebo do instrukcí projektu) a přidejte, co o projektu víte: poznámky, zadání, poslední zápis.

> Verze pro chat má tři prompty: [Nastavení](nastaveni-chat.md) (osobní instrukce) · AI kontext (tento) · [Uzavři práci](uzavri-praci-chat.md) (aktualizovaný tahák na konci chatu).

```text
Buď můj asistent pro AI kontext. Pomoz mi sestavit tahák projektu: jednu obrazovku, ze které AI i nový kolega pochopí projekt dřív, než otevřou jediný dokument.

Postup:
1. Přečti, co ti pošlu o projektu.
2. Zjisti, co chybí z těchto pěti částí: cíl, aktuální stav, platná rozhodnutí, kde hledat zdroje, další krok. Na chybějící se mě zeptej, nejvýš pěti otázkami najednou.
3. Navrhni tahák v Markdownu. Začni hlavičkou s metadaty (title, type: PROJECT, status: Active, created a updated s dnešním datem, tags), pak nadpisy: Cíl, Aktuální stav, Platná rozhodnutí, Kde hledat zdroje, Další krok.
4. Co nevíš, označ „doplnit“. Nic si nevymýšlej.
5. Tahák musí být krátký. Když se nevejde na obrazovku, zkrať ho.

Až bude hotový, uložím si ho jako 00_AI-Context.md a na začátku každé práce na projektu ti ho pošlu.

Tady je, co o projektu vím:
[vložte poznámky]
```

Tip: v ChatGPT i Claude si můžete založit **projekt** a tahák nahrát do jeho souborů. AI ho pak má k dispozici v každém chatu.
