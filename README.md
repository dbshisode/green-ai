# From Applied AI to Green AI

**Building Intelligent, Efficient and Sustainable AI Systems**
*Energy-Efficient and Resource-Aware Intelligence in the Age of AI Agents*

Material for a 60 to 90 minute session in a faculty development program on the theme **From Digital Transformation to the AI Revolution**. It contains a slide presentation for self-study, the lecture plan and a hands-on demo that compares a conventional AI pipeline with a resource-aware one, measuring accuracy, time, model calls, tokens, energy and CO2e.

## Repository contents

| Path | What it is |
|------|------------|
| [`slides.html`](slides.html) | The presentation: 22 self-explanatory slides for reading on your own (opens in any browser; on the website at `/slides.html`) |
| [`docs/lecture-plan.md`](docs/lecture-plan.md) | Full lecture plan: flow, talking points, tables, discussion questions, closing |
| [`notebooks/green_ai_demo.ipynb`](notebooks/green_ai_demo.ipynb) | Runnable Green AI demo (Google Colab, T4 GPU) |
| [`data/university_documents_50.json`](data/university_documents_50.json) | The 50 synthetic university documents used by the demo (also embedded in the notebook) |
| [`results/green_ai_demo_results.json`](results/green_ai_demo_results.json) | Results from a measured run on a Tesla T4, including per-document predictions |
| [`requirements.txt`](requirements.txt) | Python packages for running the notebook outside Colab |
| `index.md`, `_config.yml` | The GitHub Pages website (home page and site settings) |

## Lecture outline

1. The AI Revolution: from digital transformation to applied AI
2. Applied AI: moving beyond ChatGPT
3. The rise of AI agents
4. The hidden cost of intelligence
5. Green AI: making AI sustainable
6. Green agentic AI: intelligence with responsibility
7. The future: sustainable AI innovation

Plus a practical demonstration and a closing. See [`docs/lecture-plan.md`](docs/lecture-plan.md).

## The demo

A university office must **classify** incoming documents into five categories (admissions, examinations, finance, grievance, HR), **summarise** each in one line, and **route** it to the right office. The notebook processes the same 50 documents two ways:

- **Version 1, conventional:** every document goes whole to the larger model (Qwen2.5-3B-Instruct), which classifies and summarises it.
- **Version 2, resource-aware:** deterministic rules handle structured forms by their subject line (no model call); a small model (Qwen2.5-0.5B-Instruct) classifies and summarises the rest; documents the small model is unsure about are escalated to the larger model.

Energy and CO2e are estimated with [CodeCarbon](https://codecarbon.io) using India's grid carbon intensity.

### Run it

**Google Colab (recommended):** upload `notebooks/green_ai_demo.ipynb` (or open it from GitHub via *File → Open notebook → GitHub*), choose *Runtime → Change runtime type → T4 GPU*, then *Runtime → Run all*. It takes about 15 to 25 minutes. Set `MOCK = True` in the settings cell to test the logic without a GPU.

**Locally (NVIDIA GPU required):**

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/green_ai_demo.ipynb
```

### Measured results

From the run in [`results/green_ai_demo_results.json`](results/green_ai_demo_results.json) (Tesla T4, 8 Dec 2026, confidence threshold 0.80):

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

In Version 2, 18 documents were handled by rules and the other 32 were escalated to the larger model, because the small model's confidence stayed below the 0.80 threshold. The savings in this run therefore come from the rules, not from the small model. Total tokens rose slightly because escalated documents were seen by both models. Lowering `CONFIDENCE_THRESHOLD` or using a stronger small model is a good classroom exercise on the trade-off between accuracy and resources. Figures will vary between runs and hardware.

## Website

This repository doubles as a website through GitHub Pages. In the repository go to *Settings → Pages*, set *Source* to **Deploy from a branch**, pick **main** and **/ (root)**, and save. After a minute or two the site is live at `https://<your-username>.github.io/<repository-name>/`.

## Data

All 50 documents are synthetic, written for this demo. Names and personal details are invented.

## License

No license has been chosen yet. Add a `LICENSE` file before publishing if you want others to reuse the material (for example CC BY 4.0 for the lecture text and MIT for the code).
