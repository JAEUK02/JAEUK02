# Hi, I'm Jaeuk Lee

I work at the intersection of product planning, full-stack development and UX, building international-education platforms and applied AI prototypes that translate user needs into reliable workflows. My academic background combines International Studies and Information Systems at Hanyang University.

**[LinkedIn](https://www.linkedin.com/in/jaeuk-lee-4723a9305) · [Email](mailto:dlwodnr0223@gmail.com)**

## Product work in international education

I lead product planning, UX design and hands-on, AI-assisted implementation of international-education services, from student discovery to admissions and university–agency operations. The projects have different release states and are not presented as one fully integrated production system.

| Project | What I built and contributed | Status |
| --- | --- | --- |
| **UNIE.KR — 2027 platform renewal** | Multilingual student journey, programme discovery, education-fair registration, appointment booking, counselling, role-based student management and responsive UI | Major workflows implemented; preparing the new release and final localisation |
| **CAU Global — international admissions** | Applicant dashboard, guided applications, document review and correction, staff workflow, admissions-result and registration guidance | Implemented and tested in development / preview; operational launch planned |
| **[UNIE-LINK](https://unie-link.com/) — university–agency CRM** | Event and meeting workflows, partner discovery, consultation records, follow-up communication, resource management and multilingual workspace UX | Live service; continued production improvements |
| **UNIO — agency workspace** | Student pipeline, list and board views, programme discovery and organisation-scoped workflows | Working prototype; selected concepts inform UNIE-LINK |
| **UNIONSYS — admissions administration** | Multi-role applicant, university staff, reviewer and administrator workflows; document review, progress tracking and reporting | Working prototype; production readiness is a separate milestone |

My focus is end-to-end product delivery: translating institution and user requirements into clear workflows, designing consistent interfaces, implementing them with development tools, and validating role boundaries, data flows and responsive behaviour. I distinguish verified development and preview results from production deployment and real-world outcomes.

### Earlier work

- **[UNIE website](docs/unie-website.md):** Homepage design and Bubble implementation with custom HTML/CSS, aligned with the planning team. [Public website](https://unie.kr/) · [FAQ](https://unie.kr/faq).
- **[Scholarship exploration tool](docs/scholarship-tool.md):** Student conversations in Mongolia informed my proposal to make scholarship examples clearer and connect student interest with counselling. The team prototype explored lead collection and analytics; universities determine actual scholarship awards.

The company project repositories are private. These summaries share product-level contributions only; source code, operational configurations, credentials and individual applicant/partner data are not published.

## Start with School Buddy (public code)

[School Buddy](https://github.com/JAEUK02/schoolbuddy) is a team hackathon prototype for multicultural families navigating Korean school notices. It explores the gap between translating a term and explaining what a parent needs to do.

- **Representative implementation:** [`test_jaeuk.py` on `model_optimization`](https://github.com/JAEUK02/schoolbuddy/blob/model_optimization/test_jaeuk.py) connects Gemini image OCR, PDF text extraction, S3 notice JSON, multilingual summaries, Titan embeddings, and PostgreSQL/pgvector retrieval.
- **My public contribution record:** [commit `ab3f202`](https://github.com/JAEUK02/schoolbuddy/commit/ab3f202c9e1f62416e17991163bf95d8fd2b82e3), adding the integrated experiment to this team fork. Shared implementation and contributor histories are explained in the project README.
- **Review route:** start with the repository README for the architecture and branch map. `main/app.py` is an earlier Nova Lite FAQ variant; the integrated OCR/RAG experiment is on a separate branch.
- **Reliability follow-up:** [merged PR #1](https://github.com/JAEUK02/schoolbuddy/pull/1) adds notice validation, accurate indexing status, and DB cleanup. The [setup and offline test guide](https://github.com/JAEUK02/schoolbuddy/blob/model_optimization/docs/notice-development.md) records **23 offline tests and 40 subtests passed** with mocks; live integration remains unverified.

The project implements four language choices and document-context Q&A. It remains a prototype: retrieval quality, translation accuracy, and production operation are separate evaluation tasks.

## Other public work

| Project | What to inspect | Scope |
| --- | --- | --- |
| [SecurityProject-IDS-](https://github.com/JAEUK02/SecurityProject-IDS-) | CIC-IDS2017 preprocessing, Logistic Regression / Random Forest / LightGBM / GRU autoencoder comparisons, and archived evaluation outputs | Course project notebooks; results have reproducibility limits described in the README |
| [RT-IoT2022](https://github.com/JAEUK02/RT-IoT2022) | Random Forest multiclass classification, per-class metrics, feature importance, and PCA plots | Offline notebook study of IoT traffic |
| [Django2025](https://github.com/JAEUK02/Django2025) | Content models, list/detail views, signup/login, and comment-flow code | Web coursework; comment-flow regression tests and limitations are documented |
| [Andorid2025](https://github.com/JAEUK02/Andorid2025) | Java Android number-memory game, dynamic layouts, touch events, and UI-thread updates | Android coursework |

## Technologies in these projects

**Python · Streamlit · AWS Bedrock / S3 · Gemini · PostgreSQL / pgvector · pandas · scikit-learn · LightGBM · TensorFlow · Django · Java / Android · React / TypeScript / Next.js / TanStack / Vite / Tailwind · Supabase / Prisma · Bubble · Google Sheets · GA4**

The project links show where each technology is used. Team prototypes, notebook studies, and coursework are identified in their READMEs so that implementation and limitations can be reviewed together.

## Background

- Hanyang University: International Studies and Information Systems.
- Exchange-study background: University of Sheffield and Waseda University.
- Deloitte Data Analytics Job Simulation through Forage: a training simulation.

日本語サマリー：国際教育分野の多言語Webサービス、入学支援システム、B2B CRMの企画・開発・UX設計に取り組んでいます。公開リポジトリではAIプロトタイプや実装・検証の記録もご覧いただけます。
