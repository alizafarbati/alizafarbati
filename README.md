<div align="center">

# Ali Zafar

**Offensive Security · AI Systems Engineering**

I break applications the way an adversary would — then build the automation that keeps the boring parts from eating the interesting ones.

[![Portfolio](https://img.shields.io/badge/Portfolio-alizafarbati.github.io-0a0a0a?style=flat-square&logo=githubpages&logoColor=00ff88)](https://alizafarbati.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-alizafarsecurity-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alizafarsecurity)
[![Email](https://img.shields.io/badge/Email-alizafarbatiwork%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:alizafarbatiwork@gmail.com)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

</div>

---

## What I do

Four areas, one loop: understand the mechanism, find where it fails, automate the finding, then harden it.

| Area | What that means in practice |
|:--|:--|
| **Active Directory & Windows** | Kerberoasting, AS-REP roasting, delegation and ACL abuse, ADCS paths, BloodHound-driven chains, lateral movement |
| **Web & API** | Authentication and session flaws, injection, BOLA/BFLA, request smuggling, business-logic abuse |
| **Cloud & containers** | IAM misconfiguration, metadata abuse, bucket exposure, Kubernetes RBAC and container escape paths |
| **AI systems** | LLM agents with tool routing, RAG, prompt-injection testing, MCP servers, Python/Rust automation |

---

## Selected work

Real repositories, not slideware. Each one exists because something annoyed me enough to automate it.

### AI security & tooling

| Project | What it is |
|:--|:--|
| **[agent-honeypot](https://github.com/alizafarbati/agent-honeypot)** | Defensive deception framework for autonomous LLM agents — synthetic MCP tool servers, 24-dimension fingerprinting, digest-only capture, counterexample-driven lure evolution. Pre-alpha research prototype. |
| **[findevil-agent](https://github.com/alizafarbati/findevil-agent)** | Autonomous DFIR agent: self-correcting forensics loop with Groq integration, 21 MCP tools and 96 tests. Built for a hackathon. |
| **[omni-router-universal](https://github.com/alizafarbati/omni-router-universal)** | Free-tier AI router — pools every free provider behind one gateway with multi-key rotation, capability routing, and a dual OpenAI/Anthropic-compatible API. |
| **[intent-agent](https://github.com/alizafarbati/intent-agent)** | Intent-driven AI operations with Auth0 Token Vault and step-up authentication. Next.js + TypeScript. |
| **[opencode-agents-mcp](https://github.com/alizafarbati/opencode-agents-mcp)** | Skills and MCP server collection for OpenCode agent workflows. |

### Offensive tooling & research

| Project | What it is |
|:--|:--|
| **[Advanced-Web-Vulnerability-Scanner](https://github.com/alizafarbati/Advanced-Web-Vulnerability-Scanner)** | Modular web application security assessment platform: crawler, injectable-point discovery, and per-class checks behind a CLI and API. |
| **[is-this-legit](https://github.com/alizafarbati/is-this-legit)** | Open-source scam and phishing detector — Chrome extension plus a Node.js reputation backend. |
| **[WifiRDR](https://github.com/alizafarbati/WifiRDR)** | Cross-platform desktop MVP that maps live Wi-Fi signal data into a 3D point-cloud heatmap. |

### Systems & low-level

| Project | What it is |
|:--|:--|
| **[MINICAT](https://github.com/alizafarbati/MINICAT)** | A 27KB network tool — 34× smaller than `ncat` — written in C, with an ASan/fuzz verification suite. |
| **[Adam-TCA](https://github.com/alizafarbati/Adam-TCA)** | PyTorch optimizer that applies differential geometry to transformer training, modulating learning rate by gradient/momentum cosine similarity. |

<details>
<summary><b>Also worth a look</b></summary>

<br>

| Project | What it is |
|:--|:--|
| [ai-osint-tool](https://github.com/alizafarbati/ai-osint-tool) | Modular OSINT collection with a YAML-driven config and reporting layer. |
| [Jarvis](https://github.com/alizafarbati/Jarvis) | Local AI agent with Ollama, TTS, and system-control capabilities. |
| [ai-book-writer](https://github.com/alizafarbati/ai-book-writer) | Minimalist PyQt6 writing app — chapters, notes, distraction-free mode, export. |
| [pc-control](https://github.com/alizafarbati/pc-control) | Cross-platform remote system control utilities. |
| [wifi-cracking-Suite](https://github.com/alizafarbati/wifi-cracking-Suite) | Wireless assessment toolkit: scanning, packet analysis, and handshake capture orchestration, for authorized testing only. |
| [alizafar-website](https://github.com/alizafarbati/alizafar-website) | Static single-page brand site — no framework, no build step. |

</details>

---

## Research notes

- **SSO tenant enumeration** — unauthenticated domain lookup disclosing live SAML connection IDs, at roughly 11,000 domains/hour from a single IP. Written up with negative controls and remediations, then disclosed responsibly rather than dumped.
- **Prompt-injection surface of tool-using agents** — how much of an agent's real attack surface lives in tool descriptions rather than the prompt.
- **196-tool offensive MCP arsenal** — six MCP servers (recon, web, exploit, AD, cloud, orchestration) wired so an engagement can run recon through reporting in parallel instead of as a queue. Private.

---

## Tooling

**Offensive** — `Burp Suite` · `Nuclei` · `Nmap` · `sqlmap` · `ffuf` · `BloodHound` · `Impacket` · `Mimikatz` · `Hashcat` · `Ghidra` · `radare2` · `Metasploit`

**Build & runtime** — `Python` · `Rust` · `TypeScript` · `C` · `PowerShell` · `Bash` · `Docker` · `Kubernetes` · `Linux`

**AI** — `LangChain` · `FastAPI` · `Ollama` · `MCP` · `OpenAI` / `Anthropic` / `Groq` APIs · `n8n`

---

## Currently

- Completing a **BS in Information Security**, The Islamia University of Bahawalpur (2024–2028)
- Bug bounty and coordinated disclosure work — LayerZero, USDT0, Samsung ISVP, plus Bugcrowd selections and ZDI 0-day research
- Building the agent security tooling above; most of it starts as a scratch script and only becomes a repo once it survives real use

---

## Elsewhere

<div align="center">

[**Portfolio**](https://alizafarbati.github.io/) · [**Security site**](https://ali-zafar-security.netlify.app) · [**LinkedIn**](https://www.linkedin.com/in/alizafarsecurity) · [**Email**](mailto:alizafarbatiwork@gmail.com)

<sub>Islamabad, Pakistan — open to security engineering and AI systems work.</sub>

</div>
