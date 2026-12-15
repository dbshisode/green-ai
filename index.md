---
layout: default
title: Home
---

*Energy-Efficient and Resource-Aware Intelligence in the Age of AI Agents*

Material for a 60 to 90 minute session in a faculty development program on the theme **From Digital Transformation to the AI Revolution**. It contains a slide presentation you can read on your own, a full lecture plan for presenters, and a hands-on demo that compares a conventional AI pipeline with a resource-aware one, measuring accuracy, time, model calls, tokens, energy and CO2e.

{% assign branch = site.github.source.branch | default: "main" %}
{% assign repo = site.github.repository_nwo %}

## Start here

- **[Read the presentation](slides.html)**: 22 self-explanatory slides covering the whole course, from applied AI and agents to Green AI, with the measured demo results. Works on phones too.
- **[Read the lecture plan](docs/lecture-plan.html)**: flow, talking points, tables, discussion questions and closing.
- **[Open the demo in Google Colab](https://colab.research.google.com/github/{{ repo }}/blob/{{ branch }}/notebooks/green_ai_demo.ipynb)**: then choose *Runtime → Change runtime type → T4 GPU* and *Runtime → Run all* (about 15 to 25 minutes).
- [View the notebook on GitHub]({{ site.github.repository_url }}/blob/{{ branch }}/notebooks/green_ai_demo.ipynb)
- Download the [sample documents](data/university_documents_50.json) or the [measured results](results/green_ai_demo_results.json) (JSON).

## Lecture outline

1. The AI Revolution: from digital transformation to applied AI
2. Applied AI: moving beyond ChatGPT
3. The rise of AI agents
4. The hidden cost of intelligence
5. Green AI: making AI sustainable
6. Green agentic AI: intelligence with responsibility
7. The future: sustainable AI innovation

Followed by a practical demonstration and a closing.

## The demo

A university office must **classify** incoming documents into five categories (admissions, examinations, finance, grievance, HR), **summarise** each in one line, and **route** it to the right office. The notebook processes the same 50 synthetic documents two ways:

- **Version 1, conventional:** every document goes whole to the larger model (Qwen2.5-3B-Instruct), which classifies and summarises it.
- **Version 2, resource-aware:** deterministic rules handle structured forms by their subject line (no model call); a small model (Qwen2.5-0.5B-Instruct) classifies and summarises the rest; documents the small model is unsure about are escalated to the larger model.

Energy and CO2e are estimated with [CodeCarbon](https://codecarbon.io) using India's grid carbon intensity.

## Measured results

From a run on a Tesla T4 GPU, 8 Dec 2026, confidence threshold 0.80:

| Metric | Version 1 conventional | Version 2 resource-aware | Change |
|---|---:|---:|---:|
| Accuracy | 92.0% | 92.0% | 0 points |
| Accuracy on ambiguous documents | 62.5% | 62.5% | 0 points |
| Processing time | 67.1 s | 37.2 s | −44.6% |
| Large-model calls | 50 | 32 | −36.0% |
| Small-model calls | 0 | 32 | |
| Tokens (in + out) | 11,843 | 12,943 | +9.3% |
| Energy | 1.501 Wh | 0.822 Wh | −45.2% |
| CO2e | 1.006 g | 0.551 g | −45.2% |

In Version 2, 18 documents were handled by rules and the other 32 were escalated to the larger model, because the small model's confidence stayed below the 0.80 threshold. The savings in this run therefore come from the rules, not from the small model. Total tokens rose slightly because escalated documents were seen by both models. Lowering the confidence threshold or using a stronger small model is a good classroom exercise on the trade-off between accuracy and resources. Figures will vary between runs and hardware.

## Closing thought

> The future of AI should not be measured only by how intelligent our systems become, but also by how responsibly we build and operate them.
