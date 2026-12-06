# Druhý mozek s AI · startovací sada (PARA)

🌐 **Web sady:** [barboravalisova.github.io/ai-na-svahu](https://barboravalisova.github.io/ai-na-svahu)

Je to můj systém práce s AI ve zjednodušené verzi: **druhý mozek, který se plní sám**. Nic nevyplňujete ručně. Otevřete složku v AI nástroji, odpovíte na pár otázek a AI vám systém nastaví podle vaší práce. Potom ho s vámi průběžně udržuje.

## Co budete potřebovat

| Nástroj | Co k němu | Poznámka |
|---|---|---|
| **Claude Code** | placené předplatné Claude | aplikace Claude (desktop) nebo terminál, nejvíc vyzkoušené |
| **Codex** | předplatné ChatGPT s přístupem ke Codexu | aplikace Codex nebo terminál |
| GitHub Copilot, Cursor | jejich předplatné | fungují přes `AGENTS.md` |

Na firemním počítači použijte nástroj, který máte v práci schválený. Programovat ani nic instalovat nemusíte.

**Máte jen chat** (ChatGPT, Claude, Copilot)? Použijte [lehkou verzi pro chat](prompt/ai-kontext-chat.md): tahák projektu za pět minut.

## Jak začít

1. **Stáhněte si sadu:** zelené tlačítko **Code → Download ZIP**, nebo **Use this template**, pokud chcete vlastní kopii na GitHubu. Kopii nastavte jako **Private**, budou v ní vaše projekty.
2. **Rozbalte složku** a uložte si ji, kam chcete: na disk nebo do svého cloudu (OneDrive, iCloud, Google Disk). V cloudu ji nastavte jako dostupnou offline.
3. **Otevřete celou složku** v Claude Code nebo Codexu.
4. **Napište „Proveď mě nastavením“.** AI se bude ptát po jedné otázce, založí váš profil a jeden skutečný projekt s tahákem. Nic nezapíše, dokud to neschválíte.

Další den stačí začít větou **„Navážeme, kde jsme skončili.“**

## Co se plní samo

| Co | Kde | Kdo plní |
|---|---|---|
| Složky podle metody PARA | `00_inbox` … `04_archive`, `99_system` | připravené |
| Váš profil a vaše pravidla | `99_system/moje-pravidla.md` | AI, vy schvalujete |
| Tahák každého projektu | `01_projects/<projekt>/00_AI-Context.md` | AI, vy schvalujete |
| Jmenná konvence a metadata | `99_system/jmenna-konvence.md` | připravená |
| Hlavička s metadaty v každém souboru | všechny poznámky a taháky | AI při každém uložení |

## Tři věty, které stačí znát

| Napíšete | AI udělá |
|---|---|
| „Navrhni AI kontext pro …“ | připraví tahák nového projektu |
| „Uzavři práci“ | zapíše do taháku stav, rozhodnutí a další krok |
| „Roztřiď inbox“ | navrhne, kam co patří a jak se to má jmenovat |

Za tím jsou tři skilly ve složce `.claude/skills/` (nastavení, AI kontext, uzavři práci). Jsou to obyčejné textové soubory. Claude Code je načte sám, ostatní nástroje je najdou přes `AGENTS.md`.

## Napojení na Obsidian

Chcete poznámky i graf propojení jako já? Nainstalujte si [Obsidian](https://obsidian.md) a zvolte **Open folder as vault** → vyberte tuhle složku. Nic se nemění, AI dál pracuje se stejnými soubory. Složku `.claude` Obsidian nezobrazuje, to je v pořádku.

## Nová verze sady

Až sadu vylepším, stáhněte si novou verzi a nahraďte jen `AGENTS.md`, `CLAUDE.md` a složku `.claude`. Vaše projekty a `99_system/moje-pravidla.md` zůstanou, jak jsou.

## Zdroj inspirace

Struktura složek vychází z metody **PARA** z knihy Tiaga Forteho *Building a Second Brain*. Napojení na AI (taháky, kontext po vrstvách, pravidla, uzavírání práce) je můj vlastní systém, tady ve zjednodušené verzi.

---

Sada vznikla jako dárek k mé adventní sérii o práci s AI. Celá série začíná [tady na LinkedInu](https://lnkd.in/p/d56HEHiw).

**Barbora Vališová** · AI Transformation Lead  
Verze 1.0 · 24. 12. 2026 · Licence [CC BY 4.0](LICENSE): používejte, upravujte a sdílejte, jen uveďte zdroj.
