\[ [ru-RU](./README.ru-RU.md) \]

$$ \begin{array}{c} \Large \color{#e2b041}\mathbf{Lampadion} \\
\text{ } \\
\normalsize \mathbf{Extended \ Unicode \ input \ for \ many \ languages \ and
\ purposes} \\
\small \text{A cross-platform input layer between your keyboard and a vast
library of characters} \\
\text{ } \\
\small \text{Ænglisċ sprǣċ | Français | Română | Tiếng Việt | Hànyǔ Pīnyīn … } \\
\small \text{Ελληνική γλώσσα | 𐐔𐐯𐑅𐐨𐑉𐐯𐐻 𐐈𐑊𐑁𐐰𐐺𐐯𐐻 | ᚹᛟᛞᛁᚾᛊ᛫ᚱᚢᚾᛟ … } \\
\small \text{Словѣньскъ ѩꙁыкъ | Қазақ тілі | Рꙋмѫнѣскъ | Аԥсуа бызшәа … } \\
\end{array}
$$

<p align="center">
	<img src="https://img.shields.io/badge/Rust-b7410e?logo=rust" alt="Rust"/>
	<img src="https://img.shields.io/badge/Unicode-5455fe?logo=unicode&logoColor=white" alt="Unicode"/>
	<img src="https://img.shields.io/badge/文_Fluent_Project-grey" alt="Localization: Project Fluent"/>
	<img src="https://img.shields.io/badge/©_MPL--2.0-lightgrey" alt="License MPL-2.0"/>
	<img src="https://img.shields.io/badge/Windows-0078D4?logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0wIDMuNWw5LjktMS40djkuNUgwVjMuNXptMTEuMS0xLjZMMjQgMHYxMS42SDExLjFWMS45ek0wIDEyLjloOS45djkuNUwwIDIxdi04LjF6bTExLjEgMEgyNHYxMS4xTDExLjEgMjIuMlYxMi45eiIvPjwvc3ZnPg==" alt="Windows"/>
	<img src="https://img.shields.io/badge/Linux-F4BC00?logo=linux&logoColor=grey" alt="Linux"/>
	<!-- <img src="https://img.shields.io/badge/Android-9fc137?logo=android&logoColor=white" alt="Android"/> -->
	<!-- <img src="https://img.shields.io/badge/iOS-5fc9f8?logo=apple&logoColor=white" alt="iOS"/> -->
	<!-- <img src="https://img.shields.io/badge/macOS-5fc9f8?logo=apple&logoColor=white" alt="macOS"/> -->
</p>

<p align="center">
🜁🜃🜂🜄🝞🝟🜲🜅🜆🜊🜍🝁🝆🝗🝘🜬🝩⚶⚴☊♉︎☄︎⚲⛤☤⚚☥♕♔♥♣⅍℆⌬⮃⬱⇶‽⁗⅝≋∰∜ …<br>☰☱☲☳☯︎☴☵☶☷
</p>

---

> [!WARNING]
> The Lampadion project is currently in the early stages of development.\
> This is the successor to the
> [DSL KeyPad](https://github.com/Archivum-Marmoreum/DSL-KeyPad) project.

**Lampadion** is a cross-platform application designed to expand the
capabilities of text input. It provides direct keyboard access to thousands of
Unicode characters: Latin, Cyrillic, and Hellenic letters, rare and historical
scripts, as well as special, typographic, mathematical, alchemical, and other
thematic symbols become a natural part of everyday typing, always within reach
while working with text.

There is no longer any need to search for a desired character in external
character maps, online resources, or alternative keyboard layouts — everything
can be entered using the applicationꞌs built-in input mechanisms. With
Lampadion, you can write in numerous languages around the world while switching
only between Russian and English keyboard layouts: French, German, Czech,
Vietnamese, or Old English can all be typed using the standard English US
layout.

## Input Mechanisms

Lampadion employs several input concepts within a unified system:

- **Key Bindings** — direct assignment of characters and sequences to keyboard
  shortcuts.\
  <kbd>Right Alt</kbd> <kbd>+</kbd> <kbd>Key “A”</kbd> <kbd>→</kbd>
  <kbd>Character “Ă”</kbd>
- **Composition** — sequential character input through dedicated composition
  sequences.\
  <kbd>Text “AE”</kbd> <kbd>→</kbd> <kbd>Character “Æ”</kbd>, <kbd>Text
  “TH”</kbd> <kbd>→</kbd> <kbd>Character “Þ”</kbd>, <kbd>Text “ІѦ”</kbd>
  <kbd>→</kbd> <kbd>Character “Ѩ”</kbd>
- **IME** — specialized input systems implementing language-specific and
  script-specific text entry methods.\
  <kbd>Contextual input “tieesng Vieejt”</kbd> <kbd>→</kbd> <kbd>Contextual
  result “tiếng Việt”</kbd>
- **Text Expansion** — automatic substitution of text and dynamically generated
  values using predefined abbreviations.\
  <kbd>Text “:‍date‍:”</kbd> <kbd>→</kbd> <kbd>Current date “DD/MM/YYYY”</kbd>

A separate mention should be made of **Search** — a mechanism for quickly
accessing the catalog. Simply invoke it using a keyboard shortcut and enter a
full or partial name to immediately filter the available entries and
send the desired character to the input field — without switching to a browser,
external character maps, or manually copying and pasting.

<kbd>Query “Rune Algiz”<br/>Query “Rune Eolh”</kbd> <kbd>→</kbd>
<kbd>Result “ᛉ”</kbd>, <kbd>Query “Alchemical Mercury”<br/>Query “Astronomical
Mercury”</kbd> <kbd>→</kbd> <kbd>Result “☿”</kbd>

## Curated Library

<p align="center">
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/Ẳ-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/𝔄-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/🅰-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/Ǽ-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/Œ-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/Ŋ-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/Ⱙ-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/Ꙃ-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/Ꚗ-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/ᛉ-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/𐰌-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/𐠎-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/𐎯-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/𐫚-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/🉡-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/☴-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/ꆛ-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/🜍-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/♅-grey" />
</p>

The central component of Lampadion is its own character library. It does not
replace the complete Unicode reference but coexists with it, providing
additional custom metadata, localized names, tags, relationships, and extended
functionality for a curated selection of characters.

The curated library defines how each character is represented within the system
and how it integrates with all built-in input mechanisms.

The curated library encompasses thousands of characters. In addition to the
categories mentioned above, it includes I Ching and Tai Xuan Jing hexagrams,
astronomical, geomantic, and currency symbols, playing cards, card suits, and
much more.

Notable writing systems include Germanic runes, Glagolitic, Parthian, Samaritan,
Palmyrene, Carian, Old Turkic, Sogdian, and Old Sogdian scripts, as well as the
Nuosu script — and this list is by no means exhaustive.

## Community

- [Code of Conduct](https://github.com/Lampadion/.github/blob/main/CODE_OF_CONDUCT.md)
- [Terms of Use](https://github.com/Lampadion/.github/blob/main/TERMS_OF_USE.md)
- [Contributing](https://github.com/Lampadion/Core/blob/main/CONTRIBUTING.md)
- [Security](https://github.com/Lampadion/Core/blob/main/SECURITY.md)
- [Support](https://github.com/Lampadion/Core/blob/main/SUPPORT.md)

## Organization

Lampadion is an independent project organization under the
[@NKARDAZ](https://github.com/NKARDAZ) umbrella organization, which represents
its creator and serves as the central organization for their projects.

The organization maintains its own repositories, development workflows and
project management structure.

### Project Management

Lampadion follows a two-level project management structure:

- **Portfolio-level management:**
  [Lampadion — Project Overview](https://github.com/NKARDAZ/.github/issues/1)
  tracks the project’s overall status, strategic priorities, current focus and
  major milestones.
- **Project-level management:** Lampadion’s dedicated
  [GitHub Projects](https://github.com/orgs/Lampadion/projects) and repositories
  handle development tasks, features, research, issues and implementation
  milestones.

The portfolio-level entry provides a high-level overview rather than duplicating
the project’s development backlog.
