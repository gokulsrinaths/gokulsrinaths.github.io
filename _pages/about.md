---
layout: about
title: about
permalink: /
subtitle: Founding Engineer, Cardinal LifeCare Consulting. M.S. Computer Science, <a href="https://www.cpp.edu/">Cal Poly Pomona</a>. Prospective PhD student in trustworthy generative AI.

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Founding Engineer, Cardinal LifeCare Consulting</p>
    <p>Pomona, California</p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false
  scrollable: true
  limit: 5

latest_posts:
  enabled: false
  scrollable: true
  limit: 3
---

I finished my M.S. in Computer Science at California State Polytechnic University, Pomona in May 2025, after a B.Tech in Computer Science and Engineering at Vellore Institute of Technology, Chennai, and have been doing research full time since, alongside industry work: first as an applied AI engineer at PareIT, where I built the production LLM pipeline for 500-page medical records, and now as founding engineer at Cardinal LifeCare Consulting, building an ADHD-focused learning platform. During the M.S. I worked as a research assistant in three Cal Poly labs (autonomous systems, an NSF-funded engineering-education project, and NLP with Dr. Lan Yang) and spent a summer with the YuCCA Lab at UC Merced; since November 2025 I have also built the Effectors discovery platform for Dr. Eunsook Park's lab at the University of Wyoming. I am applying to PhD programs for fall 2027.

My research asks one question: **when do generative models look right while quietly being wrong?** I study drift, the class of failures that standard checks miss, and I build the instruments to detect it. In [Consensus Drift](https://aclanthology.org/2026.emnlp-main.1689/) (EMNLP 2026) I showed that a single semantically salient minority statement can override majority evidence when LLMs aggregate conflicting jurors, while plain majority voting never does. In [The Drift Kernel](https://openaccess.thecvf.com/content/CVPR2026/html/Ram_The_Drift_Kernel_Why_Diffusion_Models_Change_Even_When_Told_CVPR_2026_paper.html) (CVPR 2026) I showed that diffusion models alter an image even under a null instruction, with drift growing quadratically in noise strength across 120,000 samples, and released NoOp-Bench. In [The Validity–Fidelity Gap](https://aclanthology.org/2026.findings-aacl.107/) (Findings of IJCNLP-AACL 2026) I showed that structured-extraction pipelines can keep perfect JSON validity while extraction fidelity collapses under redundant context. [Citation Drift](https://aclanthology.org/2025.wasp-main.20/) measures how references mutate or get fabricated across multi-turn conversations, and [Zero-to-Forecast](https://neurips.cc/virtual/2025/loc/san-diego/130445) (NeurIPS 2025 workshop) forecasts time series directly from natural-language descriptions.

Broader interests: LLM evaluation and reproducibility, interpretability, reasoning, multi-agent systems, and fairness in AI.

Outside of research I build things, usually at hackathons: a multi-agent chat simulator at the Nous RL Environments Hackathon, an autonomous AI engineering team for the Claude Code hackathon, and placings at ElevenHacks (second and third), Treeline Hacks, and the YC x Manufact MCP Hackathon, and third-place finishes at the Caltech Longevity Hackathon and at Cal Poly Pomona's Avanade-sponsored [AI for a Better Future hackathon](https://www.cpp.edu/cba/news/ai-for-a-better-future-cal-poly-pomona-hosts-transformative-hackathon-and-ai-fair.shtml). I review for [NeurIPS 2026](https://neurips.cc/Conferences/2026/ProgramCommittee) and for workshops at NeurIPS 2025 (DynaFront, Regulatable ML), WACV 2026 (LLVM-AD), and EACL 2026 (HeaLing), and received a CVPR 2026 Broadening Participation Scholarship.
