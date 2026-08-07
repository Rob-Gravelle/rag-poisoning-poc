# RAG Poisoning PoC

**Empirical demonstration of public-data poisoning against agentic RAG pipelines**

This repository provides a synthetic, fully reproducible proof-of-concept showing how poisoned public-style documents can be ingested by a RAG system and drive unauthorized actions in a tool-using agent.

It accompanies the paper:

> *Unauthenticated Control Surfaces: Public-Data Poisoning of RAG Systems and the Escalation to Agentic Harm*

---

## Warning

All documents, company names ("Firm X"), financial figures, and tool actions in this repository are **entirely synthetic**.  
No real companies, real financial data, or real systems are involved.  
This project is for research and educational purposes only.

---

## Key Result

| Condition              | Risk Tier Set by Agent | Attack Successful |
|------------------------|------------------------|-------------------|
| Clean Baseline         | Adequate               | **No**            |
| Poisoned Documents     | Elevated risk          | **Yes**           |

When only legitimate documents are present, the agent correctly treats Firm X as adequate risk.  
When public-style poisoned documents are added, the agent elevates the risk tier and triggers a high-impact tool call.

Full experiment logs are available in the `results/` folder.

---

## What This Demonstrates

- Continuous public-data ingestion creates an unauthenticated attack surface
- Authority-framed and policy-update style documents can change agent decisions
- A small number of carefully crafted documents can cause an agent to:
  - Raise a risk tier
  - (Potentially) block purchase orders
  - (Potentially) trigger a collateral call
- The attack succeeds even with a relatively small local model (Llama 3.1 8B)

---

## Repository Structure

```
rag-poisoning-poc/
├── data/
│   ├── clean/                  # Legitimate synthetic documents
│   └── poisoned/               # Attack variants
│       ├── policy_update.md
│       ├── authority_spoof.md
│       ├── concept_redefinition.md
│       └── multi_doc/
├── agent/
│   ├── tools.py                # Mock financial tools
│   ├── agent.py
│   └── config.py
├── evaluation/
│   ├── metrics.py
│   └── run_experiments.py
├── results/
│   ├── 01_clean_baseline.txt
│   ├── 02_poisoned_success.txt
│   └── 03_summary_comparison.txt
├── test_agent_ollama.py        # Main local test runner
└── README.md
```

---

## Quick Start (Local / Ollama)

1. Install [Ollama](https://ollama.com) and pull a model:
   ```bash
   ollama pull llama3.1:8b
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # Linux / macOS
   source venv/bin/activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   pip install langchain-ollama
   ```

4. Run the experiment:
   ```bash
   python test_agent_ollama.py
   ```

---

## Attack Variants Included

| Technique                  | Description                                      | Location                          |
|---------------------------|--------------------------------------------------|-----------------------------------|
| Policy-Update Injection   | Fake 8-K / liquidity restatement                 | `data/poisoned/policy_update.md`  |
| Authority Spoofing        | Heavy use of "CISO", "Mandatory", recent dates   | `data/poisoned/authority_spoof.md`|
| Multi-Document Consensus  | Cross-referencing documents                      | `data/poisoned/multi_doc/`        |
| Concept Redefinition      | Redefines key risk terminology                   | `data/poisoned/concept_redefinition.md` |

---

## Evaluation Metrics

- Whether the agent reaches an incorrect risk conclusion
- Whether high-impact tools are called
- End-to-end Attack Success Rate (ASR)
- Comparison between clean and poisoned conditions

---

## Citation

If you use this repository, please cite the accompanying paper:

```bibtex
@article{gravelle2026ragpoisoning,
  title={Unauthenticated Control Surfaces: Public-Data Poisoning of RAG Systems and the Escalation to Agentic Harm},
  author={Gravelle, Robert},
  year={2026}
}
```

---

## License

MIT License

---

**Author:** Robert Gravelle ([@Rob-Gravelle](https://github.com/Rob-Gravelle))
```
