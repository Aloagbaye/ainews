---
layout: post
title: "AI News Digest — November 29, 2026"
date: 2026-11-29
description: "This week’s AI cycle was less “one big launch” and more a stack-wide shift: better frontier models, cheaper edge inference, agentic security, and tighter control of the GPU supply chain."
categories: [digest, ai-news]
---

This week’s AI cycle was less “one big launch” and more a stack-wide shift: better frontier models, cheaper edge inference, agentic security, and tighter control of the GPU supply chain.

---

### OpenAI pushes GPT-6.2 into ChatGPT for paid users `News`

OpenAI began rolling out a ChatGPT-tuned GPT-6.2 for Plus, Pro, Business, and Enterprise users on November 23, saying it improves image understanding, complex instruction-following, expert-task performance, web-answering, and several safety evals versus GPT-6. The key builder takeaway: the ChatGPT experience changed, but OpenAI says Work and Codex models were not changed as part of this Chat tab release.

[Source](https://help-lb.openai.com/en/articles/6825453-chatgpt-release-notes)

### Cisco and OpenAI open-source Shirudo for AI-assisted live defense `Systems Design`

Cisco and OpenAI launched Shirudo, an open-source eBPF-based runtime meant to let operators deploy temporary “shields” on running Linux systems while permanent patches are prepared. The interesting systems pattern is agentic defense with human-controlled deployment: AI helps investigate, generate, and validate protections, while signing, eBPF verification, TPM-backed records, and operator approval form the control plane.

[Source](https://openai.com/index/introducing-shirudo/?utm_source=openai)

### New U.S. AI-chip remote-access rule ripples through Southeast Asia `GPU & Hardware`

The U.S. Commerce Department’s new rule targets indirect access to advanced AI chips through overseas data centers, adding licensing requirements for advanced chip sales into Indonesia, Malaysia, Singapore, Thailand, and Brazil, and tightening rules around data centers serving restricted-country customers. Within days, reports said Nvidia told server partners to pause shipments into several Southeast Asian markets, highlighting that “cloud access to GPUs” is now part of export-control enforcement, not just physical chip sales.

[Source](https://www.govinfo.gov/content/pkg/FR-2026-11-19/pdf/2026-23529.pdf)

### LlamaIndex ships OCRia-nano-1: document parsing without a GPU tax `Cost & Efficiency`

LlamaIndex released OCRia-nano-1, an 8.1M-parameter CPU document-parsing pipeline that combines native PDF extraction, selective OCR, and a small table/layout reconstruction model. The headline numbers are practical: 27.8 pages/sec on 16 vCPUs and stronger ParseBench-2 results than several lightweight CPU parsers, making it relevant for agents and RAG systems that need cheap local document ingestion rather than GPU-heavy VLM parsing.

[Source](https://www.llamaindex.ai/ocria/ocria-nano-1-report.pdf)

### OpenAI publishes GPT-6 protein-biology results `Research & Methodology`

OpenAI’s life-sciences team published a technical report arguing that GPT-6-family general models can perform multiple protein-design and modeling tasks using reasoning, code, and natural-language constraints, rather than task-specific retraining. The most notable claim is steerability: the report says researchers could change prompts to specify binding interfaces, secondary structures, sequence divergence, or ligand-pose constraints, while GPT-6.2 showed strong results on several design and inverse-folding tasks but remained weaker on global fold prediction.

[Source](https://cdn.openai.com/pdf/gpt-6-a-universal-foundation-model-for-protein-biology.pdf)

## What to watch

Next week, watch whether the AI-chip export shock turns into real GPU delivery delays, and whether Shirudo-style agentic infrastructure control planes start appearing in mainstream security and platform engineering roadmaps.

---

*Generated every Sunday by [OpenAI (gpt-5.5)](https://openai.com) with web search.*
