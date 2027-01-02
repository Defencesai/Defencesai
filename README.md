<p align="center">
  <a href="https://defences.ai">
    <img src="assets/hero-banner.svg" alt="Defences.ai — Agentic AI Cybersecurity Benchmark & Trust Layer" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://defences.ai"><img src="https://img.shields.io/badge/Website-defences.ai-00E5FF?style=for-the-badge&labelColor=05090D" alt="Defences.ai" /></a>
  <a href="https://defences.ai/enterprise/lab"><img src="https://img.shields.io/badge/Agent_Security_Lab-Live-00E5FF?style=for-the-badge&labelColor=05090D" alt="Agent Security Lab" /></a>
  <a href="mailto:info@defences.ai"><img src="https://img.shields.io/badge/Enterprise-info@defences.ai-38BDF8?style=for-the-badge&labelColor=05090D" alt="Contact" /></a>
  <img src="https://img.shields.io/badge/Open_Core-23_Public_Repos-00E5FF?style=for-the-badge&labelColor=05090D" alt="23 Repos" />
</p>

---

### Mission

**Defences.ai** is building the **Agentic AI Cybersecurity Benchmark & Trust Layer** for autonomous intelligence. We ship zero-dependency, open-core security engines, deterministic policy firewalls, cryptographic agent identity protocols, and honest adversarial benchmarks—so enterprises can deploy autonomous AI with hard mathematical boundaries outside the model.

---

### New Releases

