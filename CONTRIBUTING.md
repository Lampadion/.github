[ [ru-RU](docs/repository/ru-RU/CONTRIBUTING.md) ]

# Contributing to Lampadion

Thank you for your interest in Lampadion. This guide covers licensing of
contributions, issue reporting, data and localization conventions, and the tools
used for development, building, and releasing.

## Licensing of contributions

Lampadion is licensed under the
[Mozilla Public License 2.0](https://www.mozilla.org/en-US/MPL/2.0/) (SPDX
identifier `MPL-2.0`).

### Default: MPL-2.0

By submitting a contribution, you agree to license it under `MPL-2.0`, under the
same terms as the rest of the project. You retain ownership of your contribution
and confirm that you have the legal right to submit it under these terms.

### Contributing under a different license

If your contribution must remain under a different license (for example, because
it includes third-party code or data), the following applies:

1. The proposed license must be compatible with `MPL-2.0` and the project’s
   licensing requirements. The maintainers evaluate compatibility and approve
   exceptions on a case-by-case basis.
2. State the license explicitly in the description of your pull request.
3. Record it in the REUSE metadata, either in the file headers or in
   `REUSE.toml`, by adding **new** entries for your files with paths relative to
   `REUSE.toml`. Do not change entries that cover other files.
4. Add the corresponding license text to the `LICENSES/` directory. The
   `reuse download <SPDX-ID>` command does this for most licenses.

```toml
[[annotations]]
path = ["data/characters/example/**", "assets/graphics/example.svg"]
SPDX-FileCopyrightText = "2026 Your Name"
SPDX-License-Identifier = "MIT"
```

### File headers

Where the file format allows comments, new files should include an SPDX header:

```rust
// SPDX-FileCopyrightText: 2026 Your Name
// SPDX-License-Identifier: MPL-2.0
```

Preserve existing copyright notices. Add additional copyright notices when
required to identify new copyrightable contributions. Do not replace or remove
existing notices.

Files that cannot contain comments, such as images and fonts, must be covered by
an entry in `REUSE.toml` instead.

The `reuse lint` check described below must pass.

## Generative AI and AI-assisted contributions

Lampadion permits the use of generative AI as a development aid, but a
contribution must remain the work of a responsible human contributor. AI tools
do not replace the contributor's understanding, judgement, or responsibility.

- **AI-assisted development is permitted.** Contributors may use AI tools to
  explore approaches, discuss architecture, generate or revise code, write tests
  and documentation, and assist with other development tasks.
- **Understand and review your contributions.** You are responsible for every
  change you submit, regardless of how it was produced. You must understand the
  code, review it critically, verify that it fits the project's architecture and
  conventions, and test it appropriately. Be prepared to explain your
  implementation and the reasoning behind it.
- **Unreviewed, autonomous code generation (“Vibecoding”) is not accepted.**
  Submitting code produced by an AI system without meaningful human direction,
  understanding, and review is not an acceptable contribution. Merely prompting
  a model, accepting its output, and submitting the result does not meet the
  project's contribution standards.
- **Verify AI-provided information.** Treat generated code, explanations,
  citations, and recommendations as untrusted until independently checked.
  Contributors must verify factual claims, external sources, dependencies, and
  licensing compatibility rather than relying on an AI tool's assurances.
- **No AI-generated media.** Media assets created using generative AI, including
  illustrations, graphics, audio, and video, are not accepted as project
  contributions.

The contributor remains responsible for the legality, quality, security,
correctness, and maintainability of every submitted contribution. AI assistance
does not transfer that responsibility to the tool or its provider.

## Issues

Issues are used for bug reports, proposals, technical investigations, data
questions, and discussions around architecture, schemas, or environments.

### Before opening an issue

- Search existing issues and open pull requests first to see if the topic is
  already covered or in progress.
- Pick the issue type that best fits the work so tasks are easier to triage and
  maintain.
- Follow the [Code of Conduct](CODE_OF_CONDUCT.md). Disagreements over spelling,
  language names, or character sets are settled through sources and standards
  rather than judgements about communities or languages.

### Issue types

- **Bug:** An unexpected problem or incorrect behavior.
- **Feature:** A request or idea for new functionality, an input domain, a mode,
  or a capability.
