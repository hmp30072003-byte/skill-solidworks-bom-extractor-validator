# SOLIDWORKS Assembly BOM Extractor & ERP SKU Completeness Validator

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**SOLIDWORKS CAD** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
Top-level assembly releases stall in procurement when subcomponents lack PartNumber, Material, Revision, or Vendor custom properties.

## Engineering Context
Traverses assembly component trees via GetComponents/CustomPropertyManager (or JSON tree in mock mode) and audits required ERP metadata fields.

Key integrated APIs and concepts:
- `SldWorks.AssemblyDoc`
- `GetComponents`
- `CustomPropertyManager`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/solidworks-bom-extractor-validator/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/extract_validate_bom.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (SldWorks.AssemblyDoc, GetComponents)"]
    M --> O["Structured Artifacts (bom_rolled_up.csv, bom_audit.json)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/solidworks-bom-extractor-validator` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/solidworks-bom-extractor-validator ~/.gemini/antigravity/skills/solidworks-bom-extractor-validator
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/solidworks-bom-extractor-validator .claude/skills/solidworks-bom-extractor-validator
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/solidworks-bom-extractor-validator ~/.codex/skills/solidworks-bom-extractor-validator
```

## Usage Example

```bash
python .agents/skills/solidworks-bom-extractor-validator/scripts/extract_validate_bom.py --input .agents/skills/solidworks-bom-extractor-validator/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/solidworks-bom-extractor-validator/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/solidworks-bom-extractor-validator/scripts/extract_validate_bom.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/solidworks-bom-extractor-validator/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/solidworks-bom-extractor-validator/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
