
# LogHawk

LogHawk is an AI-powered security log triage command-line tool that helps identify potentially suspicious and malicious activity in security logs. It uses an OpenAI-compatible language model to classify log entries, assign severity levels, explain findings, and generate detection rules.

## Features

- Classifies log entries as BENIGN, SUSPICIOUS, MALICIOUS, or UNKNOWN.
- Assigns severity levels and provides explanations.
- Processes multiple log entries using parallel requests.
- Exports classification results in CSV and JSON formats.
- Generates Sigma, iptables, or regex detection rules.
- Uses hardened prompts to reduce prompt injection risks.
- Supports offline unit testing and automated security scanning.

## Requirements

- Python 3.12 (used for automated testing)
- Dependencies listed in requirements.txt
- Access to an OpenAI-compatible model endpoint
- A valid API key

## Installation

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Configuration

Set your model server URL:

```bash
export QWEN_BASE_URL="https://your-server/v1" 
```

Enter your API key securely:

```bash
read -s QWEN_API_KEY
export QWEN_API_KEY
```

Never hard-code or commit your API key to GitHub.

## Usage

View the available command-line options:

```bash
python logtriage.py --help
```

Run LogHawk against a security log file:

```bash
python logtriage.py --input ssh_auth_log.txt --output results.csv --json results.json --rule sigma --rule-out rule.txt
```

Provide your own log file or use an authorized sample dataset.

## Output Files

| File | Description |
|---|---|
| results.csv | Classification results in CSV format |
| results.json | Structured classification results |
| rule.txt | Generated detection rule |

## Sample Results

During testing, LogHawk assessed 200 SSH authentication log entries.

| Classification | Count | Percentage |
|---|---:|---:|
| BENIGN | 119 | 59.5% |
| SUSPICIOUS | 74 | 37% |
| MALICIOUS | 7 | 3.5% |
| Total | 200 | 100% |

These results represent AI-generated classifications and require human review.

## Unit Testing

Run the offline unit tests:

```bash
python -m pytest
```

The tests use a fake model through dependency injection, so no API key or model server is required.

## Security Analysis

Run Semgrep to scan the Python source code:

```bash
semgrep scan --config auto logtriage.py
```

The local security scan completed successfully with 290 rules and zero findings.

## Continuous Integration

GitHub Actions automatically runs unit tests and Semgrep security scans when changes are pushed to the main branch or a pull request is opened.

## Security Considerations

- API credentials are retrieved from environment variables.
- Log entries are treated as untrusted input.
- Hardened prompts help reduce prompt injection risks.
- Invalid model responses are handled through error-handling mechanisms.
- Sensitive log data should not be submitted to unauthorized model endpoints.
- AI-generated classifications and detection rules should be reviewed before operational use.

## Project Development

LogHawk was developed as part of IS2083 Advanced Scripting at the University of Texas at San Antonio.

The project progressed from notebook-based AI log analysis to a standalone command-line tool with automated testing, static security analysis, and continuous integration.

## License

MIT License — see the LICENSE file for details.
