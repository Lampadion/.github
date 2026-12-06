<h1 align="center">Lampadion</h1>

<p align="center">
	Extended Unicode input for many languages and purposes
</p>

<p align="center">
	<img src="https://img.shields.io/badge/status-early_development-orange" alt="Status: early development"/>
	<img src="https://img.shields.io/badge/core-Rust-b7410e?logo=rust" alt="Core: Rust"/>
	<img src="https://img.shields.io/badge/platform-Windows_|_Linux-blue" alt="Platforms: Windows, Linux"/>
</p>

---

Lampadion is a cross-platform input layer that sits between your keyboard and your applications. It lets you type characters an ordinary keyboard cannot produce: diacritics, letters of historical scripts, phonetic symbols, mathematical alphabets and thousands of others.

Ænglisċ sprǣċ · Français · Română · Tiếng Việt · Hànyǔ Pīnyīn · Ελληνική γλώσσα · Словѣньскъ ѩꙁыкъ · Қазақ тілі · ᚹᛟᛞᛁᚾᛊ᛫ᚱᚢᚾᛟ · 𐐔𐐯𐑅𐐨𐑉𐐯𐐻

## What it can do

- **Key bindings per layout set.** The same gesture can give different results in Latin and Cyrillic layouts, with left and right modifiers treated separately.
- **Compose.** Type a sequence, get a character: `AE` → `Æ`, `TH` → `Þ`, `ІѦ` → `Ѩ`, `ⰦⰤ` → `Ⱙ`.
- **Unicode composition.** A base character plus a combining mark becomes a precomposed character where one exists (`A` + acute → `Á`), and stays a sequence where it does not.
- **Input modes for scripts.** Runic, Glagolitic, Old Turkic, Phoenician, Deseret, IPA and many more are planned.
- **Language-specific modes.** Telex/VNI-style input for Vietnamese, Jarai and Hànyǔ Pīnyīn.
- **Glyph variations.** `A` → `ᴬ` `𝐀` `𝔄` `𝕬` `Ⓐ` `🅰` and so on.
- **Several representations.** The character itself, an HTML entity, a numeric reference or a $\LaTeX$ command.
- **Symbol search.** Find a character by a full name or an abbreviation: `oe tur str` → `ꭂ`.
- **Custom layouts and extensions.** Your own bindings, sequences, keyboard layouts and mods.


## Status

Lampadion is in early development. The architecture and the character database format are still being designed, so there is no stable release yet.

## Community

- [Code of Conduct](https://github.com/Lampadion/.github/blob/main/CODE_OF_CONDUCT.md)
- [Terms of Use](https://github.com/Lampadion/.github/blob/main/TERMS_OF_USE.md)
- [Contributing](https://github.com/Lampadion/Core/blob/main/CONTRIBUTING.md)
- [Security](https://github.com/Lampadion/Core/blob/main/SECURITY.md)
- [Support](https://github.com/Lampadion/Core/blob/main/SUPPORT.md)

## Organization

Lampadion is an independent project organization under [@NKARDAZ](https://github.com/NKARDAZ), which serves as the parent organization for a broader portfolio of software projects.

The organization maintains its own repositories, development workflows and project management structure while remaining part of the NKARDAZ ecosystem.

### Project Management

Lampadion is part of the **NKARDAZ Development Portfolio**.

- **Portfolio-level management:** [Lampadion — Project Overview](https://github.com/NKARDAZ/.github/issues/1) tracks the project’s overall status, strategic priorities, current focus and major milestones.
- **Project-level management:** Lampadion’s dedicated [GitHub Projects](https://github.com/orgs/Lampadion/projects) and repositories manage development tasks, features, research, issues and implementation milestones.

The portfolio-level entry provides a high-level overview of the project rather than duplicating its development backlog.
