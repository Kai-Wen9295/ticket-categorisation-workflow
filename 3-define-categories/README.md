# 3. Define categories

`SKILL.md` is an instruction file for an AI assistant. It turns the subcategories from project 2 into a taxonomy with clear rules.

## How to use

1. Start a new chat with an AI assistant that can read files and run Python.
2. Upload `SKILL.md` and your completed Excel file from project 2.
3. Ask the assistant to follow the skill.
4. Review the subcategories one at a time. Sign off each one or ask for changes.
5. Save the final Excel file for [project 4](../4-classify-and-score).

## What it adds

For each subcategory, the assistant drafts three fields:

| Field | Purpose |
|---|---|
| Subcategory Definition | One sentence that names the issue |
| Assign when | Signals in a ticket that point to this subcategory |
| Do not assign when | Near misses, and which subcategory they belong to instead |

The final file is only created once every subcategory is signed off. See `sample/category_output_example.xlsx` for an example.
