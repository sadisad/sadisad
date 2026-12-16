<img src="./img/kaneki.webp" align="right" width="208" alt="Illustration"/>

# Irsyad Zulfikar

**AI engineer in Jakarta.** I build computer-vision and LLM systems that run in production, and I spend about as much time on their failure modes as on the models.

[Portfolio](https://www.zulfikarirsyad.my.id) · [1-Page CV (PDF)](https://www.zulfikarirsyad.my.id/IrsyadZulfikar-Resume.pdf) · [PyPI](https://pypi.org/project/citegate-eval/) · [LinkedIn](https://www.linkedin.com/in/irsyadzulfikar) · [Email](mailto:zulfikarirsyad@gmail.com)

### Now

AI Engineer at **ENB Mobile Care**: a six-model vision pipeline (detection, classification, segmentation) that grades smartphones and sets trade-in price, where one grade off costs real money. Most of the week goes to evaluation, GKE capacity, and inference observability rather than to the models themselves.

### Active projects

- **[LeafSentry AI](https://github.com/sadisad/leafsentry-ai)** — multi-crop leaf triage that abstains instead of guessing, combining a pinned common-bean ViT, a calibrated paddy MobileNetV3-Large ONNX with an in-graph Mahalanobis OOD gate, startup preloading (`LEAFSENTRY_PRELOAD_MODEL=1`), drift checks, Indonesian crop suitability (`/v1/suitability` + Open-Meteo), and `v0.2.0` zero-leakage Indonesian field-photo manifest audit & domain-shift calibration tooling. Model-level screening evidence (not Indonesian field-validated diagnosis): live Paddy v2 (`f7b354b5`) reaches 97.13% selective accuracy on 999 held-out Tamil Nadu images (15.65 ms CPU P95), cuts cross-country Bangladesh errors by 66% to 92.86% selective accuracy, and rejects 100% of Makerere bean and tropical chili OOD samples. Apache-2.0, [live workbench](https://leafsentry.syd.my.id), [v0.2.0 release](https://github.com/sadisad/leafsentry-ai/releases/tag/v0.2.0), [interactive evaluation](https://www.zulfikarirsyad.my.id/evaluation), [Paddy v2 report](https://github.com/sadisad/leafsentry-ai/blob/main/docs/evaluation/paddy-v2-domain-generalization.md).
- **[CiteGate](https://github.com/sadisad/citegate)** — deterministic RAG & LLM evaluation harness published on [PyPI](https://pypi.org/project/citegate-eval/) (`pip install citegate-eval`) and as a composite GitHub Action (`uses: sadisad/citegate@v0.6.0`). Verifies inline citation faithfulness, bilingual EN/ID numeric and SI-unit fidelity, clause-aware negation flips, bilingual EN/ID antonym & directional contradictions (`antonym_contradiction` across 10 curated axes), selective abstention on unanswerable or prompt-injection queries, offline JSONL trace replay (`--trace`), and fail-closed PR release gates with zero LLM-as-a-judge calls. Apache-2.0, [live browser sandbox](https://www.zulfikarirsyad.my.id/projects/citegate#sandbox), [v0.6.0 release](https://github.com/sadisad/citegate/releases/tag/v0.6.0), [live LLM replay report](https://github.com/sadisad/citegate/blob/main/reports/llm_eval_v0.5.1_2026-12-09.json).
- **SIMBK** — school counseling-records platform for a state senior high school: role-isolated dashboards, six-phase case handling, an audit journal with 12-month retention, and rehearsed offsite restores. Private repo to protect student records; [case study](https://www.zulfikarirsyad.my.id/projects/simbk) and the [hardening post](https://www.zulfikarirsyad.my.id/blog/simbk-hardening-audit) are public.
- **[deteksi-matajuling](https://github.com/sadisad/deteksi-matajuling)** — educational two-stage YOLO eye-screening prototype with explicit inconclusive abstention, SHA-256 checkpoint verification, 62 unit tests, CI, and CodeQL.
- **[KenalinIkan](https://kenalinikan.id)** — Indonesian fish encyclopedia for markets and kitchens: 130 species with regional-name search, 60 regional recipes, a 21-province season map, and a yield/cost calculator for HoReCa. Next.js, PostgreSQL, PWA; [case study](https://www.zulfikarirsyad.my.id/projects/kenalinikan).
- **[Axiom Alpha](https://axiom-alpha.com)** — US & IDX equity-analysis platform (Django, TypeScript, PostgreSQL) operated end-to-end on Linux VPS with immutable releases, Midtrans Snap checkout, a customer `/billing/` portal, and anti-duplicate daily market data guards; [case study](https://www.zulfikarirsyad.my.id/projects/axiom-alpha).
- **[zulfikarirsyad.my.id](https://www.zulfikarirsyad.my.id)** — portfolio, live demos, and grounded `/ask` evidence explorer built with Next.js and MDX.

<br clear="right"/>

---

## Writing

- [Deterministic Negation & Bilingual Numeric Guards in CiteGate](https://www.zulfikarirsyad.my.id/blog/deterministic-negation-and-bilingual-numeric-guards-citegate) — catching EN/ID number-format drift (`1.500` vs `1,500`, attached SI units) and clause-level polarity flips in RAG CI gates with zero LLM-as-a-judge calls.
- [Diagnosing Cross-Country Domain Shift in Paddy Disease Triage](https://www.zulfikarirsyad.my.id/blog/diagnosing-cross-country-domain-shift-paddy-v2) — how a 210-image external Bangladesh/chili audit exposed domain shift in Paddy v1 and drove a zero-leakage v2 upgrade cutting accepted cross-country errors by 66%.
- [Baking a Mahalanobis OOD Gate Into an ONNX Graph for Multi-Crop Leaf Triage](https://www.zulfikarirsyad.my.id/blog/in-graph-mahalanobis-ood-onnx) — why temperature-scaled softmax alone failed cross-crop abstention for paddy rice, and how an in-graph Ledoit-Wolf Mahalanobis gate reached 96.88% OOD rejection at 33.6 ms CPU P95.
- [Evaluating Two Live LLMs with CiteGate: What a Deterministic Verifier Actually Caught](https://www.zulfikarirsyad.my.id/blog/evaluating-live-llms-with-citegate) — dissecting a lexical verifier edge case (`num-04`), a real citation-boundary misattribution (`hop-02`), and a 3.6x P95 latency gap between DeepSeek and GLM.
- [When /health/ready Lies by Omission: Fixing Cold Starts in LeafSentry](https://www.zulfikarirsyad.my.id/blog/startup-preload-readiness-contract) — how lazy weight loading left `/health/ready` returning 503 after restarts, and how opt-in startup preloading closed the gap without breaking tests.
- [A Model That Would Rather Abstain Than Guess](https://www.zulfikarirsyad.my.id/blog/model-that-abstains) — why LeafSentry gates inputs, exposes calibrated uncertainty, and returns an explicit "abstained" instead of a confident guess.
- [Hardening SIMBK: six gaps in the verification process](https://www.zulfikarirsyad.my.id/blog/simbk-hardening-audit) — a maintenance pass that found six defects in a production platform's own test and deploy checks, including a migration that could never have succeeded.
- [Building a 6-Model Ensemble for Smartphone Grading](https://www.zulfikarirsyad.my.id/blog/smartphone-grading-ensemble) — how the pipeline ended up after a year of iteration, including the bottleneck that was not the models.
- [Migrating from Docker Swarm to GKE: 5 Lessons from Production](https://www.zulfikarirsyad.my.id/blog/docker-swarm-to-gke) — per-microservice HPA tuning, VictoriaMetrics observability, and the cost-vs-latency tradeoff that nearly broke us.

## Evidence before adjectives

Anything I put in a README has to survive someone reading the code. That rule shapes how these projects are built:

- **Measurements carry their own scope.** LeafSentry's bean (96.875% top-1 on 128 pinned test images) and Paddy v2 (97.13% held-out / 92.86% cross-country selective accuracy) numbers are labelled model-level evidence, not Indonesian field validation, in the repo and here.
- **A backup is not real until it has been restored.** Restore drills are scripted, run against a scratch target, and the last result is kept, local and offsite.
- **Guards get tested.** If a deploy path skips its migration, or a mutation forgets its audit write, CI fails before the release does. A check nobody verifies is a comment.
- **Defects go in the README.** [deteksi-matajuling](https://github.com/sadisad/deteksi-matajuling) used to turn "no boxes detected" into "normal, 100% confident". Its README now describes that defect, the abstention that replaced it, and what the decision layer still cannot tell you.
- **Hosts are default-deny.** Firewall allowlist, TLS 1.2/1.3 with modern ciphers, password-protected Redis with per-user ACLs, and SSH bound to Tailscale only (blocked on public interfaces).

## Stack

<table>
  <tr>
    <td align="center" width="108">
      <img src="https://cdn.simpleicons.org/python/8b949e" width="44" alt="Python"/><br/>Python
    </td>
    <td align="center" width="108">
      <img src="https://cdn.simpleicons.org/typescript/8b949e" width="44" alt="TypeScript"/><br/>TypeScript
    </td>
    <td align="center" width="108">
      <img src="https://cdn.simpleicons.org/onnx/8b949e" width="44" alt="ONNX"/><br/>ONNX
    </td>
    <td align="center" width="108">
      <img src="https://cdn.simpleicons.org/postgresql/8b949e" width="44" alt="PostgreSQL"/><br/>PostgreSQL
    </td>
    <td align="center" width="108">
      <img src="https://cdn.simpleicons.org/pytorch/8b949e" width="44" alt="PyTorch"/><br/>PyTorch
    </td>
    <td align="center" width="108">
      <img src="https://cdn.simpleicons.org/opencv/8b949e" width="44" alt="OpenCV"/><br/>OpenCV
    </td>
  </tr>
  <tr>
    <td align="center" width="108">
      <img src="https://cdn.simpleicons.org/fastapi/8b949e" width="44" alt="FastAPI"/><br/>FastAPI
    </td>
    <td align="center" width="108">
      <img src="https://cdn.simpleicons.org/django/8b949e" width="44" alt="Django"/><br/>Django
    </td>
    <td align="center" width="108">
      <img src="https://cdn.simpleicons.org/docker/8b949e" width="44" alt="Docker"/><br/>Docker
    </td>
    <td align="center" width="108">
      <img src="https://cdn.simpleicons.org/kubernetes/8b949e" width="44" alt="Kubernetes"/><br/>Kubernetes
    </td>
    <td align="center" width="108">
      <img src="https://cdn.simpleicons.org/googlecloud/8b949e" width="44" alt="Google Cloud"/><br/>GCP
    </td>
    <td align="center" width="108">
      <img src="https://cdn.simpleicons.org/githubactions/8b949e" width="44" alt="GitHub Actions"/><br/>Actions
    </td>
  </tr>
</table>

Also in daily use: Next.js, MLflow, DVC, Vertex AI, Grafana, VictoriaMetrics, MongoDB, Flask, Redis, nginx, Tailscale, UFW, fail2ban, CodeQL, Dependabot, Gitleaks.

## Experience

| Role | Company | Period |
| :--- | :--- | :--- |
| AI Engineer | ENB Mobile Care | Mar 2025 – present |
| AI Engineer | Lawencon International | Apr 2024 – Dec 2024 |
| Junior AI Engineer | Indonesia AI | Aug 2023 – Feb 2024 |

- Benchmarked 10k+ samples across YOLOv8/v10/v11/v12 to choose the detection and segmentation stack.
- Vehicle detection at 86% validation accuracy; waste classification CNN at 82% precision.
- CV parsing and scoring pipeline with LlamaIndex and the Groq API, cutting manual screening latency by roughly half.
- RAG-based FAQ and virtual-assistant bots (Flask + MongoDB) for high-concurrency HR workloads.

## Education

**B.Sc. Computer Software Engineering**, Telkom University, 2023
AI Career Bootcamp for Computer Vision, Indonesia AI (Batch 1, 2nd place) · Building Systems with the ChatGPT API, DeepLearning.AI · Database Programmer, BNSP

---

[zulfikarirsyad@gmail.com](mailto:zulfikarirsyad@gmail.com) · [LinkedIn](https://www.linkedin.com/in/irsyadzulfikar) · [zulfikarirsyad.my.id](https://www.zulfikarirsyad.my.id)
