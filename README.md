# AISKILL-coreyhaines31_marketingskills-COPYWRITING

**Copywriting** — When the user wants to write, rewrite, or improve marketing copy for any page — including homepage, landing pages, pricing pages, feature pages, about pages, or product pages. Upgraded from a skill originally authored by @coreyhaines31 on GitHub.

Writes marketing copy -- homepages, landing pages, pricing pages, feature pages --
designed to be clear and drive one specific action, built around a small set of hard
rules: clarity over cleverness, benefits over bare features, specificity over vague
claims ("cut weekly reporting from 4 hours to 15 minutes," not "save time"), and
customer language mirrored from reviews and support tickets rather than company jargon.
Each page section is built to advance exactly one argument, not several at once.

Reach for this whenever new marketing copy needs writing from a blank page, or existing
copy needs restructuring around a single clear action rather than several competing
ones.

Converted from Corey Haines' marketingskills collection under an MIT license, verified
against the Cup and Ring Registry -- its content is unmodified from the original author's
instructions beyond the mechanical .aiskill packaging conversion.

| | |
|---|---|
| Version | `1.0.0` |
| License | `MIT` |
| Author | Xamtastic |
| Homepage | https://openaiskillpackage.com/ |
| Spec | [Open AI Skill Package Specification](https://openaiskillpackage.com/) |

---

## What This Skill Does

When the user wants to write, rewrite, or improve marketing copy for any page — including homepage, landing pages, pricing pages, feature pages, about pages, or product pages. Upgraded from a skill originally authored by @coreyhaines31 on GitHub. Upgraded from a skill originally authored by [@coreyhaines31](https://github.com/coreyhaines31) on GitHub — see **Origin** below for the full provenance trail.

---

## Prerequisites

None -- this is a pure-instructional skill. No scripts, no runtime dependencies.

---

## Quick Start

1. Download `COPYWRITING-1.0.0.aiskill` from the [Releases](https://github.com/Xamtastic/AISKILL-coreyhaines31_marketingskills-COPYWRITING/releases) page
2. Give your AI agent the following prompt:

```
Using the Skill Package at /path/to/COPYWRITING-1.0.0.aiskill,
[describe what you want the skill to do]
```

---

## Skill Archive Contents

```
COPYWRITING-1.0.0.aiskill  (ZIP archive)
├── manifest.yaml          # identity & metadata
├── SYSTEM.md               # verification protocol (invariant)
├── SKILL.md               # AI entry point — execution instructions
├── README.md              # this file — byte-identical to the repo-root copy
├── CHANGELOG.md           # version history
├── LICENSE.txt            # original author's license, preserved
├── checksums.yaml         # SHA-256 integrity hashes
└── assets/
    ├── references/

```

---

## Origin

This package is a **converted** skill — not originally authored for the `.aiskill` format. Converted per the `.aiskill` v2.3.0 spec's [provenance rules](https://openaiskillpackage.com/#provenance):

- **Original repository:** [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)
- **Original skill path:** `skills/copywriting`
- **Converted:** 2026-07-11
- **Original license:** MIT (preserved unchanged, not re-licensed)

The `.aiskill`-specific files (`manifest.yaml`, `SYSTEM.md`, this README's packaging sections, `checksums.yaml`) were added during conversion. The skill's actual instructions (`SKILL.md`) and reference material are the original author's content, unmodified beyond format conversion (YAML frontmatter → `manifest.yaml`, directory renames per `manifest.yaml`'s `source_*` fields, and `assets/`-prefixed path references).

---

## Development Workflow

To modify and repackage this skill:

```bash
# 1. Clone the source
git clone https://github.com/Xamtastic/AISKILL-coreyhaines31_marketingskills-COPYWRITING.git
cd AISKILL-coreyhaines31_marketingskills-COPYWRITING

# 2. Edit skill files in skill/
#    - skill/SKILL.md       — execution instructions
#    - skill/assets/        — scripts, references, templates

# 3. Run tests, if any (must pass before packaging)
python3 -m pytest skill/assets/tests/ -v

# 4. Package
python3 skill/assets/scripts/pack.py \
  --skill-dir skill/ \
  --dist-dir dist/

# 5. Bump version in skill/manifest.yaml, update skill/CHANGELOG.md

# 6. Commit, tag, and release
git add -A
git commit -m "feat: COPYWRITING v[NEW-VERSION]"
git push origin main
git tag v[NEW-VERSION]
git push origin v[NEW-VERSION]
gh release create v[NEW-VERSION] dist/COPYWRITING-[NEW-VERSION].aiskill \
  --title "v[NEW-VERSION]" --notes "..."
```

---

## Version History

See [CHANGELOG.md](CHANGELOG.md) for the full version history.

---

## License

MIT — original license from [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills), preserved unchanged. See [LICENSE](LICENSE).

---

## Contact

**Xamtastic**
For questions or issues with this conversion, open an issue on [GitHub](https://github.com/Xamtastic/AISKILL-coreyhaines31_marketingskills-COPYWRITING). For questions about the original skill content, see the [original repository](https://github.com/coreyhaines31/marketingskills).