- **Enhancement:** An improvement or extension of existing functionality.
- **Research:** An investigation or technical exploration to evaluate
  approaches, technologies, formats, or solutions.
- **Refactoring:** Restructuring or improving existing code or schemas without
  changing externally observable behavior.
- **Maintenance:** Routine technical upkeep, including dependency updates,
  repository infrastructure maintenance, and compatibility adjustments.
- **Compatibility:** Ensuring correct operation across supported platforms,
  environments, versions, and external dependencies or standards.
- **Task:** A specific piece of work that does not fall under the other types.

### What to include

- For **Bug** reports (and **Compatibility** issues where applicable), provide
  enough information to reproduce the problem: OS and environment details,
  version or commit, reproduction steps, and expected versus actual behavior.
  For issues involving character entry, layouts, Compose, or IME modes, also
  include the target character or sequence, keys pressed, active layout or mode,
  and a reference or standard when reporting an incorrect rule or character.
- For **Feature**, **Enhancement**, **Research**, **Refactoring**,
  **Maintenance**, and **Task**, describe the goal, context, and expected
  outcome. For new input domains, IME modes, RON schema changes, extension
  formats, or major architectural changes, open an issue to discuss the approach
  before working on a large pull request.

### What not to post in issues

- **Do not report security vulnerabilities in public issues.** Follow the
  instructions in [SECURITY.md](SECURITY.md).
- **Do not ask for help with game cheats, anti-cheat or security circumvention,
  or automation that violates third-party service rules.** Such requests may be
  closed without support in accordance with the [Terms of Use](TERMS_OF_USE.md)
  and the [Code of Conduct](CODE_OF_CONDUCT.md).
