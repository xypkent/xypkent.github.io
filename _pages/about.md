---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<span class='anchor' id='about-me'></span>

I am a PhD student at the <a href="https://www.hkust-gz.edu.cn/">Hong Kong University of Science and Technology (Guangzhou)</a>. My primary supervisor is Professor <a href="https://luoyuyu.vip/">Yuyu Luo</a>, and my co-supervisor is Professor <a href="https://sites.google.com/view/chuxiaowen/home">Xiaowen Chu</a>. My current research interests focus on **data agents** and **intelligent data visualization**.

My research aims to develop intelligent systems that can autonomously interact with data and create effective visualizations, enabling both experts and non-experts to effectively explore and understand complex data through advanced AI-powered techniques.


# 🔥 News
- *2026.12*: &nbsp;🎉🎉 Our paper "DataVista" has been accepted at ICLR 2027!
- *2026.10*: &nbsp;🎉🎉 We released "DataVista," a benchmark for diagnosing multimodal LLMs on data video understanding!
- *2026.08*: &nbsp;🎉🎉 Our long paper "DataMagic" has been accepted by IEEE VIS 2026!
- *2026.08*: &nbsp;🎉🎉 We released "DataSpace," a benchmark for verifiable data-agent analytics over heterogeneous workspaces!
- *2026.06*: &nbsp;🎉🎉 Our demo paper "DataMagic" has been accepted by VLDB 2026!
- *2026.04*: &nbsp;🎉🎉 Our paper "IGenBench" has been accepted by ACL 2026!
- *2026.03*: &nbsp;🎉🎉 Our system demonstration "ViviDoc" has been accepted by ACL 2026!
- *2026.03*: &nbsp;🎉🎉 We are hosting the [KDD Cup 2026](https://dataagent.top/) (Data Agents for Complex Data Analysis Track)!
- *2026.03*: &nbsp;🎉🎉 Our demo paper "DeepEye" has been accepted by SIGMOD 2026!
- *2026.01*: &nbsp;🎉🎉 Our paper "VisJudge-Bench" has been accepted by ICLR 2026!
- *2025.06*: &nbsp;🎉🎉 Our paper "ChartMark" has been accepted by IEEE VIS 2025!
- *2024.06*: &nbsp;🎉🎉 Our paper "HAIChart" has been accepted by VLDB 2024!

# 📝 Selected Publications

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2027</div><a href="/images/datavista.png"><img src='images/datavista.png' alt="DataVista capability hierarchy and construction pipeline" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[DataVista: Diagnosing Multimodal LLMs on Data Video Understanding](https://arxiv.org/abs/2610.11993)

**Yupeng Xie**, Zhenyang Wang, Jiayi Zhu, Yinghao Tang, Zhouan Shen, Yiyu Chen, Yuyu Luo

*International Conference on Learning Representations (ICLR)*, 2027

[[**arXiv**]](https://arxiv.org/abs/2610.11993) [[**GitHub**]](https://github.com/HKUSTDial/DataVista)
- DataVista is the first benchmark for evaluating multimodal LLMs on data video understanding.
- It contains 961 real-world data videos and 6,775 questions under a three-level capability framework with 10 question types.
- Evaluation of 19 MLLMs shows the best model still lags human experts, especially on causal reasoning and narrative structure.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IEEE VIS 2026</div><a href="/images/datamagic-vis-system-overview.png"><img src='images/datamagic-vis-system-overview.png' alt="DataMagic system overview" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[DataMagic: Authoring Data Videos through Declarative Multi-Agent Orchestration](https://datamagic-home.github.io/)

**Yupeng Xie**, Zhenyang Wang, Liangwei Wang, Jiayi Zhu, Zhouan Shen, Yuyu Luo

*IEEE Visualization and Visual Analytics (VIS), Long Paper*, 2026

[[**Project**]](https://datamagic-home.github.io/) [[**arXiv**]](https://arxiv.org/abs/2609.33403)
- DataMagic is an end-to-end system for authoring data videos from raw tabular data.
- It introduces DVSpec, a declarative specification for binding data, visual elements, and animation behavior.
- Its Generate-then-Orchestrate multi-agent framework separates content generation from global narrative coordination.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">VLDB 2026</div><a href="/images/datamagic.png"><img src='images/datamagic.png' alt="sym" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[DataMagic: Transforming Tabular Data into Data Insight Video](https://datamagic-home.github.io/)

**Yupeng Xie**, Chen Ma, Zhenyang Wang, Liangwei Wang, Jiayi Zhu, Chuxuan Zeng, Zhouan Shen, Boyan Li, Yuyu Luo

*Proceedings of the VLDB Endowment (Demo)*, 2026

[[**Project**]](https://datamagic-home.github.io/) [[**arXiv**]](https://arxiv.org/abs/2606.20388)
- DataMagic is an end-to-end interactive system that transforms raw tabular data and natural language queries into narrative data-insight videos.
- Introduces DVSpec, a declarative specification that binds visual and animation elements to underlying data fields, ensuring data fidelity and provenance.
- Adopts a Generate-then-Orchestrate multi-agent architecture and supports three interaction modes with provenance-based data Q&A.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">VINCI 2026</div><a href="/images/videomaster.png"><img src='images/videomaster.png' alt="VideoMaster workflow for planning, rendering, and editing a data video" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[VideoMaster: Directing Data Videos with Cinematic Narrative](https://vinci-symp.org/schedule.html)

Yile Luo, **Yupeng Xie**<sup>✉</sup>, Weikai Yang<sup>✉</sup><br>
<small>✉ Corresponding authors</small>

*International Symposium on Visual Information Communication and Interaction (VINCI)*, 2026

🏆 [**Best Paper (Technical Paper Track)**](https://vinci-symp.org/awards.html)

VideoMaster uses ten cinematic narrative patterns to guide how a data video sequences evidence, builds suspense, and reveals its findings.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><a href="/images/dataspace.png"><img src='images/dataspace.png' alt="DataSpace benchmark overview" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[DataSpace: Benchmarking Data Agents for Verifiable Analytics over Heterogeneous Workspaces](https://arxiv.org/abs/2608.03451)

Boyan Li, Zhuowen Liang, **Yupeng Xie**, Xiaotian Lin, Tianqi Luo, Xinyu Liu, Yizhang Zhu, Zhangyang Peng, Yuan Li, Zhengxuan Zhang, Jiayi Zhang, Nan Tang, Guoliang Li, Yuyu Luo

*arXiv preprint arXiv:2608.03451*, 2026

[[**arXiv**]](https://arxiv.org/abs/2608.03451) [[**GitHub**]](https://github.com/HKUSTDial/DataSpace) [[**Dataset**]](https://huggingface.co/datasets/HKUSTDial/DataSpace)

🏆 **Official Evaluation Benchmark for the KDD Cup 2026 Data Agents for Complex Data Analysis competition**
- DataSpace contains 410 cross-language tasks and 7,439 artifacts totaling approximately 15 GB across CSV, JSON, SQLite, Markdown, PDF, and video.
- It evaluates whether data agents can discover heterogeneous evidence and produce complete, verifiable tabular results.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACL 2026</div><a href="/images/IGENBENCH.png"><img src='images/IGENBENCH.png' alt="sym" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[IGenBench: Benchmarking the Reliability of Text-to-Infographic Generation](https://igen-bench.vercel.app/)

Yinghao Tang, Xueding Liu, Boyuan Zhang, Tingfeng Lan, **Yupeng Xie**, Jiale Lao, Yiyao Wang, Haoxuan Li, Tingting Gao, Bo Pan, Luoxuan Weng, Xiuqi Huang, Minfeng Zhu, Yingchaojie Feng, Yuyu Luo, Wei Chen

*Annual Meeting of the Association for Computational Linguistics (ACL)*, 2026

[**Project**](https://igen-bench.vercel.app/)
- IGenBench is the first benchmark for evaluating reliability in text-to-infographic generation.
- It contains 600 curated test cases across 30 infographic types with automated reliability verification.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACL 2026 Demo</div><a href="/images/vividoc.png"><img src='images/vividoc.png' alt="ViviDoc system overview" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[Demonstrating ViviDoc: Generating Interactive Documents through Human-Agent Collaboration](https://vividoc-homepage.vercel.app/)

Yinghao Tang, **Yupeng Xie**, Yingchaojie Feng, Tingfeng Lan, Wei Chen

*Annual Meeting of the Association for Computational Linguistics (System Demonstrations)*, 2026

[[**Project**]](https://vividoc-homepage.vercel.app/) [[**arXiv**]](https://arxiv.org/abs/2603.27991)
- ViviDoc helps users create interactive documents through a human-agent collaborative workflow.
- Its editable DocSpec representation gives authors control over content structure and interactive behavior before implementation.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">SIGMOD 2026</div><a href="/images/deepeye.png"><img src='images/deepeye.png' alt="sym" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[DeepEye: A Steerable Self-driving Data Agent System](#)

Boyan Li, Yiran Peng, **Yupeng Xie**, Sirong Lu, Yizhang Zhu, Xing Mu, Xinyu Liu, Yuyu Luo

*ACM SIGMOD International Conference on Management of Data (Demo)*, 2026

- 🏅 *Silver Medal, 51st Geneva International Exhibition of Inventions*
- 🏆 *Best Open-source Project Award, AI Agent 2025 Competition*
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2026</div><a href="/images/abstract.png"><img src='images/abstract.png' alt="sym" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[VisJudge-Bench: Aesthetics and Quality Assessment of Visualizations](https://github.com/HKUSTDial/VisJudgeBench)

**Yupeng Xie**, Zhiyang Zhang, Yifan Wu, Sirong Lu, Jiayi Zhang, Zhaoyang Yu, Jinlin Wang, Sirui Hong, Bang Liu, Chenglin Wu, Yuyu Luo

*International Conference on Learning Representations (ICLR)*, 2026

[**GitHub**](https://github.com/HKUSTDial/VisJudgeBench)
- VisJudge-Bench is the first comprehensive benchmark for evaluating MLLMs' performance in assessing visualization aesthetics and quality.
- Contains 3,090 expert-annotated samples covering single visualizations, multiple visualizations, and dashboards across 32 chart types.
- We propose VisJudge, a model that significantly narrows the gap with human judgment compared to GPT-5.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IEEE VIS 2025</div><a href="/images/chartmark.png"><img src='images/chartmark.png' alt="sym" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[ChartMark: A Structured Grammar for Chart Annotation](https://chartmark.github.io/)

Yiyu Chen, Yifan Wu, Shuyu Shen, **Yupeng Xie**, Leixian Shen, Hui Xiong, Yuyu Luo

*IEEE Visualization and Visual Analytics (VIS) Short Paper*, 2025

[**Project**](https://chartmark.github.io/)
- ChartMark is a high-level grammar for chart annotation with declarative JSON syntax.
- Provides automatic positioning and supports multiple annotation techniques.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">VLDB 2024</div><a href="/images/haichart.png"><img src='images/haichart.png' alt="sym" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[HAIChart: Human and AI Paired Visualization System](https://www.vldb.org/pvldb/vol17/p3178-luo.pdf)

**Yupeng Xie**, Yuyu Luo, Guoliang Li, Nan Tang

*Proceedings of the VLDB Endowment 17 (11), 3178–3191, 2024*

[**GitHub**](https://github.com/HKUSTDial/HAIChart)
- HAIChart is a novel human-AI paired visualization system that combines the strengths of human expertise and AI capabilities.
- The system enables interactive and collaborative data visualization creation between humans and AI.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Journal of Software 2024</div><a href="/images/navi_overview.png"><img src='images/navi_overview.png' alt="sym" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[Navi: A Natural Language-powered Data Analytics System](https://www.jos.org.cn/jos/article/abstract/7074?st=alljournals)

**Yupeng Xie**, Yuyu Luo, Jianhua Feng

*Journal of Software*, 2024, 35(3)  
🏆 *《软件学报》2024年高被关注研究论文*

- Navi is a natural language-powered data analytics system with modular design: data querying, visualization generation, and visualization exploration.
- Uses natural language as a unified interface and a task scheduler for effective module collaboration.
- Proposes Monte Carlo Tree Search-based automated visualization exploration with domain-knowledge pruning and composite reward functions.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Journal of Software 2024</div><a href="/images/vis_survey.png"><img src='images/vis_survey.png' alt="sym" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[Intelligent Data Visualization Analysis Techniques: A Survey](https://www.jos.org.cn/jos/article/abstract/6911)

Yuyu Luo, Xuedi Qin, **Yupeng Xie**, Guoliang Li

*Journal of Software*, 2024, 35(1): 356-404  
🏆 *《软件学报》2024年高被关注综述论文*

- A comprehensive survey on intelligent data visualization analysis techniques.
- Covers data preparation, visualization generation, and analysis recommendation methods.
</div>
</div>

# 🎖 Honors and Awards
- **Silver Medal**, 51st Geneva International Exhibition of Inventions, *DeepEye Data Agent System*, 2026
- **Silver Medal**, 51st Geneva International Exhibition of Inventions, *Low-Altitude Economy Ground-Air Collaborative Delivery Digital Twin Platform*, 2026
- **First Place**, Greater Bay Area Seven Universities Joint Graduate Academic Poster Competition, 2025
- **National Scholarship** (Top 2%)
- **China Telecom Scholarship · Fly Young Award** (Top 1%)
- **National Encouragement Scholarship** (Top 30%)
- Second Prize at National Level, First Prize at Provincial Level in **Lanqiao Cup National Programming Contest**
- Second Prize in **National College Students' Mobile Internet Application Development Innovation Competition**
- Second Prize at National Level, Grand Prize at Provincial Level in **National E-Business Innovation Competition**

# 🤝 Academic Service

- **Reviewer:** CVPR 2027, ICML 2027, NeurIPS 2026 (**Top Reviewer**), ICLR 2026
- **Program Committee Member:** IJCAI 2027, ADS 2026 (VLDB Workshop)
- **Committee Chair (Publicity & Data):** KDD Cup 2026, Data Agents Track

# 📖 Educations
- *2025.03 - now*, PhD in Data Science and Analytics, Hong Kong University of Science and Technology (Guangzhou), Guangzhou, China.
- *2021.09 - 2024.06*, Master in Artificial Intelligence, Qinghai University, Xining, China.

# 💼 Experience
- *2023.09 - 2025.02*, Visiting Student, Hong Kong University of Science and Technology (Guangzhou), Guangzhou, China. Supervised by Assistant Professor Yuyu Luo.
- *2018.09 - 2020.05*, Java Developer, Guangdong Xingfu Century Group, Guangzhou, China.

---

<p style="text-align: center; font-size: 0.9em; color: #666;">
This website is based on the <a href="https://github.com/RayeRen/acad-homepage.github.io">AcadHomepage</a> template.
</p>
