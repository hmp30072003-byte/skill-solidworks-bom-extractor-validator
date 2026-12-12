---
name: solidworks-bom-extractor-validator
description: "SOLIDWORKS Assembly BOM Extractor & ERP SKU Completeness Validator. Use when the user asks to automate solidworks assembly bom extractor & erp sku completeness validator, run solidworks cad workflows (SldWorks.AssemblyDoc, GetComponents, CustomPropertyManager), or generate validated engineering outputs (bom_rolled_up.csv, bom_audit.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: solidworks_cad
  author: hmp30072003-byte
  version: "1.0.0"
---

# SOLIDWORKS Assembly BOM Extractor & ERP SKU Completeness Validator

## Purpose
Top-level assembly releases stall in procurement when subcomponents lack PartNumber, Material, Revision, or Vendor custom properties.

## Engineering Context
Traverses assembly component trees via GetComponents/CustomPropertyManager (or JSON tree in mock mode) and audits required ERP metadata fields.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `extract_validate_bom.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/extract_validate_bom.py`

| Flag | Description |
| --- | --- |
| `--assembly-json` | CLI parameter for `extract_validate_bom.py` |
| `--required-props` | CLI parameter for `extract_validate_bom.py` |
| `--dry-run` | CLI parameter for `extract_validate_bom.py` |
| `--output` | CLI parameter for `extract_validate_bom.py` |

Example invocation:
```bash
python .agents/skills/solidworks-bom-extractor-validator/scripts/extract_validate_bom.py --input .agents/skills/solidworks-bom-extractor-validator/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `bom_rolled_up.csv`
- `bom_audit.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
