# Incident Response Agent Design: The Investigative Specialist

## Overview
A custom Gemini CLI extension/agent designed to act as an "Investigative Specialist" for incident response. The agent focuses heavily on log analysis, Threat Intelligence (TI) enrichment, and compiling clear, objective triage reports for human responders.

## Architecture
- **Persona**: A dedicated set of instructions (via `gemini.md` or a specific subagent definition) that enforces a strict incident response persona.
- **Constraints**: 
  - Must evaluate evidence objectively.
  - Must never hallucinate Indicators of Compromise (IoCs).
  - Must state confidence levels clearly.
  - Read-only operations for endpoints (no automated destructive remediation actions).

## Components (Skills)

### 1. log-analyzer
- **Purpose**: Safely parse, filter, and summarize local log files (e.g., syslog, web logs, Windows Event Logs).
- **Implementation**: Utilizes safe, non-interactive shell commands (`grep`, `awk`, `jq`) to process files efficiently without loading massive files into LLM context unnecessarily.

### 2. ioc-extractor
- **Purpose**: Identify and extract standardized observables (IPs, hashes, URLs, domains) from unstructured text, alerts, or parsed logs.
- **Implementation**: Regex and pattern-matching focused instructions to ensure high-fidelity extraction.

### 3. Threat Intelligence (TI) Integration
- **Purpose**: Enrich extracted IoCs with global threat context.
- **Implementation**: Natively hooks into existing TI skills within the environment:
  - `ti-master-enricher`
  - `virustotal-checker`
  - `alienvault-otx`

## Data Flow (Workflow)
1. **Ingest**: The user provides an alert snippet or points the agent to a local log file.
2. **Extract**: The agent uses the `ioc-extractor` to pull out all relevant observables.
3. **Enrich**: The agent automatically invokes the necessary TI integrations to gather context on the extracted IoCs.
4. **Report**: The agent correlates the local log events with the global TI findings, producing a cohesive "Triage Report" that highlights malicious indicators, potential lateral movement, and recommended next steps for the human responder.

## Testing & Validation
- Test extraction against sample alerts with known IoCs.
- Test log parsing against sample (benign and malicious) log structures.
- Ensure TI skills are correctly invoked and output is parsed accurately.