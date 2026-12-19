<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
  <img alt="P. Kanisius Bagaskara — AphelionLabs" src="assets/banner.svg" width="100%" />
</picture>

Building LLM infrastructure, small-model verification gates, and low-level ML systems in **Rust**, **C++/CUDA**, and **Python**.

[kanisius.dev](https://kanisius.dev) · [LinkedIn](https://www.linkedin.com/in/kanisiusbagas1212/) · [Email](mailto:maxvy1218@gmail.com)

---

### Focus

- **LLM Infrastructure** — local proxies and token-optimization layers that preserve upstream KV-cache prefixes
- **Decision & Verification Models** — custom CUDA/C++ architectures and QLoRA fine-tuned small models for groundedness, routing, and strict JSON evaluation
- **Agentic Systems & RAG** — hybrid retrieval, tool safety gates, and deterministic review harnesses
- **ML Fundamentals** — implementing core algorithms from scratch and building production fraud-risk pipelines

---

### Selected Projects

| Project | Overview | Stack |
| :--- | :--- | :--- |
| [**aphelion-engine**](https://github.com/knsiuss/aphelion-engine) | Local HTTP/SSE proxy and CLI for coding agents that cuts token spend without breaking KV-cache prefixes. Ships as a single static binary. | Rust |
| [**aphelion-decision-cuda**](https://github.com/knsiuss/aphelion-decision-cuda) | Aphelion Gate 200M — custom CUDA/C++ decision-gate engine with a Set-Pointer decision head. | CUDA, C++ |
| [**aphelion-judge**](https://github.com/knsiuss/aphelion-judge) | 3.8B RAG groundedness and hallucination verifier fine-tuned from Phi-3.5-mini via QLoRA and Micro-CoT supervision with schema-strict JSON output. | Python, PyTorch, QLoRA |
| [**vektor**](https://github.com/knsiuss/vektor) | Open-source, model-agnostic AI ops assistant with hybrid RAG over runbooks, gated read-only tools, and per-tenant usage metering (MIT). | Python, FastAPI, Next.js |
| [**dolphin**](https://github.com/knsiuss/dolphin) | Harness-native agent pod with a leader session, short-lived delegates, and evidence-based review gates. | Shell |
| [**ieee-fraud-detection**](https://github.com/knsiuss/ieee-fraud-detection) | Sentinel — fraud-risk decisioning platform on the IEEE-CIS dataset with LightGBM training, FastAPI scoring service, and Gradio UI. | Python, LightGBM, FastAPI |
| [**Deep-Dive-into-ML**](https://github.com/knsiuss/Deep-Dive-into-ML) | Machine learning algorithms implemented from scratch with worked mathematical derivations alongside Stanford CS229. | Python, NumPy, Jupyter |

**Other public repos:** [starstask](https://github.com/knsiuss/starstask) · [f1lab](https://github.com/knsiuss/f1lab) · [spotify-downloader](https://github.com/knsiuss/spotify-downloader) · [web-portfolio](https://github.com/knsiuss/web-portfolio)

---

### Stack

| Layer | Technologies |
| :--- | :--- |
| **Systems & GPU** | Rust, C++, CUDA, Linux, Docker |
| **ML & Data** | Python, PyTorch, QLoRA, scikit-learn, LightGBM, NumPy, Pandas |
| **Web & APIs** | TypeScript, Next.js, FastAPI, Node.js, SQL |

Daily check-in: 19 Desember 2026 — streak dijaga otomatis oleh Muse atas instruksi P.
