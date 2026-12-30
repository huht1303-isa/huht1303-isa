### Hi, I'm Isa (Haotong Hu)

CS student at UCLA (class of 2029). I'm into AI, mostly the training side: getting models to learn something useful and figuring out why they don't. I'm also interested in product, meaning how AI actually ends up in front of people.

**What I'm working on**

<details>
<summary><b>ACM AI at UCLA</b>: Operations Director. I help run workshops and hackathons</summary>
<br>

- Co-hosted an ACM AI × Google Gemini workshop
- "AI in Practice" joint event with Product Space
- Full-day AI hackathon with 70+ attendees

</details>

**Recently**

<details>
<summary><b>Sign language translation @ <a href="http://uclalemur.com">Lemur Lab, UCLA</a></b>: trained Uni-Sign and mT5 models on How2Sign, experimented with GRPO and DPO (Mar – Sep 2026) · <a href="https://github.com/huht1303-isa/preference-alignment-translator">Independent implementation</a></summary>
<br>

Real-time sign language → text translation. I owned the training side of the project.

- Fine-tuned **Uni-Sign** and **mT5-base** on the How2Sign dataset (NVIDIA Titan RTX and DGX Spark, CUDA 12.2)
- Designed a **GRPO reward model** that uses the semantic weight of words and source–target alignment strength for better credit assignment
- Ran 10 comparison experiments on cross-modal alignment and information loss. Best fine-tuned run: **BLEU-4 14.43**
- Tested **DPO** variants for adding context during training. Best: **BLEU-4 23.05**
- Built infra for multi-day training: idle-GPU detection, auto-launch, early stopping and fault recovery. Also fixed video-loading bugs and distributed-training deadlocks

</details>

<details open>
<summary><b>AI agent platform @ Agilean (intern)</b>: scheduling and worker registration for an internal R&D agent platform (Jul – Oct 2026)</summary>
<br>

- Designed a Jenkins-style **inbound agent** architecture, moving the platform from local config to flexible scheduling
- Built the end-to-end pipeline for multi-worker registration, environment provisioning and session scheduling
- Built a **Plan-to-Repo** framework that plugs AI into existing dev workflows, with progress updates, decision points and result validation
- Validated the platform on real enterprise projects (e.g. a Frappe/Lending management system)

**Selected Projects**

These standalone demos illustrate concepts I worked on during my Agilean internship.

- [Distributed Agent Worker](https://github.com/huht1303-isa/distributed-agent-worker)
  — Distributed task scheduling and worker management.
- [Plan to Repo](https://github.com/huht1303-isa/plan-to-repo)
  — Automated project planning and repository scaffolding.
- [MCP Database Scanner](https://github.com/huht1303-isa/mcp-database-scanner)
  — Read-only database schema discovery using MCP.
- [Agent Provisioning](https://github.com/huht1303-isa/agent-provisioning)
  — Agent lifecycle management and resource allocation simulation.

</details>

**Before that**

<details>
<summary><b>Self-Reflective RAG</b> · <a href="https://aircconline.com/csit/papers/vol14/csit141402.pdf">Read paper (PDF)</a> · <a href="https://github.com/huht1303-isa/self-reflective-rag">Code &amp; walkthrough</a> · First author, CSEIT 2024 · Lead inventor on the patent application</summary>
<br>

**Student researcher · Jan 2024 – Sep 2025**

Which is harder for a retrieval-augmented generation system — answering questions across topics or going deeper on one?

- I built a **LangChain** workflow in Python that filters web passages, asks ChatGPT to draft an answer from each relevant passage, and combines drafts that address the question.
- **Across topics**, the system answered three questions accurately in one prompt. As we added more questions, the relevance check began discarding useful sources.
- **Within one topic**, we added one detail at a time to the question. The answers stayed accurate and complete throughout that experiment.

**Paper** · [A Self-Reflective Retrieval Augmented Generation System to Eliminate Hallucination in LLM Generation](https://doi.org/10.5121/csit.2024.141402)<br>
Haotong Hu and Garret Washburn · [CSEIT 2024](https://csitcp.net/volume/1414), London, UK · [SciSpace](https://scispace.com/papers/a-self-reflective-retrieval-augmented-generation-system-to-6ny0xqfz9etw)

**Patent application** · Lead inventor, Self-RAG algorithm (#63/663,192)

</details>

<details>
<summary><b>Personal knowledge base web app</b>: a full-stack app for asking questions about your own documents (2023)</summary>
<br>

- Upload your own documents and ask questions about them, so answers come from your data and not from what the model makes up
- OpenAI API plus vector search over the uploaded documents
- Took it end to end: from figuring out the user pain point, through data processing and indexing, to deployment

</details>

<details>
<summary><b>NLP research</b>: mining adverse drug reactions from social media text (ICBioMed 2022; SPIE, 2023)</summary>
<br>

- Published *Natural language processing: mining adverse drug reactions from medical texts* in *Proceedings of SPIE*, Vol. 12611, Article 126110S (2023)
- Conference: Second International Conference on Biological Engineering and Medical Science (ICBioMed 2022), Oxford, United Kingdom, November 7–13, 2022
- Publication links: [DOI: 10.1117/12.2669576](https://doi.org/10.1117/12.2669576) · [SPIE Digital Library](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/12611/126110S/Natural-language-processing--mining-adverse-drug-reactions-from-medical/10.1117/12.2669576.full)
- Used CNNs and RNNs for fine-grained event detection on noisy Twitter/X data
- Ran ablation studies to find which architecture best catches rare signals in unstructured text
- Mentored by Prof. David Woodruff (CMU) through the Algorithms for Big Data program

</details>

<details>
<summary><b>Student Council President</b> @ BASIS Bilingual School Shenzhen (2024–25)</summary>
<br>

- Ran school-wide events, including a hackathon with an AI track for 100+ students. I wrote the rules and scoring rubric and ran it end to end, from registration and team matching through demos
- Main liaison to school administration. Built a feedback workflow (surveys → prioritization → monthly updates) and an ops knowledge base so the council stopped redoing the same work

</details>

**Awards**

- HiMCM Honorable Mention (mathematical modeling), 2022
- IgniteCS Programming Expo, 2nd place, 2023
- President's Volunteer Service Award (Gold), 2025

**Stuff I use**

Python · PyTorch · DeepSpeed · C++ · TypeScript · React · Node.js

---

Resume: [English](./Haotong_Hu_Resume_EN_1.pdf) · [中文](./Haotong_Hu_Resume_CN_1.pdf) · Reach me at isahht0621@g.ucla.edu.
