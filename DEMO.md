
# LogHawk Demo

A short walkthrough of LogHawk running end to end.

## 1. Installation and Configuration

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Configure the model server and securely enter the API key:

```bash
export QWEN_BASE_URL="https://your-server/v1"
read -s QWEN_API_KEY
export QWEN_API_KEY
```

## 2. Command-Line Options

```bash
python logtriage.py --help
```

## 3. Run LogHawk

```bash
python logtriage.py --input ssh_auth_log.txt --output results.csv --json results.json --rule sigma --rule-out rule.txt
```

## 4. Actual Classification Results

LogHawk successfully assessed 200 SSH authentication log entries.

| Classification | Count |
|---|---:|
| BENIGN | 119 |
| SUSPICIOUS | 74 |
| MALICIOUS | 7 |
| Total | 200 |

The program exported the classification results to CSV and JSON files.

To view the generated detection rule:

```bash
cat rule.txt
```

## 5. Unit Testing

```bash
python -m pytest
```

The unit tests use a fake model, allowing the program to be tested without an API key or model server.

## 6. Static Security Analysis

```bash
semgrep scan --config auto logtriage.py
```

The local Semgrep scan completed successfully with 290 rules executed and zero findings.

## Demo Screenshots

- Installation and configuration
- Command-line help
- Log classification results
- CSV output and detection rule
- Unit test results
- Semgrep security scan

## Reflection and Future Improvements

LogHawk helps automate security log triage by identifying potentially suspicious and malicious activity, providing explanations, and generating detection rules.

In the future, I would improve the tool by testing it against larger and more diverse security log datasets, improving classification accuracy, and validating generated detection rules before deployment.
 
