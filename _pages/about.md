---
permalink: /
title: ""
excerpt: "Yihang Lin — Undergraduate student at Nankai University working on AI for Software Engineering."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<span class='anchor' id='about-me'></span>

I am an undergraduate student majoring in Software Engineering at **Nankai University**.

My research interests lie in **AI for Software Engineering (AI4SE)**, with a particular focus on the **reliability and evaluation of LLM-based agents**. My recent work explores how to diagnose and recover from agent failures, as well as how to evaluate automated software repair through executable verification.

<span class='anchor' id='news'></span>

# 🔥 News

- **[Dec. 2026]** Our report on the **Build-Bench Challenge** was accepted at ICSE 2027.
- **[Sep. 2026]** Received the Huameng Scholarship (1% selection rate).
- **[Jul. 2026]** Our paper **“Debugging the Debuggers”** was accepted at ASE 2026.
- **[Apr. 2026]** Began leading a student innovation project on multimodal AgentOps monitoring and automated root-cause analysis.

<span class='anchor' id='publications'></span>

# 📝 Publications

<div class='paper-box'>
<div class='paper-box-image'>
<div>
<div class="badge">ICSE 2027 · CCF A</div>
<a href="images/publications/buildbench-icse27.png"><img src='images/publications/buildbench-icse27.png' alt="Build-Bench: independent verification of an agent's patch on a clean source tree" width="100%"></a>
</div>
</div>
<div class='paper-box-text' markdown="1">

**Build-Bench Challenge: Organizing and Evaluating Cross-Architecture Package Repair Agents**

<span class="paper-time-badge">ICSE 2027 · CCF A</span>

Chenyu Zhao, Shenglin Zhang, Zihao Huang, **Yihang Lin**, An Xu, Chengtai Li, Chetan Bansal, Saravan Rajmohan, Minghua Ma

