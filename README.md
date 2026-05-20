# Incident Response Agent: The Investigative Specialist

A specialized agentic workspace for Senior Incident Response Investigators, built on the Gemini CLI. This project transforms the Gemini CLI into a high-fidelity triage and investigation tool that automates IoC extraction, log analysis, and threat intelligence enrichment.

## 🚀 Key Features

- **Objective Persona**: Enforces a strict, evidence-based IR persona that avoids speculation and states confidence levels clearly.
- **Efficient Log Analysis**: Utilizes native CLI tools (`grep`, `awk`, `jq`) for high-speed parsing of local log files without overloading LLM context.
- **Automated IoC Extraction**: Extracts IPs, hashes, domains, and file paths from unstructured text or alerts using high-fidelity pattern matching.
- **TI Integration**: Designed to natively hook into existing threat intelligence skills (`ti-master-enricher`, `virustotal-checker`, `alienvault-otx`).
- **Structured Triage Reports**: Automatically correlates local log events with global threat context to produce cohesive, actionable reports.

## 📁 Project Structure

```text
.
├── GEMINI.md           # Core agent instructions, persona, and workflows
├── MEMORY.md           # State tracking for active investigations
├── README.md           # Project documentation
└── tests/
    └── samples/        # High-fidelity test data (alerts, logs, sample reports)
```

## 🛠️ Usage

### 1. Extract IoCs
Point the agent to an alert or a block of text to identify observables.
> "Extract IoCs from tests/samples/alert_sample.txt"

### 2. Analyze Logs
Use the agent's log-analysis workflow to find frequent hitters or suspicious patterns.
> "Analyze tests/samples/web_access.log for frequent hitters and suspicious user agents."

### 3. Full Triage Report
Combine local evidence with global threat intelligence to generate a final verdict.
> "Perform full triage on the alert in tests/samples/alert_sample.txt and check for activity in tests/samples/web_access.log."

## ⚖️ Core Mandates

1. **Read-Only**: The agent performs investigative tasks only. No destructive or containment actions are taken without explicit separate instruction.
2. **Evidence-Based**: All findings must be backed by extracted IoCs or enriched TI context.
3. **Context Efficient**: Large files are processed using shell commands rather than being read entirely into the LLM context.

## 🧪 Testing

The `tests/samples/` directory contains sample data to verify the agent's performance. You can compare the agent's output against the provided `tests/samples/triage_report.md` benchmark.
