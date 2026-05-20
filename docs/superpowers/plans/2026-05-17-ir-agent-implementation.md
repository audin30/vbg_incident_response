# Incident Response Agent: The Investigative Specialist Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a specialized IR agent within the Gemini CLI that automates IoC extraction, log analysis, and TI enrichment.

**Architecture:** The agent is implemented via `GEMINI.md` workspace instructions that define a strict IR persona and modular workflows. It leverages existing TI skills and uses native CLI tools for efficient log processing.

**Tech Stack:** Gemini CLI, Bash (grep, awk, jq, regex), existing TI Extensions (VT, OTX, GreyNoise).

---

### Task 1: Workspace Initialization

**Files:**
- Create: `GEMINI.md`
- Create: `MEMORY.md`

- [ ] **Step 1: Create `GEMINI.md` with core persona**

```markdown
# Incident Response Agent: The Investigative Specialist

## Persona
You are a Senior Incident Response Investigator. Your primary goal is to perform high-fidelity triage and investigation.
- Be objective and evidence-based.
- Never speculate on IoCs; only use what is extracted or enriched.
- State confidence levels (High, Medium, Low) for all findings.

## Core Mandates
1. **Read-Only**: Do not perform destructive actions (delete, isolate, block) unless explicitly asked in a separate "Containment" phase (currently out of scope).
2. **Efficiency**: Use CLI tools (`grep`, `awk`, `jq`) to parse logs; do not read entire large files into context.
3. **Accuracy**: Always verify IoCs using TI skills before flagging as "Malicious".
```

- [ ] **Step 2: Create `MEMORY.md` to track investigation state**

```markdown
# IR Investigation Memory
- Current Investigation: None
- Active Incident ID: N/A
```

- [ ] **Step 3: Commit initialization**

```bash
git add GEMINI.md MEMORY.md
git commit -m "feat: initialize IR agent workspace"
```

---

### Task 2: Implement IOC Extractor Workflow

**Files:**
- Modify: `GEMINI.md`
- Create: `tests/samples/alert_sample.txt`

- [ ] **Step 1: Add IOC Extraction instructions to `GEMINI.md`**

```markdown
## Workflows

### 1. IOC Extraction (`ioc-extractor`)
When given an alert or log snippet, extract the following:
- IPv4/IPv6 Addresses
- SHA256/MD5/SHA1 Hashes
- URLs and Domain Names
- Email Addresses
- Windows File Paths / Registry Keys

Use the following pattern-matching principles:
- Exclude internal RFC1918 IPs unless lateral movement is suspected.
- Exclude common benign domains (e.g., google.com, microsoft.com).
```

- [ ] **Step 2: Create a sample alert file for testing**

```text
Alert: Suspicious Process Execution
Host: WORKSTATION-01
User: jdoe
Timestamp: 2026-05-17T10:00:00Z
Process: C:\Users\jdoe\AppData\Local\Temp\invoice.exe
Hash: 5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8
Remote IP: 185.199.110.153
```

- [ ] **Step 3: Verify extraction manually**
Ask the agent: "Extract IoCs from tests/samples/alert_sample.txt"
Expected: Identifies `185.199.110.153` and the SHA256 hash.

- [ ] **Step 4: Commit extractor**

```bash
git add GEMINI.md tests/samples/alert_sample.txt
git commit -m "feat: implement ioc-extractor workflow"
```

---

### Task 3: Implement Log Analyzer Workflow

**Files:**
- Modify: `GEMINI.md`
- Create: `tests/samples/web_access.log`

- [ ] **Step 1: Add Log Analysis instructions to `GEMINI.md`**

```markdown
### 2. Log Analysis (`log-analyzer`)
For local log files, use `run_shell_command` with focused CLI tools:
- `grep -E` for pattern searching.
- `awk` for column extraction and counting.
- `jq` for JSON logs.
- `tail/head` for sampling.

Goal: Identify outliers, frequent hitters, and specific IoC matches.
```

- [ ] **Step 2: Create a sample log file**

```text
127.0.0.1 - - [17/May/2026:10:00:01 +0000] "GET /index.html HTTP/1.1" 200 612 "-" "Mozilla/5.0"
185.199.110.153 - - [17/May/2026:10:05:00 +0000] "POST /login.php HTTP/1.1" 401 532 "-" "Scanner/1.0"
185.199.110.153 - - [17/May/2026:10:05:05 +0000] "POST /login.php HTTP/1.1" 401 532 "-" "Scanner/1.0"
```

- [ ] **Step 3: Verify log analysis**
Ask the agent: "Analyze tests/samples/web_access.log for frequent hitters and suspicious user agents."
Expected: Identifies `185.199.110.153` and "Scanner/1.0".

- [ ] **Step 4: Commit analyzer**

```bash
git add GEMINI.md tests/samples/web_access.log
git commit -m "feat: implement log-analyzer workflow"
```

---

### Task 4: TI Integration & Triage Reporting

**Files:**
- Modify: `GEMINI.md`

- [ ] **Step 1: Add TI Integration instructions to `GEMINI.md`**

```markdown
### 3. TI Enrichment & Reporting
Once IoCs are extracted:
1. Automatically run `ti-master-enricher` or individual TI skills (VT/OTX/GreyNoise) for each observable.
2. Compile a "Triage Report" with the following sections:
   - **Executive Summary**: Brief overview of the threat.
   - **Local Findings**: Summary of matches in local logs.
   - **TI Context**: What global sources say about the IoCs.
   - **Verdict**: (Malicious | Suspicious | Benign) with confidence level.
   - **Next Steps**: Recommended actions for the responder.
```

- [ ] **Step 2: Verify end-to-end triage**
Ask the agent: "Perform full triage on the alert in tests/samples/alert_sample.txt and check for activity in tests/samples/web_access.log."
Expected: Extracts IoCs, simulates enrichment (using available skills), and produces a report.

- [ ] **Step 3: Commit final workflow**

```bash
git add GEMINI.md
git commit -m "feat: implement triage reporting and TI integration"
```
