# Prompt Walkthrough: SOLIDWORKS Assembly BOM Extractor & ERP SKU Completeness Validator

## Example User Prompt
> "Use `solidworks-bom-extractor-validator` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `solidworks-bom-extractor-validator` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/solidworks-bom-extractor-validator/scripts/extract_validate_bom.py --input .agents/skills/solidworks-bom-extractor-validator/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
