# Contributing to Lampadion

Thank you for your interest in Lampadion. The project is in early development, so this guide is a draft and will grow over time. For now it covers licensing of contributions and the tools used for development, building and releasing.

## Licensing of contributions

Lampadion is licensed under the [Mozilla Public License 2.0](https://www.mozilla.org/en-US/MPL/2.0/) (SPDX identifier `MPL-2.0`).

### Default: MPL-2.0

By submitting a contribution, you agree to license it under `MPL-2.0`, under the same terms as the rest of the project. You retain ownership of your contribution and confirm that you have the legal right to submit it under these terms.

### Contributing under a different license

If your contribution must remain under a different license (for example, because it includes third-party code or data), the following applies:

1. The proposed license must be compatible with `MPL-2.0` and the project's licensing requirements. The maintainers evaluate compatibility and approve exceptions on a case-by-case basis.
2. State the license explicitly in the description of your pull request.
3. Record it in the REUSE metadata, either in the file headers or in `REUSE.toml`, by adding **new** entries for your files with paths relative to `REUSE.toml`. Do not change entries that cover other files.
4. Add the corresponding license text to the `LICENSES/` directory. The `reuse download <SPDX-ID>` command does this for most licenses.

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

Preserve existing copyright notices. Add additional copyright notices when required to identify new copyrightable contributions. Do not replace or remove existing notices.

Files that cannot contain comments, such as images and fonts, must be covered by an entry in `REUSE.toml` instead.

The `reuse lint` check described below must pass.

## Development, build and release tooling

Besides the Rust toolchain, the project uses several additional tools. They deal with license compliance, dependency checks, a software bill of materials and cross-compilation. Some of them run automatically as part of the application build, the others you run yourself.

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

`cargo-auditable` and `cargo-cyclonedx` are required for every build. `cargo-zigbuild` is needed only if you cross-compile.

### Licensing: REUSE

[REUSE](https://reuse.software/) is a specification from the Free Software Foundation Europe for stating copyright and license information for every file in a machine-readable way. Its reference tool, [`reuse`](https://github.com/fsfe/reuse-tool), checks the repository:

```sh
reuse lint
```

New files should carry the required information (see [Licensing of contributions](#licensing-of-contributions)), and `reuse lint` should pass before you submit changes.

### Dependencies and supply chain

**cargo-audit.** Checks `Cargo.lock` against the [RustSec Advisory Database](https://rustsec.org/) and reports dependencies with known vulnerabilities. It can also scan a built binary, which works for binaries produced with `cargo-auditable` (see below).

**cargo-deny.** Enforces a dependency policy described in `deny.toml`: allowed licenses, banned or duplicated crates, permitted sources and security advisories. Run it yourself before submitting a change that adds or updates dependencies:

```sh
cargo deny check
```

**cargo-about.** Generates a report of the licenses of all third-party dependencies from templates and a configuration file. The report is used to ship the required license notices with a release.

### Build artifacts

**cargo-auditable.** Embeds the list of dependencies into the compiled binary. This lets anyone, including the user who received a release, check which versions are inside it, for example with `cargo audit bin <path-to-binary>`. All builds are made with it.

**cargo-cyclonedx.** Generates a software bill of materials in the [CycloneDX](https://cyclonedx.org/) format. The build uses it with JSON output describing the binaries:

```sh
cargo cyclonedx --format json --describe binaries
```

### Cross-compilation

**cargo-zigbuild.** Uses [Zig](https://ziglang.org/) as the linker, so a target for another operating system or architecture can be built without setting up a full cross toolchain. Zig must be installed. This tool is optional: you only need it to build for a platform other than the one you are working on.

### Testing

**cargo-fuzz.** Runs fuzz tests based on libFuzzer. It is useful for the parts of Lampadion that parse data and match input, such as data file loading and sequence matching. It needs a nightly toolchain:

```sh
cargo +nightly fuzz run <target>
```

### The build `xtask`

The application build is driven by an [`xtask`](https://github.com/matklad/cargo-xtask), a Rust program inside the repository used instead of shell scripts. `cargo-audit`, `cargo-about`, `cargo-auditable`, `cargo-cyclonedx` and `cargo-zigbuild` are invoked from it as parts of one build process, so you normally do not run them by hand.

### Installing the tools

```sh
cargo install --locked cargo-audit cargo-about cargo-deny cargo-fuzz cargo-auditable cargo-cyclonedx cargo-zigbuild
pipx install reuse
```
