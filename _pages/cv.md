---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

[Download my CV as a PDF]({{ base_path }}/files/Ranga_Baminiwatte_CV.pdf)

Summary
======
Ph.D. candidate developing AI and data science solutions for complex biomedical problems. My current research focuses on representation learning for graph-based omics data and medical images.

Education
======
* **Ph.D. in Biomedical Data Science and Informatics**, Clemson University & Medical University of South Carolina, 2023 – 2028 (expected)
* **M.S. in Biomedical Data Science and Informatics** (en route to Ph.D.), Clemson University & Medical University of South Carolina, 2023 – 2025
* **B.S. in Applied Mathematics and Computer Science** (Data Science and Business Analytics track), Higher School of Economics, Moscow, 2018 – 2023

Experience
======
* **Graduate Researcher**, Clemson University, Aug 2023 – present
  * Develop AI and statistical methods for improving disease understanding, medical image analysis and biomedical knowledge representation.
  * Designed and maintained deep learning pipelines, including data preprocessing, GPU-optimized training, hyperparameter search and analytical reporting.
  * Selected projects: [PhenoGnet](https://github.com/masino-lab/PhenoGnet) (graph contrastive learning for disease similarity) and [ProtoGestalt](https://github.com/masino-lab/protogestalt) (interpretable prototypes for dysmorphic facial features).

* **Research Assistant**, Higher School of Economics, Moscow, Jan 2023 – Aug 2023
  * Developed machine learning models for scientific and applied research questions in linguistics and physics.
  * Conducted data engineering and evaluation workflows across complex multi-sensor datasets.

* **Teaching Assistant**, Higher School of Economics, Moscow, Aug 2020 – Dec 2022
  * Supported instruction in optimization and English language courses, guiding students through theoretical and applied assignments.

* **Student Intern**, Raiffeisen Bank Russia, Moscow, Nov 2020 – May 2021
  * Researched blockchain-based compliance validation systems integrating smart contracts and SQL-backed databases for secure corporate settlements.

Skills
======
* **Programming:** Python, R, C++, SQL
* **Frameworks:** PyTorch, TensorFlow, scikit-learn, PyTorch Geometric, Deep Graph Library (DGL)
* **Tools:** Linux, SLURM, Flask, Git, agentic coding tools (mainly Claude Code)
* **Domains:** Graph ML, computer vision, statistical modeling, applied multiomics

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Talks and posters
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>

Awards and scholarships
======
* **Apr 2026:** Outstanding Biomedical Data Science and Informatics Ph.D. Student, Clemson University
* **Sep 2025:** Excellence in Communications Award, Clemson University High-Performance Computing Poster Competition
* **Aug 2023:** Graduate Research Assistantship, Clemson University
* **Jan 2023:** Open Doors: Russian Scholarship Project
* **Aug 2017:** Russian Federation State Scholarship for International Students

Service
======
* Peer reviewer for computational genomics manuscripts
