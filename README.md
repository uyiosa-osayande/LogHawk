# LogHawk

LogHawk is a Python tool I built in Jupyter for my Advanced Scripting lab. It uses Qwen Coder to review Windows Security events and give each one a label (`BENIGN`, `SUSPICIOUS`, or `MALICIOUS`) and a one-sentence explanation.

## How it works

1. The notebook reads up to 20 events from a Windows Security log exported as a CSV.
2. It sends each event to Qwen Coder and asks for a label and a reason in a fixed format.
3. If the label is missing or unrecognized, the tool uses `UNKNOWN`.
4. The notebook writes the results to a Markdown report.

## Repository files

- [Lab5.ipynb](Lab5.ipynb) — The notebook containing the classifier and report generator.
- [assessment.md](assessment.md) — The results from my 20-event test, with raw log entries removed for privacy.

## Run it

Open `Lab5.ipynb` in Jupyter, enter the model server’s base URL in the connection cell, and provide your API key when prompted. Place your exported Windows Security log in the same folder as the notebook and name it `security_log.csv`. Run the cells from top to bottom to generate a report.

## What I learned

I learned how to connect a Python notebook to a model API, ask for a response my code can parse, and handle unexpected labels. LogHawk’s classifications help prioritize events for review. An analyst still needs to check the surrounding activity before drawing a conclusion.