| Repository | What It Does | Runtime | License |
| --- | --- | --- | --- |
| [**kya-pqc**](https://github.com/Defencesai/kya-pqc) | Post-quantum agent identity, multi-hop delegation verification, and tamper-evident audit ledger | Python · Zero Deps | MIT |
| [**pqc-cbom-radar**](https://github.com/Defencesai/pqc-cbom-radar) | Offline cryptographic inventory scanner with CycloneDX 1.6 export for post-quantum migration planning | Python · Zero Deps | MIT |
| [**defences-atlas**](https://github.com/Defencesai/defences-atlas) | Asset and evidence coverage atlas for AI apps, MCP servers, APIs, containers, and CI/CD pipelines | Python · Zero Deps | MIT |
| [**agent-gods-eye**](https://github.com/Defencesai/agent-gods-eye) | Visual threat radar and blast-radius mapper for AI agent swarms and MCP tool calls | Python · Zero Deps | MIT |
| [**nine-lamps**](https://github.com/Defencesai/nine-lamps) | Nine offline browser tools for using AI safely, with no account and no tracking | JavaScript · Zero Deps | Apache-2.0 |

---

### The 6-Layer Nexus Architecture

```mermaid
flowchart TB
    L1[Layer 1 · Identity & Attestation<br/>kya-protocol · mcp-auth-gateway] --> L2
    L2[Layer 2 · Prompt, RAG & PII Perimeter<br/>prompt-firewall · rag-poison-guard · agent-pii-vault] --> L3
    L3[Layer 3 · Deterministic Policy & MCP Gate<br/>nexus-gate · agent-guardrails · mcp-shield] --> L4
    L4[Layer 4 · Isolated Execution & Containment<br/>sandbox-guard · agent-killswitch · agent-drift-monitor] --> L5
    L5[Layer 5 · Cryptographic Audit & Supply Chain<br/>nexus-ledger · ai-supply-chain-sbom] --> L6
    L6[Layer 6 · Adversarial Verification & Research<br/>agent-red · agent-guardrail-bench · research · precision-tolerance-tools]
```

---

### 17-Repository Core Security & Research Stack

#### 1. Runtime Governance & Policy Control
| Repository | What It Does | Runtime |
| --- | --- | --- |
| [**nexus-gate**](https://github.com/Defencesai/nexus-gate) | Deterministic runtime policy gate & spend-limit firewall for autonomous agents | Python · Zero Deps |
| [**agent-guardrails**](https://github.com/Defencesai/agent-guardrails) | Allow, deny, or human-approval action rules that sit outside the AI model | Python · Zero Deps |
| [**agent-killswitch**](https://github.com/Defencesai/agent-killswitch) | Emergency circuit-breaker, anomaly halt controller, & fleet kill-switch | Python · Zero Deps |
| [**agent-drift-monitor**](https://github.com/Defencesai/agent-drift-monitor) | Runtime behavioral anomaly, loop/thrash, bigram novelty, & spend z-score detector | Python · Zero Deps |
| [**sandbox-guard**](https://github.com/Defencesai/sandbox-guard) | Command, filesystem, & egress policy validator for agent code-execution sandboxes | Python · Zero Deps |

#### 2. MCP, Prompt, RAG & Privacy Perimeter
| Repository | What It Does | Runtime |
| --- | --- | --- |
| [**mcp-shield**](https://github.com/Defencesai/mcp-shield) | MCP tool-poisoning scanner, SHA-256 rug-pull detector, & live stdio security proxy | Node.js · Zero Deps |
| [**mcp-auth-gateway**](https://github.com/Defencesai/mcp-auth-gateway) | Short-lived HMAC capability tokens, parameter bounds, & replay-nonce MCP broker | Python · Zero Deps |
| [**prompt-firewall**](https://github.com/Defencesai/prompt-firewall) | Sub-millisecond deterministic prompt-injection, jailbreak, & exfiltration firewall | Python · Zero Deps |
| [**rag-poison-guard**](https://github.com/Defencesai/rag-poison-guard) | RAG corpus poisoning, hidden-instruction, & retrieval-manipulation scanner | Python · Zero Deps |
| [**agent-pii-vault**](https://github.com/Defencesai/agent-pii-vault) | Tenant-scoped reversible PII & secret tokenization vault (PAN, Aadhaar, SSN, cards, keys) | Python · Zero Deps |

#### 3. Identity, Audit Ledger & AI Supply Chain
| Repository | What It Does | Runtime |
| --- | --- | --- |
| [**kya-protocol**](https://github.com/Defencesai/kya-protocol) | Know Your Agent (KYA) cryptographic identity, attestation, & verifiable agent passport | Python · Zero Deps |
| [**nexus-ledger**](https://github.com/Defencesai/nexus-ledger) | Tamper-evident SHA-256 hash-chained audit ledger & cryptographic flight log | Python · Zero Deps |
| [**ai-supply-chain-sbom**](https://github.com/Defencesai/ai-supply-chain-sbom) | CycloneDX 1.5 AI-BOM generator & SARIF 2.1.0 agent supply-chain security auditor | Python · Zero Deps |

#### 4. Red-Teaming, Benchmarks & Open Research
| Repository | What It Does | Runtime |
| --- | --- | --- |
| [**agent-red**](https://github.com/Defencesai/agent-red) | OWASP Agentic AI red-teaming suite with 24+ adversarial probes & CI security scoring | Python · Zero Deps |
| [**agent-guardrail-bench**](https://github.com/Defencesai/agent-guardrail-bench) | 36 adversarial & benign scenarios (58 checks) to benchmark any AI agent guardrail | Python · Zero Deps |
| [**precision-tolerance-tools**](https://github.com/Defencesai/precision-tolerance-tools) | Worst-case vs statistical tolerance stack-up & gauge-uncertainty conformance tools | Python · Zero Deps |
| [**research**](https://github.com/Defencesai/research) | Open research directions across agentic AI safety, human security, & metrology | Open Science |

---

### Enterprise, Nexus Runtime Pro & Red-Team Certification

Our core repositories are licensed under **Apache-2.0** or **MIT**. Check each repository for its license. For production multi-agent fleets and regulated enterprises, **Defences.ai** provides:

- **Nexus Runtime Pro:** Multi-agent fleet policy control, distributed kill-switches, SSO/RBAC, KMS/HSM vaults, and real-time SIEM/SOAR telemetry.
- **Compliance Export Packs:** Automated evidence bundles for **SOC2, ISO 42001, NIST AI RMF, HIPAA, India DPDP Act, and the EU AI Act**.
- **Enterprise Red-Team & Threat Feeds:** 250+ enterprise adversarial probes, continuous prompt/MCP threat signatures, and CI security certification.

> **Break our guards:** Found a bypass or edge case? Open an issue on [agent-guardrail-bench](https://github.com/Defencesai/agent-guardrail-bench/issues) or [agent-red](https://github.com/Defencesai/agent-red/issues), or report responsibly via [defences.ai/responsible-disclosure](https://defences.ai/responsible-disclosure).

**[defences.ai](https://defences.ai)** · **[Agent Security Lab](https://defences.ai/enterprise/lab)** · **[Roadmap](https://defences.ai/roadmap)** · **[info@defences.ai](mailto:info@defences.ai)**
