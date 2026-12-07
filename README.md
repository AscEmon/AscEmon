# Abu Sayed Chowdhury

**Senior Software Engineer · Software Engineering for AI · Empirical Software Engineering · Mobile Security · CI/CD · Applied AI · On-Device LLM · NLP** · Dhaka, Bangladesh

I build security-first mobile systems for banking and fintech, automate the CI/CD pipelines around them, and study how LLMs behave on real software-engineering data. 6.5+ years in production, 35+ apps shipped to 400K+ users. I am also comfortable on the backend (Node.js, Express, MongoDB, real-time Socket.IO). I lead by turning team practice into tools and standards that other engineers then ship with.

[Portfolio](https://ascemon.github.io/Portfolio) · [LinkedIn](https://www.linkedin.com/in/abu-sayed-chowdhury/) · [Medium](https://medium.com/@sayem227) · [Email](mailto:sayem227@gmail.com) · [ORCID](https://orcid.org/0009-0004-8061-4447) · [Google Scholar](https://scholar.google.com/citations?user=TkDpRgsAAAAJ&hl=en)

---

## What I work on

| Track                                  | What I do                                                                                                                                                                                                                               | Evidence                                                                                                                                                                                                                                                                                                    |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mobile security** (banking, fintech) | Hardware-backed device binding (Android Keystore / StrongBox), Play Integrity attestation, proof-of-possession token binding, and runtime threat detection. Client-side checks are treated as signals; enforcement stays on the server. | [CI Doctor](https://github.com/AscEmon/ci-doctor) (prompt-injection-aware analysis, secret redaction), [FlutterShip](https://github.com/AscEmon/fluttership) (encrypted credential vault), [flutter-ai-orchestration](https://github.com/AscEmon/flutter-ai-orchestration) (secret deny-lists, guard hooks) |
| **Repo mining and CI/CD**              | Mining failed GitHub Actions runs into a human-labeled dataset, evaluating LLM diagnosis against it, and running shared GitLab CI templates with automated MobSF scanning across the mobile team's Flutter projects.                    | [CI Doctor](https://github.com/AscEmon/ci-doctor), [FlutterShip](https://github.com/AscEmon/fluttership)                                                                                                                                                                                                    |
| **On-device and local LLMs**           | Research on whether LLM-era IP (system prompts, adapters, model endpoints) is exposed in shipped Android apps. Running open-weight models locally (Qwen 2.5 7B/14B via Ollama) and measuring where they fall short.                     | Research in progress; local-model results in [CI Doctor](https://github.com/AscEmon/ci-doctor#results)                                                                                                                                                                                                      |

---

## Featured work

### [CI Doctor](https://github.com/AscEmon/ci-doctor) — LLM diagnosis of failed mobile CI builds

Research prototype with a repo-mining pipeline, a 14-category labeling guideline, and a held-out evaluation. The test labels were frozen, with the hash committed, before any model ran on them.

| Method (150 held-out failures)            | Accuracy  | Evidence-line hit rate |
| ----------------------------------------- | --------- | ---------------------- |
| Regex baseline, no LLM                    | 31.3%     | 28.0%                  |
| **LLM, log only** (Gemini 3.5 Flash-Lite) | **74.7%** | **86.7%**              |
| LLM agent with read-only tools            | 72.0%     | 86.0%                  |
| Larger model, log only (Claude Opus 5.5)  | 71.3%     | 87.3%                  |

- Tools and a much larger model did not beat the small model, and tuning inflated the dev score by 13 points. The README reports these negative results and its limitations in full.
- Built for hostile input: a prompt-injection-aware analyzer, audited secret redaction, read-only tokens, and the fix commit never shown to the model.
- About 1,190 offline tests. Python 3.12, `uv`, Ruff, mypy, pytest. A paper draft and dataset release are in progress.

### Multi-bank merchant-acquiring platform — architecture and security (production, private)

The architecture behind a merchant-acquiring app delivered to six commercial banks, each on its own codebase and release cycle.

- One Clean Architecture pattern (feature-layered modules, dependency injection) generated per bank with `ssl_cli`. The banks were split out of an original white-label codebase once compliance obligations and release cycles diverged.
- Shaped the product flow: lead capture first, and the merchant tab appears only after a lead is onboarded onto Bangla QR.
- Secured end to end with device binding and reverse-engineering hardening, checked with MobSF and other reverse-engineering tools.

### EasyGuard — full-stack parental-control suite (Android and iOS, private)

Native parent and child apps backed by a real-time Node.js service. Kotlin / Jetpack Compose, Swift / SwiftUI, Node.js, Express, MongoDB Atlas, Socket.IO, Firebase.

- Architected the two-app system with QR-based device pairing. Parent commands reach the child device in about 2 to 3 seconds over Socket.IO and Firebase.
- Backend on Node.js, Express and MongoDB Atlas, with Socket.IO for real-time control.
- Native Android enforcement: app blocking and website filtering through Accessibility, overlay and VPN services, YouTube Shorts and Facebook Reels detection, remote ringer control, and weekly schedules.
- Continuous GPS tracking in a battery-optimized foreground service, PIN-lock security, encrypted transmission and tiered in-app subscriptions.

### [flutter-ai-orchestration](https://github.com/AscEmon/flutter-ai-orchestration) — a safe harness for AI coding agents

One-command install for Claude Code on any Flutter project. Guard hooks, allow/deny permissions, secret scanning and a Stop gate that blocks "done" until rules, analyzer and tests pass. Same checks run in CI for humans and agents.

### [FlutterShip](https://github.com/AscEmon/fluttership) — AI release agent on PyPI

Detects a Flutter project's flavors and `dart-define` setup, builds APK, AAB and IPA in parallel, explains build failures, and submits to the stores. Credentials live in an AES-256-GCM vault the model never sees.

### Developer tooling for production Flutter

[**ssl_cli**](https://pub.dev/packages/ssl_cli) scaffolds Clean Architecture projects and modules (Riverpod or Bloc) and automates flavored, obfuscated builds. [**autosafe_json**](https://pub.dev/packages/autosafe_json) removes a whole class of JSON type-mismatch crashes. Both are used on the mobile team's production apps.

---

## Leadership and impact

- Set the architecture standard (Clean Architecture, feature-layered modules, dependency injection) across the mobile team's multi-client banking codebases, and encoded it into a generator so new projects start compliant.
- Built shared GitLab CI/CD templates with automated source and binary security scanning for 50+ Flutter projects. Teams opt in with CI variables and change no pipeline files.
- Mentored 15+ developers and led AI-native engineering sessions for a 200+ person engineering organization.
- Led delivery of 15+ Flutter apps across banking, payments and enterprise clients, and authored the open-source Flutter SDK for the SSLCommerz payment gateway.

---

## Research

**Interests:** software engineering for AI, empirical software engineering (mining software repositories, CI/CD), on-device LLM security, and NLP.

- **CI Doctor** — LLM diagnosis of mobile CI failures; paper draft and dataset release in progress. Next: a security study of prompt injection through CI logs.
- **On-device LLM IP exposure** — automated APK analysis pipeline and a labeled taxonomy, piloted on F-Droid apps; scaling and validation in progress.
- **Published:** _Emotion Detection and Empathetic Response Generation in Bengali Chatbots with Transformer Based mBERT_, ICCIT 2025 ([IEEE Xplore](https://ieeexplore.ieee.org/document/11490177)).

---

## Stack

|                       |                                                                                                    |
| --------------------- | -------------------------------------------------------------------------------------------------- |
| **Mobile**            | Flutter, Dart, Kotlin / Jetpack Compose, Swift / SwiftUI, Android Keystore, Secure Enclave         |
| **Security**          | MobSF, mobsfscan, Play Integrity, device and token binding, secret redaction, PCI-DSS-aware design |
| **CI/CD and release** | GitLab CI, GitHub Actions, Jenkins, Bitbucket Pipelines, Codemagic, Docker                         |
| **AI and agents**     | LLM tool-calling, LangGraph, Gemini / Claude / OpenAI APIs, Ollama, MCP, agentic workflows         |
| **Backend and data**  | Node.js / Express, Socket.IO, MongoDB Atlas, Python (FastAPI), REST, GraphQL, Firebase, SQLite     |

---

**Education:** M.Sc. Computer Science, Jahangirnagar University · B.Sc. Computer Science, BAIUST (CGPA 3.87/4.00)

**Open to** senior mobile, mobile-security and applied-AI engineering roles, and to research collaboration on software engineering for AI, empirical studies of CI/CD, and on-device ML security.

Outside work: football.
