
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
  <img width="545" height="82" alt="image" src="https://github.com/user-attachments/assets/b0b0232d-fe89-4523-b57f-35b2252fdec2" />

- Command-line help
<img width="515" height="207" alt="image" src="https://github.com/user-attachments/assets/460276e2-c013-47b9-b50d-8c46ae636857" />

- Log classification results
<img width="558" height="139" alt="image" src="https://github.com/user-attachments/assets/fd1f9b3c-13ff-4ee3-a3f1-68b0b8448f03" />

- CSV output and detection rule
  <img width="558" height="222" alt="image" src="https://github.com/user-attachments/assets/561914a2-2f85-4d55-8ed3-0b2b935875f6" />
<img width="540" height="461" alt="image" src="https://github.com/user-attachments/assets/4bc2afe6-2f8b-475b-ab94-8e31dbdc1832" />

- Unit test results
  <img width="541" height="130" alt="image" src="https://github.com/user-attachments/assets/009363a0-1ee1-4cff-b1e3-6a3c7676695c" />

- Semgrep security scan
<img width="528" height="505" alt="image" src="https://github.com/user-attachments/assets/d02ee3a9-c93a-4e9b-8630-ce188a606f84" />

## Reflection and Future Improvements

LogHawk helps automate security log triage by identifying potentially suspicious and malicious activity, providing explanations, and generating detection rules.

In the future, I would improve the tool by testing it against larger and more diverse security log datasets, improving classification accuracy, and validating generated detection rules before deployment.
 