- **Do not use issues to report Code of Conduct violations.** Use the private
  reporting channels described in [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Data, schemas, layouts, and localization

In Lampadion, character sets, entries, layouts, input rules, and localization
are largely data-driven rather than hardcoded into the core logic.

### Character sets and entries (`RON`)

- Define character sets (`CharacterSet`), entries (`CharacterEntry`),
  context-specific derived entries (`PhantomEntry` using `of` and `overrides`),
  and expanded or grouped definitions such as `MatrixEntry` and `GroupEntry` in
  RON.
- Declare identifier schemas in `id_schema.schemas` on the parent `CharacterSet`
  and select them on entries via `id_schema`. Keep `RegistryStrID` and
  `DeclarativeID` values consistent with the active schema.
- Do not duplicate facts already provided by Unicode and ICU (such as official
  names, categories, scripts, blocks, or case mappings).
- Express structural relationships between characters (`VariationOf`,
  `DerivedFrom`, `ComposedFrom`, `EquivalentTo`, `RelatedTo`) through
  `relations` and declarative identifier segments without introducing cycles.
- Discuss changes to set schemas or override/patch semantics in an issue before
  opening a large pull request.

### Layouts, Compose, and IME modes

- Keep system layouts, Lampadion virtual layouts, physical or logical keys
  (`Key(...)`), modifiers, and produced text distinct.
- Place bindings and sequences under the appropriate `Mode(...)` (`Default`,
  `Domain(...)`, `IME(...)`, `Compose`). For `Compose` and `IME` modes, verify
  behavior across incremental keystrokes, sequence boundaries, case rules, and
  `display_sequence` when the GUI representation differs from the input
  sequence.

### Localization (`.ftl`)

- Place localized names, domain metadata (`DOMAIN-label`, `DOMAIN-description`),
  naming patterns (`default-pattern-*`, `NAMESPACE-pattern-*`), and entry
  overrides in Project Fluent (`.ftl`) files.
- Prefer naming patterns and identifier segment variables (`$case`, `$type`,
  `$name`, and other schema segments) where applicable, using `ENTRY-IDENTIFIER`
  and `NAMESPACE-ENTRY-IDENTIFIER` entries (along with `.preview`, `.tag`, and
  `.meaning` attributes) for overrides and context-specific details.
- Keep message keys, attributes, segment variables, and helpers such as
  `CAPITALIZE()` and `-adj-sk()` consistent across locales.

### Sources and checks before submitting

- Base data and rules on authoritative sources—such as Unicode standards, script
  specifications, grammars, dictionaries, and established conventions—following
  the guidance on orthography and sensitive symbols in
  [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
- Cover new files with REUSE metadata (SPDX headers or entries in `REUSE.toml`)
  so `reuse lint` passes.
- Run the repository tests and validation checks for schemas, data, and
  localization before submitting a pull request.

## Development, build and release tooling

Besides the Rust toolchain, the project uses several additional tools. They deal
with license compliance, dependency checks, a software bill of materials and
cross-compilation. Some of them run automatically as part of the application
build, the others you run yourself.

### Overview

| Tool | What it is for | Part of the build `xtask` |
|---|---|---|
| [REUSE](https://reuse.software/) | License and copyright information of every file | No |
| [cargo-deny](https://github.com/EmbarkStudios/cargo-deny) | Dependency policy: licenses, bans, sources, advisories | No |
| [cargo-fuzz](https://github.com/rust-fuzz/cargo-fuzz) | Fuzz testing | No |
| [cargo-audit](https://github.com/rustsec/rustsec/tree/main/cargo-audit) | Known vulnerabilities in dependencies | Yes |
| [cargo-about](https://github.com/EmbarkStudios/cargo-about) | Third-party license notices | Yes |
| [cargo-auditable](https://github.com/rust-secure-code/cargo-auditable) | Dependency list embedded in binaries | Yes |
| [cargo-cyclonedx](https://github.com/CycloneDX/cyclonedx-rust-cargo) | Software bill of materials (SBOM) | Yes |
| [cargo-zigbuild](https://github.com/rust-cross/cargo-zigbuild) | Cross-compilation | Yes, optional |

`cargo-auditable` and `cargo-cyclonedx` are required for every build.
`cargo-zigbuild` is needed only if you cross-compile.

### Licensing: REUSE

[REUSE](https://reuse.software/) is a specification from the Free Software
Foundation Europe for stating copyright and license information for every file
in a machine-readable way. Its reference tool,
[`reuse`](https://github.com/fsfe/reuse-tool), checks the repository:

```sh
reuse lint
```

New files should carry the required information (see
[Licensing of contributions](#licensing-of-contributions)), and `reuse lint`
should pass before you submit changes.

### Dependencies and supply chain

**cargo-audit.** Checks `Cargo.lock` against the
[RustSec Advisory Database](https://rustsec.org/) and reports dependencies with
known vulnerabilities. It can also scan a built binary, which works for binaries
produced with `cargo-auditable` (see below).

**cargo-deny.** Enforces a dependency policy described in `deny.toml`: allowed
licenses, banned or duplicated crates, permitted sources and security
advisories. Run it yourself before submitting a change that adds or updates
dependencies:

```sh
cargo deny check
```

**cargo-about.** Generates a report of the licenses of all third-party
dependencies from templates and a configuration file. The report is used to ship
the required license notices with a release.

### Build artifacts

**cargo-auditable.** Embeds the list of dependencies into the compiled binary.
This lets anyone, including the user who received a release, check which
versions are inside it, for example with `cargo audit bin <path-to-binary>`. All
builds are made with it.

**cargo-cyclonedx.** Generates a software bill of materials in the
[CycloneDX](https://cyclonedx.org/) format. The build uses it with JSON output
describing the binaries:

```sh
cargo cyclonedx --format json --describe binaries
```

### Cross-compilation

**cargo-zigbuild.** Uses [Zig](https://ziglang.org/) as the linker, so a target
for another operating system or architecture can be built without setting up a
full cross toolchain. Zig must be installed. This tool is optional: you only
need it to build for a platform other than the one you are working on.

### Testing

**cargo-fuzz.** Runs fuzz tests based on libFuzzer. It is useful for the parts
of Lampadion that parse data and match input, such as data file loading and
sequence matching. It needs a nightly toolchain:

```sh
cargo +nightly fuzz run <target>
```

### The build `xtask`

The application build is driven by an
[`xtask`](https://github.com/matklad/cargo-xtask), a Rust program inside the
repository used instead of shell scripts. `cargo-audit`, `cargo-about`,
`cargo-auditable`, `cargo-cyclonedx` and `cargo-zigbuild` are invoked from it as
parts of one build process, so you normally do not run them by hand.

### Installing the tools

```sh
cargo install --locked cargo-audit cargo-about cargo-deny cargo-fuzz cargo-auditable cargo-cyclonedx cargo-zigbuild
pipx install reuse
```
