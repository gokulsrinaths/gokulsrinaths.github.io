---
layout: page
title: Hackathon builds
description: AI Medical Analyst (Caltech Longevity) and Installama (LlamaCon 2025).
importance: 7
category: engineering
---

**AI Medical Analyst**, Caltech's first Longevity Hackathon, May 2025. Thirty hours, 60-plus students from Caltech, USC, UCSD, UC Riverside, and Cal Poly Pomona, judged by Caltech professor Adam Blank, Dr. Jason Arora, and Long Game Ventures partner Sebastian Brunemeier. Third place. Upload a medical PDF or image, and the app extracts the text with pdf-parse and Tesseract OCR, then runs a structured LLaMA prompt that returns a summary, keywords, categories, abnormal-value flags, and related PubMed titles. Next.js and Tailwind on the front end, Supabase storage, Postgres, and an edge function on the back end. [Write-up](https://hackernoon.com/we-built-an-ai-medical-analyst-in-a-weekend-at-the-caltech-longevity-hackathon) · [Organizer's recap](https://medium.com/@viandove/organizing-a-longevity-hackathon-at-caltech-as-a-20-y-o-sophomore-neuroscientist-cbfe56e07858)

**Installama**, LlamaCon 2025. Meta's first official hackathon for the LLaMA API, run with Cerebral Valley. Triple-tap an Instagram-style post and a conversational window opens that answers *as the post*, using the caption, tags, and a Gemini Vision description of the image. LLaMA-4-Maverick via the Meta API, Express with server-sent-event streaming, Next.js, Supabase. I led engineering; Rashmi Elavazhagan handled design and UX. [Write-up](https://hackernoon.com/this-hackathon-app-lets-instagram-posts-talk-back-using-ai) · [Demo](https://www.youtube.com/shorts/CUXM1DGofo0)
