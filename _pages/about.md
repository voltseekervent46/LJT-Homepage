---
permalink: /
title: "Junteng Liu"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I am a first-year PhD candidate at the HKUST NLP Group. My research focuses on natural language processing and machine learning. My research interests include LLM Reasoning and Reinforcement Learning, Hallucination in Vision-Language Models (VLM), and LLM truthfulness and Interpretability.

## Academic Background

- **Ph.D. in Computer Science**, Hong Kong University of Science and Technology, 2024–Present
- **B.Eng.**, Shanghai Jiao Tong University, 2020–2024; graduated in June 2024
- **Zhiyuan Honor Scholarship**, Shanghai Jiao Tong University

PhD supervisor: Professor Junxian He, HKUST NLP Group; Professor Junxian He previously advised me during my undergraduate studies at SJTU.

## Research Experience

- **Research Intern**, MINIMAX, February 2025–Present
- **Research Intern**, Tencent WXG, June 2024–September 2024; advised by Zifei Shan
- **Research Intern**, Shanghai AI Lab, June 2023–December 2023; advised by Prof. Yu Cheng

## Research Interests

- Natural Language Processing and Machine Learning
- LLM Reasoning and Reinforcement Learning
- Hallucination in Vision-Language Models (VLM)
- LLM Truthfulness and Interpretability

## Skills

- Natural Language Processing
- Machine Learning

## Publications

{% assign publications = site.publications | sort: "year" | reverse %}
<ul>
{% for publication in publications %}
  <li>
    <strong><a href="{{ publication.url | relative_url }}">{{ publication.title }}</a></strong> — {{ publication.venue }}, {{ publication.year }} — {{ publication.role }}<br>
    <small>{{ publication.citation }}</small>
  </li>
{% endfor %}
</ul>

## Contact

- **Email:** [jliugi@connect.ust.hk](mailto:jliugi@connect.ust.hk)
- **GitHub:** [Vicent0205](https://github.com/Vicent0205)
- **Google Scholar:** [Google Scholar profile](https://scholar.google.com/citations?hl=en&user=tbK9jl4AAAAJ&view_op=list_works&sortby=pubdate)
- **X:** [@junteng88716710](https://x.com/junteng88716710)
