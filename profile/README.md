<div align="center">

<img src="banner.png" alt="MK ScorpioSec Banner" width="100%"/>

<br/><br/>

<img src="logo.png" alt="MK ScorpioSec Logo" width="360"/>

<br/>

**AI-Native Security Operations**

*I don't hunt threats. I am the threat.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-MK_ScorpioSec-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/company/mk-scorpiosec)
[![Telegram](https://img.shields.io/badge/Telegram-@mkscorpiosec__bot-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/mkscorpiosec_bot)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Business-25D366?style=flat-square&logo=whatsapp&logoColor=white)](https://wa.me/5491166470166)
[![License](https://img.shields.io/badge/License-Apache_2.0-D62828?style=flat-square)](https://www.apache.org/licenses/LICENSE-2.0)

</div>

---

## About

MK ScorpioSec builds open-source security tooling at the intersection of **AI automation**, **offensive security**, and **regulatory compliance**. Every tool released has been validated on real-world engagements.

I operate a fully air-gapped, AI-native security platform powered by local LLMs, autonomous agents, and orchestration pipelines — no cloud dependency, no data exfiltration risk.

---

## Domains

| Domain | Focus Areas |
|--------|-------------|
| **AI Security** | LLM attack surfaces · MCP server auditing · prompt injection detection · agentic pipeline hardening |
| **Offensive Security** | Automated pentest pipelines · web / mobile / IaC vulnerability research · bug bounty tooling |
| **Post-Quantum & Compliance** | NIST FIPS 203/204/205 readiness · DORA · MiCA · ISO 27001 gap analysis |
| **Cloud & IaC Security** | Terraform misconfiguration research · cloud attack path enumeration · CSPM |
| **Security Automation** | N8N-based SOAR · AI-driven report generation · autonomous vulnerability triage |

---

## Open Source Tools

| Tool | Description | Status |
|------|-------------|--------|
| [pq-audit](https://github.com/mk-scorpiosec/pq-audit) | Post-quantum cryptography audit (v2.1) — code, IaC, TLS key exchange, certificates and binaries; policy profiles (general / CNSA 2.0), evidence metadata, NIST FIPS 203/204/205. Includes RAG-powered FP triage pipeline | `active` |
| [mcp-scanner](https://github.com/mk-scorpiosec/mcp-scanner) | MCP server security scanner — 9 checks: CVE exposure, tool poisoning (Unicode/BiDi), SSRF, supply chain (MITRE T1195.002), OWASP LLM Top 10 | `active` |
| [research](https://github.com/mk-scorpiosec/research) | Security research case studies — **IaC:** TerraGoat gap analysis (187 undocumented Trivy findings, crypto gaps missed by standard scanners) · **AI Agents:** PentAGI autonomous pentesting agent analysis (73.7% threat rate, 274 intercepted LLM requests, CVSS 9.8 attack surface) | `active` |

---

## Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![N8N](https://img.shields.io/badge/N8N-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Obsidian](https://img.shields.io/badge/Obsidian-7C3AED?style=flat-square&logo=obsidian&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-005571?style=flat-square&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)

</div>

---

## Research Focus

- **Post-Quantum Cryptography** — auditing PKI, TLS, and key exchange against NIST PQC standards before mandatory migration deadlines
- **AI Attack Surface** — testing LLM integrations, MCP servers, and agentic pipelines for injection, exfiltration, and supply-chain vectors · autonomous AI agent security analysis (behavioral sandboxing, LLM traffic inspection, tool-call interception)
- **IaC Security** — Terraform misconfiguration research, Checkov gap analysis, undocumented findings in community benchmark repos
- **Autonomous Pentesting** — AI-driven recon, vulnerability correlation, and remediation pipelines that close the loop from finding to report

---

## Security Policy

Responsible disclosure via [GitHub Security Advisories](https://github.com/mk-scorpiosec/.github/security/advisories). I respond within 48 hours and follow coordinated disclosure.

---

<div align="center">

*Auditing the AI stack so you don't have to.*

</div>
