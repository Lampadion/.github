[ [ru-RU](docs/repository/ru-RU/SECURITY.md) ]

# Security Policy

## Supported versions

Lampadion is currently under active development and architectural design. At
this stage, security fixes are applied to the main development branch and the
latest pre-release or release builds. Older versions may not receive security
updates.

## Reporting a vulnerability

**Do not report security vulnerabilities in public issues, pull requests, or
discussions.** Public disclosure before a fix is available increases the risk of
exploitation.

When submitting a report, please include:

- a description of the vulnerability and its potential impact (such as privilege
  escalation, unauthorized data access, validation bypasses, or build/extension
  integrity issues);
- the affected components, platforms (Windows, Linux, etc.), and version or
  commit;
- step-by-step reproduction instructions or a minimal test case;
- any suggested mitigations or fixes, if available.

We aim to acknowledge receipt of your report, evaluate the issue, and coordinate
a fix and disclosure timeline. If a report is not confirmed or reflects intended
behavior or a known limitation, we will explain our findings.

## Scope of concern for a system-level input tool

Lampadion hooks keyboard input at the system level and processes character
sequences, layouts, IME-like input modes, user profiles, and extensions/mods.
Key areas of security relevance include:

- **System input interception and injection:** proper isolation of
  platform-specific backends and preventing unintended key synthesis, stuck
  modifiers, or conflicts with security boundaries.
- **Parsing of data, schemas, and sequences:** resilience of `.ron`, `.ftl`,
  composition sequence, and input rule parsers against malformed or untrusted
  inputs (including fuzz testing via `cargo-fuzz`).
- **Extensions and user profiles:** trust boundaries for mods, configurations,
  and packaged extensions so third-party data and scripts do not trigger
  unintended behavior outside their expected sandbox.
- **Supply chain and artifact integrity:** dependency auditing (`cargo-audit`,
  `cargo-deny`), embedded dependency metadata (`cargo-auditable`), software bill
  of materials (`cargo-cyclonedx` / `<bin>.cdx.json`), third-party license
  reports (`cargo-about` / `THIRD_PARTY_LICENSES.html`), and
  [REUSE](https://reuse.software/) compliance.

## What should not be reported as a security vulnerability

- Requests for assistance with game cheats, anti-cheat or security
  circumvention, or automation that violates the rules of third-party services.
- False positives from antivirus or anti-cheat software triggered solely by
  system-level keyboard hooking—please report these as compatibility issues with
  details about your environment and the target software's rules.
- Violations of community rules in project spaces—use the private moderation
  channels described in [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) instead.

## Related documents and license

The rights to use, modify, and distribute Lampadion's source code are governed
by the [Mozilla Public License 2.0](https://www.mozilla.org/en-US/MPL/2.0/)
(`MPL-2.0`), and warranty disclaimers are set out in the license and in
[TERMS_OF_USE.md](TERMS_OF_USE.md). See also [CONTRIBUTING.md](CONTRIBUTING.md)
and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