[[**Project**]](https://aiops-lab-nku.github.io/BuildBench/)

- We tested 19 LLM-based agents on 200 cross-architecture build failures. The hidden test set covered all six migration directions among x86_64, AArch64, and RISC-V.
- Agents worked from source code and initial failure logs without further build feedback. We independently verified repairs by replaying patches on clean source trees and checking the resulting packages.
- The top-ranked agent repaired 156 cases (78.0%). Other agents repaired 31 cases it missed, bringing total coverage to 187 of 200 cases (93.5%).

</div>
</div>

<div class='paper-box'>
<div class='paper-box-image'>
<div>
<div class="badge">ASE 2026 · CCF A</div>
<img src='images/publications/probe-ase26.jpg' alt="PROBE failure-anchored recovery framework" width="100%">
</div>
</div>
<div class='paper-box-text' markdown="1">

[**Debugging the Debuggers: Failure-Anchored Structured Recovery for Software Engineering Agents**](https://arxiv.org/abs/2605.08717)

<span class="paper-time-badge">ASE 2026 · CCF A</span>

Chenyu Zhao, Shenglin Zhang<sup>*</sup>, **Yihang Lin**, Wenwei Gu, Zhimin Chen, Yongqian Sun, Dan Pei, Chetan Bansal, Saravan Rajmohan, Minghua Ma

[[**Paper**]](https://arxiv.org/abs/2605.08717)

- PROBE uses execution traces to diagnose why software engineering agents fail and guide their next attempt.
- Its guidance gate filters out recommendations that lack supporting evidence or require actions beyond the agent’s control.
- Across 257 initially unresolved cases in software repair, enterprise workflows, and AIOps, PROBE achieved 65.37% top-1 diagnosis accuracy and a 21.79% recovery rate.

</div>
</div>

<span class='anchor' id='projects'></span>

# ⚙️ Projects

<div class='paper-box'>
<div class='paper-box-image'>
<div>
<div class="badge">Build-Bench</div>
<img src='images/projects/buildbench.png' alt="Build-Bench package repair and verification workflow" width="100%">
</div>
</div>
<div class='paper-box-text' markdown="1">

**ICSE 2027 Build-Bench Challenge: Evaluation Platform and Infrastructure**

<span class="paper-role-badge">Organizing Team Member</span> <span class="paper-time-badge">Jul. 2026 – Present</span>

[[**Project**]](https://aiops-lab-nku.github.io/BuildBench/) [[**Baseline Code**]](https://github.com/AIOps-Lab-NKU/BuildBench-Agent-Baseline)

- Built a Docker-based validator that replays patches on clean source trees, runs offline builds, and checks package names, versions, and target architectures.
- Implemented concurrent agent execution in isolated environments, designed a common submission protocol, and developed the Starter Kit for local testing.
- Integrated model API access and added submission versioning, eligibility checks, progress tracking, and results visualization to the competition platform.
- The platform supported 65 registered teams and ran 3,800 evaluations for the 19 finalists.

</div>
</div>

<div class='paper-box'>
<div class='paper-box-image'>
<div>
<div class="badge">AgentOps RCA</div>
<img src='images/projects/agentops-rca.png' alt="AgentOps monitoring and root-cause analysis workflow" width="100%">
</div>
</div>
<div class='paper-box-text' markdown="1">

**Multimodal Monitoring and Automated RCA for AgentOps**

<span class="paper-role-badge">Core Leader</span> <span class="paper-time-badge">Apr. 2026 – Present</span>

- Lead the design of a low-intrusion observability pipeline that organizes agent execution traces into aligned Trace–Span timelines.
- Develop reflection-guided root-cause analysis for instruction drift, hallucinations, and tool-use failures, with verified diagnoses feeding prompt- and tool-level repair.
- National Undergraduate Innovation Training Program project, selected as a municipal-level project.

</div>
</div>

<div class='paper-box'>
<div class='paper-box-image'>
<div>
<div class="badge">BlueCare</div>
<img src='images/projects/bluecare.png' alt="BlueCare memory companion workflow" width="100%">
</div>
</div>
<div class='paper-box-text' markdown="1">

**BlueCare: An AI Memory Companion for Older Adults**

<span class="paper-role-badge">Team Member</span> <span class="paper-time-badge">Mar. 2026 – Jul. 2026</span>

[[**Code**]](https://github.com/Nk-Five-Musketeers/aigc_five_men_team)

- Conducted field interviews with older adults to identify user needs and guide feature and interaction design.
- Designed a memory-centered AI companion that combines personalized retrieval, multimodal life-story organization, and conversational interaction to support everyday reminiscence and companionship.
- Developed a privacy-aware memory system that organizes conversations, photographs, relationships, and life events into a structured long-term memory base for personalized recall and story generation.
- Combined local data persistence with speech-enabled DeepSeek dialogue, while exploring offline and on-device capabilities to improve accessibility and protect sensitive personal data in care settings.

</div>
</div>

<div class='paper-box'>
<div class='paper-box-image'>
<div>
<div class="badge">Knowledge Graph RAG</div>
<img src='images/projects/knowledge-graph-rag.png' alt="Knowledge graph question answering and recommendation interface" width="100%">
</div>
</div>
<div class='paper-box-text' markdown="1">

**Knowledge Graph-Enhanced RAG System**

<span class="paper-role-badge">Team Member</span> <span class="paper-time-badge">Sep. 2025 – Feb. 2026</span>

[[**Code**]](https://github.com/terriyyy/Knowledge-Graph-enhanced-RAG-System)

- Built a knowledge graph-augmented question answering pipeline that models frontend technology concepts as a weighted directed graph and retrieves entity-centric relational context to ground LLM-generated responses.
- Designed a graph-based retrieval and recommendation mechanism that traverses incoming and outgoing relations around matched entities, constructs structured knowledge triples for generation, and ranks related concepts by edge weights for relevance-aware recommendation.
- Integrated graph retrieval with DeepSeek-based generation to support knowledge-grounded QA and graph-aware learning path planning, where neighboring concepts are used to generate structured prerequisite, core, and next-step learning recommendations.

</div>
</div>

<span class='anchor' id='education'></span>

# 📖 Education

- **Nankai University** — Undergraduate Student

<span class='anchor' id='beyond-academics'></span>

# 🪽 Beyond Academics

Running is an important part of my life. I have represented Nankai University in several collegiate long-distance relay events, including the **2024 Chinese Universities 100-Mile Relay**, the **2025 Chinese Universities 100-Mile Relay**, and the **2025 Nanjing Universities 100-Kilometer Relay**. I enjoy the patience, rhythm, and teamwork that distance running demands.

Away from research and running, I also enjoy traveling and music.
