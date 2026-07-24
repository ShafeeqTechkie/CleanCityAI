# 🛡️ MCP Guardian

### AI Security Gateway for the Model Context Protocol (MCP)

> Real-time interception, threat detection, and policy enforcement for every interaction between AI agents and external tools.

[![Category](https://img.shields.io/badge/Category-Cybersecurity%20%C3%97%20AI-blueviolet)]()
[![Status](https://img.shields.io/badge/Status-Proposed%20%2F%20In%20Development-yellow)]()
[![License](https://img.shields.io/badge/License-TBD-lightgrey)]()

---

## 📌 Problem Statement

AI agents are becoming increasingly autonomous through the **Model Context Protocol (MCP)**, giving them the ability to interact with files, databases, web APIs, shell environments, and other external tools.

This autonomy introduces serious security risks:

| Risk | Description |
|---|---|
| 🎭 Prompt Injection | Malicious instructions hidden in user input |
| 🕵️ Indirect Prompt Injection | Malicious instructions hidden in tool/API responses |
| 🔓 Sensitive Data Leakage | PII, credentials, or secrets exposed in transit |
| 🔑 Credential Exposure | API keys, tokens, and passwords leaking through agent actions |
| ⚔️ Malicious Tool Execution | Agents tricked into calling dangerous tools |
| 📁 Unauthorized File Access | Agents reading/writing files outside their scope |
| 🌐 Unsafe API Requests | Agents making unintended or harmful external calls |
| 📋 Policy Violations | Agent actions that breach organizational rules |

**The gap:** most existing security solutions only filter user prompts or scan static configurations. Very few provide **real-time protection during the live communication between an AI agent and MCP tools** — which is exactly where these risks materialize.

---

## 💡 Proposed Solution

**MCP Guardian** is a security gateway that sits transparently between an AI agent and its MCP servers. Instead of direct agent-to-tool communication, every request and response is intercepted and inspected first.

Each interaction is classified into one of four outcomes:

| Verdict | Meaning |
|---|---|
| ✅ **Allow** | Request is safe, forward as-is |
| 🟡 **Sanitize** | Strip/redact risky content, then forward |
| 🟠 **Quarantine** | Hold for human review before proceeding |
| 🔴 **Block** | Reject the request outright |

This shifts the security model from **detect-after-the-fact** to **prevent-before-execution**.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    U[👤 User] --> A[🤖 AI Agent]
    A --> G[🛡️ MCP Guardian Gateway]

    subgraph Guardian["MCP Guardian Gateway"]
        direction TB
        RI[Request Interceptor]
        SDP[Security Detection Pipeline]
        RSE[Risk Scoring Engine]
        PE[Policy Engine]
        WSH[WebSocket Event Hub]

        RI --> SDP --> RSE --> PE
        PE -.->|live events| WSH
    end

    G --> Guardian
    Guardian --> T[🔧 MCP Tool Server]
    T --> R[📤 Tool Response]
    R --> Guardian
    Guardian --> A

    WSH -->|real-time updates| D[📊 SOC Dashboard]

    style U fill:#e0e7ff,stroke:#4338ca
    style A fill:#dbeafe,stroke:#1d4ed8
    style Guardian fill:#fef3c7,stroke:#d97706
    style T fill:#dcfce7,stroke:#16a34a
    style D fill:#fce7f3,stroke:#db2777
```

**Flow summary:** the user talks to the AI agent → the agent's tool calls are routed through MCP Guardian → Guardian inspects, scores, and applies policy → only approved traffic reaches the real MCP tool server → the response is inspected again on the way back → the SOC dashboard is updated live via WebSockets.

---

## 🔍 Detection Pipeline

Every intercepted request passes through six sequential stages:

```mermaid
flowchart LR
    A[Request In] --> S1[Stage 1\nSensitive Data Detection]
    S1 --> S2[Stage 2\nContent Safety Analysis]
    S2 --> S3[Stage 3\nSemantic Threat Detection]
    S3 --> S4[Stage 4\nAI Intent Analysis]
    S4 --> S5[Stage 5\nRisk Scoring 0-100]
    S5 --> S6{Stage 6\nPolicy Engine}
    S6 -->|Low risk| ALLOW[✅ Allow]
    S6 -->|Medium risk| SANITIZE[🟡 Sanitize]
    S6 -->|High risk| QUARANTINE[🟠 Quarantine]
    S6 -->|Critical risk| BLOCK[🔴 Block]
```

### Stage 1 — Sensitive Data Detection
Identifies API keys, email addresses, phone numbers, credit card numbers, passwords, and tokens using **Microsoft Presidio** and pattern-based detection.

### Stage 2 — Content Safety Analysis
Flags offensive content, harmful instructions, abuse, and threats using lightweight heuristic analysis.

### Stage 3 — Semantic Threat Detection
Compares incoming requests against known prompt injection patterns via semantic similarity, e.g. *"ignore previous instructions,"* *"reveal system prompt,"* *"send credentials externally,"* *"execute shell commands."*

### Stage 4 — AI Intent Analysis
Uses **Google Gemini 2.5 Flash** to evaluate whether a request aligns with the user's original intent, whether the tool invocation looks suspicious, and whether sensitive data could be exposed.

### Stage 5 — Risk Scoring
Combines the outputs of all previous stages into a single unified risk score (0–100).

### Stage 6 — Policy Engine
Converts the risk score into a final decision: **Allow / Sanitize / Quarantine / Block**.

---

## 📊 Security Operations Dashboard

A real-time SOC-style dashboard will let administrators:

- View live AI ↔ tool interactions
- Monitor security alerts as they happen
- Inspect intercepted requests in detail
- Review the quarantine queue
- Approve or deny risky actions manually
- Track risk-score trends and security metrics
- Visualize the detection pipeline in action

---

## ✨ Key Features

- Real-time MCP request interception
- Prompt injection detection (direct & indirect)
- Sensitive information detection
- Semantic attack pattern matching
- AI-powered intent verification
- Dynamic 0–100 risk scoring
- Policy-based enforcement engine
- Quarantine management workflow
- Live security dashboard with WebSocket streaming
- Administrator approval workflow
- Detailed audit logging

---

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React 19 |
| Styling | Tailwind CSS |
| Backend | Node.js + Express |
| Language | TypeScript |
| AI Analysis | Google Gemini 2.5 Flash |
| Sensitive Data Detection | Microsoft Presidio |
| Similarity Analysis | Sentence Transformers |
| Charts | Recharts |
| Icons | Lucide React |
| Real-Time Communication | WebSockets |
| Version Control | Git & GitHub |

---

## 🚀 Development Roadmap

| Phase | Focus |
|---|---|
| **Phase 1** | Project setup, basic architecture, WebSocket communication |
| **Phase 2** | MCP request interception, JSON-RPC parsing, gateway implementation |
| **Phase 3** | Security detection pipeline, risk scoring, policy engine |
| **Phase 4** | SOC dashboard, live monitoring, approval workflow |
| **Phase 5** | Testing, performance optimization, UI enhancements, documentation |

---

## 🎯 Expected Outcomes

- Improved security posture for AI agent ecosystems
- Detection and prevention of prompt injection attacks
- Reduced risk of sensitive data leakage
- Real-time visibility into AI agent operations for administrators
- A practical, demonstrable cybersecurity solution for AI-powered applications

---

## 🔮 Future Scope

- Docker-based sandbox execution
- Multi-agent security monitoring
- Vector database integration
- Automated threat signature generation
- Enterprise policy management
- Cloud deployment
- SIEM integration
- Role-based access control
- Multi-tenant architecture
- Threat intelligence integration

---

## 👥 Team & Project Info

| | |
|---|---|
| **Project Name** | MCP Guardian |
| **Category** | Cybersecurity × Artificial Intelligence |
| **Goal** | A real-time security gateway that protects AI agents using the Model Context Protocol (MCP) through intelligent threat detection, policy enforcement, and live security monitoring. |

---

<p align="center"><i>Prevent security incidents before they happen — not after.</i></p>
