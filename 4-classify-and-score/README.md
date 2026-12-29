# 4. Classify and score

`SKILL.md` is an instruction file for an AI assistant. It classifies anonymised tickets with the taxonomy from project 3 and creates an interactive HTML scorecard.

## How to use

1. Start a new chat with an AI assistant that can read files and run Python.
2. Upload `SKILL.md`, the approved taxonomy and the anonymised tickets.
3. Ask the assistant to follow the skill.
4. Use the scorecard to improve the subcategories, then run projects 3 and 4 again.

The ticket file needs an `HR service` column. Its values must match the `Generic Inquiry` column in the taxonomy.

## What the scorecard checks

| Criterion | Target | If the target is missed |
|---|---|---|
| Focus | No subcategory above 25% of tickets | Split the subcategory |
| Coverage | "Other" below 10% | Add a missing subcategory |
| Balance | No subcategory below 2% | Merge or remove the subcategory |
| Classification clarity | "I don't know" below 5% | Improve the definitions |

The overall score is the average of the four criterion scores.

## Sample files

| File | Content |
|---|---|
| `anonymised_tickets_sample.xlsx` | 40 synthetic tickets |
| `classification_results_example.xlsx` | Subcategory, confidence and reason per ticket |
| `taxonomy-scorecard-example.html` | The resulting scorecard |

## Limitations

- The skill does not give an exact formula for the four criterion scores, so they can differ slightly between runs. The example starts each criterion at 10 and applies the skill's subcategory deductions.
- The rules send unmatched tickets to "I don't know" and never to "Other", so coverage currently always scores well. Read it together with classification clarity.
- The sample classifications were written as an illustration. They do not measure how accurate a model is.
