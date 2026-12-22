<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/barboravalisova/ai-na-svahu/raw/gh-pages/docs/readme-banner-dark.png">
  <img alt="Druhý mozek, který se plní sám. Startovací sada podle metody PARA." src="https://github.com/barboravalisova/ai-na-svahu/raw/gh-pages/docs/readme-banner.png">
</picture>

<p align="center">
  <a href="https://barboravalisova.github.io/ai-na-svahu"><b>Web sady</b></a> &nbsp;·&nbsp;
  <a href="#jak-začít">Jak začít</a> &nbsp;·&nbsp;
  <a href="#tři-věty-které-stačí-znát">Tři věty</a> &nbsp;·&nbsp;
  <a href="prompt/">Verze pro chat</a> &nbsp;·&nbsp;
  <a href="#časté-otázky">Časté otázky</a>
</p>

<p align="center">
  <img alt="Claude Code" src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square">
  <img alt="Codex" src="https://img.shields.io/badge/Codex-141413?style=flat-square">
  <img alt="Gemini CLI" src="https://img.shields.io/badge/Gemini_CLI-6B6A63?style=flat-square">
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
4. **Napište „Proveď mě nastavením“.** Vyberete si rychlé nastavení (asi 5 minut) nebo důkladné (asi 15 minut). AI se bude ptát po jedné otázce a nic nezapíše, dokud to neschválíte.

Další den stačí začít větou **„Navážeme, kde jsme skončili.“**

> [!IMPORTANT]
> Vlastní kopii na GitHubu nastavte jako **Private**. Budou v ní vaše projekty.

> [!TIP]
> **Máte jen chat** (ChatGPT, Claude, Copilot)? Použijte [lehkou verzi pro chat](prompt/): tři prompty pro nastavení, tahák projektu a uzavření práce.

## Co budete potřebovat

| Nástroj | Co k němu | Poznámka |
|---|---|---|
| **Claude Code** | placené předplatné Claude | aplikace Claude (desktop) nebo terminál, nejvíc vyzkoušené |
| **Codex** | předplatné ChatGPT s přístupem ke Codexu | aplikace Codex nebo terminál |
| Gemini CLI | účet Google | terminál, funguje přes `GEMINI.md` |
| GitHub Copilot, Cursor | jejich předplatné | fungují přes `AGENTS.md` |
| Jen chat (ChatGPT, Claude, Copilot) | stačí i bezplatná verze | [tři prompty pro chat](prompt/) |

Sada je **agnostická**: není vázaná na jeden AI nástroj. Pravidla jsou v `AGENTS.md`, skilly podle otevřeného standardu Agent Skills, všechno v obyčejných textových souborech. Když nástroj změníte, složka zůstane stejná.

Programovat ani nic instalovat nemusíte. Na firemním počítači použijte nástroj, který máte v práci schválený.

## Co je uvnitř

```text
00_inbox/          syrové vstupy, které AI pomůže roztřídit
01_projects/       aktivní projekty, každý má svůj tahák 00_AI-Context.md
02_areas/          dlouhodobé oblasti bez konce
03_resources/      znovupoužitelné šablony, prompty a návody
04_archive/        hotové a neaktivní projekty
99_system/         vaše pravidla, jmenná konvence a šablony
prompt/            lehká verze pro chat: tři prompty
.agents/skills/    tři skilly: nastavení, AI kontext, uzavři práci
.claude/skills/    odkazy na skilly pro Claude Code
AGENTS.md          pravidla pro AI, čte je každý nástroj
CLAUDE.md          odkaz na AGENTS.md pro Claude Code
GEMINI.md          odkaz na AGENTS.md pro Gemini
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

Za tím jsou tři skilly ve složce `.agents/skills/` podle otevřeného standardu [Agent Skills](https://agentskills.io). Jsou to obyčejné textové soubory a nejsou vázané na jeden nástroj: Codex a další nástroje se standardem je načtou samy, Claude Code přes odkazy v `.claude/skills/` a všechny ostatní přes rozcestník v `AGENTS.md`.

### A další věty pro každý den

| Napíšete | AI udělá |
|---|---|
| „Navážeme, kde jsme skončili“ | přečte taháky a shrne stav a další krok |
| „Týdenní přehled“ | ukáže, co je na řadě, co stojí déle než dva týdny a co leží v inboxu |
| „Kam to mám uložit?“ | navrhne místo, název a hlavičku s metadaty |
| „Udělej z toho pravidlo“ | zapíše opakovanou opravu do vašich pravidel |
| „Projekt … je hotový“ | navrhne stav Done a přesun do archivu |
| „Doplň nastavení“ | doptá se na to, co při nastavení chybělo |

## Napojení na Obsidian

Chcete poznámky i graf propojení jako já? Nainstalujte si [Obsidian](https://obsidian.md), zvolte **Open folder as vault** a vyberte tuhle složku. Nic se nemění, AI dál pracuje se stejnými soubory. Složky `.agents` a `.claude` Obsidian nezobrazuje, to je v pořádku.

## Časté otázky

<details>
<summary><b>AI se neptá na nastavení</b></summary>
<br>

Napište „Proveď mě nastavením“. Zkontrolujte, že máte v nástroji otevřenou celou složku, ne jen jeden soubor.

</details>

<details>
<summary><b>Co citlivá data?</b></summary>
<br>

Hesla, přístupové údaje, osobní a klientská data do souborů nepatří. AI je tam podle pravidel nezapíše, ani když je zmíníte. S firemními daty pracujte jen v nástroji, který máte v práci schválený.

</details>

<details>
<summary><b>Musím používat Obsidian nebo GitHub?</b></summary>
<br>

Ne. Jsou to obyčejné textové soubory v jedné složce. Obsidian přidá hezčí čtení a graf propojení, GitHub zálohu a historii změn. Obojí je volitelné.

</details>

<details>
<summary><b>Funguje to i v angličtině?</b></summary>
<br>

Ano. AI odpovídá jazykem, kterým píšete. Pravidla v `AGENTS.md` jsou česky, ale AI jim rozumí v jakémkoli jazyce.

</details>

<details>
<summary><b>Jak začít znovu?</b></summary>
<br>

Napište „Proveď mě nastavením“: AI shrne, co o vás ví, a zeptá se, co změnit. Úplně od nuly začnete s čistě staženou sadou.

</details>

<details>
<summary><b>Nová verze sady</b></summary>
<br>

Až sadu vylepším, stáhněte si novou verzi a nahraďte jen `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` a složky `.agents`, `.claude` a `prompt`. Vaše projekty a `99_system/moje-pravidla.md` zůstanou, jak jsou.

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
