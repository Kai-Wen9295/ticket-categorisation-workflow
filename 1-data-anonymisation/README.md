# 1. Data anonymisation

This notebook redacts personal data from ticket text and translates non-English tickets into English. It uses a local model (Gemma 2 9B through Ollama), so the ticket text stays on your computer.

## How to run

1. Install [Ollama](https://ollama.com) and run `ollama pull gemma2:9b`.
2. Open `Data_Anonymisation.ipynb`. It uses `sample/raw_tickets_sample.xlsx` by default. For your own export, put the file in a `data/` folder and change `file_path`.
3. Run all cells. The result is saved as `final_anonymized_data.csv`.
4. Review the output by hand before you share it.

The input needs the columns `Number`, `Assignment group`, `Opened`, `Description.` and `Worknotes`. Before project 4, add an `HR service` column with the broad category of each ticket.

## How it works

- The model replaces names, departments, locations and IDs with placeholders such as `[NAME]`.
- Fixed rules then mask email addresses, ticket numbers, position codes and long numbers that the model missed.
- Ticket numbers are replaced with neutral IDs (`T001`, `T002`, and so on).
- If a request fails, the text becomes `[ANONYMISATION FAILED]`. The original text is never written to the output.
- Progress is saved after every row. The last code cell deletes earlier output and starts again, so skip its "delete old outputs" part if you want to resume.

## Limitations

The model can miss names and places, and the fixed rules do not catch those. It also does not remove sensitive topics such as health or family situations. Manual review is therefore a required step.

It is slow on a normal laptop: 100 tickets took about 5.5 hours.
