<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/barboravalisova/ai-na-svahu/raw/gh-pages/docs/readme-banner-dark.png">
  <img alt="Druhý mozek, který se plní sám. Startovací sada podle metody PARA." src="https://github.com/barboravalisova/ai-na-svahu/raw/gh-pages/docs/readme-banner.png">
</picture>

<p align="center">
  <a href="https://barboravalisova.github.io/ai-na-svahu"><b>Web sady</b></a> &nbsp;·&nbsp;
  <a href="#jak-začít">Jak začít</a> &nbsp;·&nbsp;
  <a href="#tři-věty-které-stačí-znát">Tři věty</a> &nbsp;·&nbsp;
  <a href="prompt/ai-kontext-chat.md">Verze pro chat</a>
</p>

<p align="center">
  <img alt="Claude Code" src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square">
  <img alt="Codex" src="https://img.shields.io/badge/Codex-141413?style=flat-square">
  <img alt="Obsidian" src="https://img.shields.io/badge/Obsidian-7F6DF2?style=flat-square">
  <img alt="Licence CC BY 4.0" src="https://img.shields.io/badge/licence-CC_BY_4.0-6B6A63?style=flat-square">
</p>

Je to můj systém práce s AI ve zjednodušené verzi. Nic nevyplňujete ručně: otevřete složku v AI nástroji, odpovíte na pár otázek a AI vám systém nastaví podle vaší práce. Potom ho s vámi průběžně udržuje.

## Jak to funguje

| 1 · Stáhnete | 2 · Odpovíte | 3 · Pracujete |
|---|---|---|
| Složku si stáhnete jako ZIP, nebo si přes **Use this template** založíte vlastní kopii. | AI se ptá po jedné otázce. Založí váš profil a první skutečný projekt s tahákem. | Ráno napíšete „Navážeme“, večer „Uzavři práci“. Tahák projektu se plní sám. |

## Jak začít

1. **Stáhněte si sadu.** Zelené tlačítko **Code → Download ZIP**, nebo **Use this template**, pokud chcete vlastní kopii na GitHubu.
2. **Rozbalte složku** a uložte si ji, kam chcete: na disk nebo do svého cloudu (OneDrive, iCloud, Google Disk). V cloudu ji nastavte jako dostupnou offline.
3. **Otevřete celou složku** v Claude Code nebo Codexu.
4. **Napište „Proveď mě nastavením“.** AI se bude ptát po jedné otázce. Nic nezapíše, dokud to neschválíte.

Další den stačí začít větou **„Navážeme, kde jsme skončili.“**

> [!IMPORTANT]
> Vlastní kopii na GitHubu nastavte jako **Private**. Budou v ní vaše projekty.

> [!TIP]
> **Máte jen chat** (ChatGPT, Claude, Copilot)? Použijte [lehkou verzi pro chat](prompt/ai-kontext-chat.md): tahák projektu za pět minut.

## Co budete potřebovat

| Nástroj | Co k němu | Poznámka |
|---|---|---|
| **Claude Code** | placené předplatné Claude | aplikace Claude (desktop) nebo terminál, nejvíc vyzkoušené |
| **Codex** | předplatné ChatGPT s přístupem ke Codexu | aplikace Codex nebo terminál |
| GitHub Copilot, Cursor | jejich předplatné | fungují přes `AGENTS.md` |

Programovat ani nic instalovat nemusíte. Na firemním počítači použijte nástroj, který máte v práci schválený.

## Co je uvnitř

```text
00_inbox/          syrové vstupy, které AI pomůže roztřídit
01_projects/       aktivní projekty, každý má svůj tahák 00_AI-Context.md
02_areas/          dlouhodobé oblasti bez konce
03_resources/      znovupoužitelné šablony, prompty a návody
04_archive/        hotové a neaktivní projekty
99_system/         vaše pravidla, jmenná konvence a šablony
prompt/            lehká verze pro chat
.claude/skills/    tři skilly: nastavení, AI kontext, uzavři práci
AGENTS.md          pravidla pro AI
CLAUDE.md          odkaz na AGENTS.md pro Claude Code
```

## Co se plní samo

| Co | Kde | Kdo plní |
|---|---|---|
| Váš profil a vaše pravidla | `99_system/moje-pravidla.md` | AI, vy schvalujete |
| Tahák každého projektu | `01_projects/<projekt>/00_AI-Context.md` | AI, vy schvalujete |
| Hlavička s metadaty | poznámky, zápisy a taháky | AI při každém uložení |
| Složky, jmenná konvence, šablony | `00_inbox` … `04_archive`, `99_system` | připravené |

## Tři věty, které stačí znát

| Napíšete | AI udělá |
|---|---|
| „Navrhni AI kontext pro …“ | připraví tahák nového projektu |
| „Uzavři práci“ | zapíše do taháku stav, rozhodnutí a další krok |
| „Roztřiď inbox“ | navrhne, kam co patří a jak se to má jmenovat |

Za tím jsou tři skilly ve složce `.claude/skills/`. Jsou to obyčejné textové soubory. Claude Code je načte sám, ostatní nástroje je najdou přes `AGENTS.md`.

## Napojení na Obsidian

Chcete poznámky i graf propojení jako já? Nainstalujte si [Obsidian](https://obsidian.md), zvolte **Open folder as vault** a vyberte tuhle složku. Nic se nemění, AI dál pracuje se stejnými soubory. Složku `.claude` Obsidian nezobrazuje, to je v pořádku.

<details>
<summary><b>Nová verze sady</b></summary>
<br>

Až sadu vylepším, stáhněte si novou verzi a nahraďte jen `AGENTS.md`, `CLAUDE.md` a složku `.claude`. Vaše projekty a `99_system/moje-pravidla.md` zůstanou, jak jsou.

</details>

<details>
<summary><b>Zdroj inspirace</b></summary>
<br>

Struktura složek vychází z metody **PARA** z knihy Tiaga Forteho *Building a Second Brain*. Napojení na AI (taháky, kontext po vrstvách, pravidla, uzavírání práce) je můj vlastní systém, tady ve zjednodušené verzi.

</details>

---

<p align="center">
  <b>Barbora Vališová</b> · AI Transformation Lead<br>
  <sub>Sada vznikla jako dárek k mé adventní sérii o práci s AI. Celá série začíná <a href="https://lnkd.in/p/d56HEHiw">tady na LinkedInu</a>.</sub><br>
  <sub>Verze 1.0 · 24. 12. 2026 · Licence <a href="LICENSE">CC BY 4.0</a>: používejte, upravujte a sdílejte, jen uveďte zdroj.</sub>
</p>
