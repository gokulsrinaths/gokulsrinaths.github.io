---
layout: page
title: Effectors
description: Structure-based effector discovery pipeline running BLAST, TM-align, and AlphaFold on an HPC cluster.
importance: 5
category: engineering
github: https://github.com/gokulsrinaths/Effectors
---

Research infrastructure I build as a volunteer for [Dr. Eunsook Park's lab](https://www.uwyo.edu/molecbio/faculty-and-staff/eunsook-park.html) in the Department of Molecular Biology at the University of Wyoming, from November 2025 onward. The lab studies plant immunity and how pathogens disturb host cells. The pipeline takes a protein sequence, a PDB or CIF structure, or a multi-FASTA batch and classifies each input as a known, structurally similar, or novel effector.

- **Biology engine.** BLAST against 464 curated effector sequences, then TM-align against 470 effector structures. Both TM-align scores drive ranking and classification.
- **Novel sequences** go to ColabFold 1.5.5 on GPU nodes, and the result reports AlphaFold prediction confidence (mean pLDDT).
- **HPC execution.** A hosted FastAPI service and a polling worker submit jobs over SSH to the Medicine Bow cluster via Slurm, copy results back, and store them in a SQLite-backed job table with per-job access tokens, rate limiting, lease recovery, and email notifications.
- **Interface.** A Next.js app with three input modes, batch results, and an admin view, plus Linux deployment templates.

[Source](https://github.com/gokulsrinaths/Effectors) · [Demo](https://effectors.vercel.app)
