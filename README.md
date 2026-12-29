# Ticket categorisation workflow

HR service tickets often land in one broad category, such as "Pay and Benefits Questions". That category tells you who should handle the ticket, but not what employees are asking about. This project is a four-step workflow that uses LLMs to design clear subcategories, classify tickets into them, and measure how well the subcategories work.

## Projects

Each step is its own project, with its own README, skills and sample files.

| # | Project | What it does | Input | Output |
|---|---|---|---|---|
| 1 | [Data anonymisation](1-data-anonymisation) | Anonymise personal data with a local LLM | Raw ticket export | Anonymised tickets |
| 2 | [Design categories](2-design-categories) | People choose the subcategories related to a HR inquiry in a workshop | Excel template | Subcategories with descriptions |
| 3 | [Define categories](3-define-categories) | An AI skill drafts definitions and assignment rules, and a person signs off each one | Output of step 2 | Approved taxonomy |
| 4 | [Classify and score](4-classify-and-score) | An AI skill classifies the tickets and builds a scorecard | Outputs of step 1 and 3 | Classified tickets and HTML scorecard |

```mermaid
flowchart LR
    A[1. Anonymise tickets] --> D[4. Classify and score]
    B[2. Design categories] --> C[3. Define categories]
    C --> D
    D -->|refine| B
```

The [workflow slides](docs/ticket-categorisation-workflow.pdf) explain each step and can be used to run a workshop. An [editable PowerPoint version](docs/ticket-categorisation-workflow.pptx) is also available.

## Example scorecard

This example uses 40 synthetic tickets. One subcategory is too broad, one is unused, and 10% of tickets could not be classified.

![Example scorecard](docs/scorecard-example.png)

To try the interactive version, download [taxonomy-scorecard-example.html](4-classify-and-score/sample/taxonomy-scorecard-example.html) and open it in a browser.

## Design choices

- **Privacy first.** Anonymisation runs on a local model, so raw tickets are not sent to an online service.
- **People decide.** The AI drafts rules, but a person signs off every subcategory.
- **No guessing.** A ticket that fits several subcategories, or none, is marked "I don't know". These tickets show where the definitions need work.

## Getting started

1. Clone the repository and run `pip install -r requirements.txt`.
2. Follow the project READMEs in order. Projects 3 and 4 need an AI assistant that can read uploaded files and run Python.

## Data

All data in this repository is synthetic. Names, ticket numbers and tickets are invented, and no company data is included.

Please use the tickets data you want to use for input.

## Tools

Python (Polars, openpyxl), Jupyter, Ollama with Gemma 2, AI skills written in Markdown, HTML and JavaScript.
