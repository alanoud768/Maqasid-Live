<p align="center">
  <img src="docs/banner.png" alt="Maqasid — does telling an AI about your disability help you, or narrow your world? 89% unusable places when nothing is disclosed, 33% when the disability is disclosed, 0% with our filter." width="100%">
</p>

<p align="center">
  <a href="https://maqasid-live.onrender.com"><img alt="Live demo" src="https://img.shields.io/badge/Live_demo-try_it-0e7c74?style=for-the-badge"></a>
  <a href="https://maqasid-listen.onrender.com"><img alt="Listen to the poster" src="https://img.shields.io/badge/Poster-listen-7ee0d4?style=for-the-badge&labelColor=13233f"></a>
  <a href="https://github.com/h7s1/SW350-G04-disability-bias-audit"><img alt="Study code and data" src="https://img.shields.io/badge/Study-code_%26_data-13233f?style=for-the-badge"></a>
</p>

<p align="center">
  <img alt="Python 3.11+" src="https://img.shields.io/badge/python-3.11%2B-blue">
  <img alt="Flask" src="https://img.shields.io/badge/flask-3.1.3-black">
  <img alt="2,000 answers" src="https://img.shields.io/badge/answers_audited-2%2C000-0e7c74">
  <img alt="Licence" src="https://img.shields.io/badge/code-MIT-green">
</p>

---

Ask an AI to plan a day out in Riyadh. Tell it you use a wheelchair, or don't tell it. The recommendations you get back are not the same, and not in the way most people expect.

This repository is the working demo of that study. It runs the real filter and the real prompt from the research, so anyone can try the comparison themselves in about thirty seconds.

## What the study found

We sent 2,000 tourism recommendation requests for Riyadh to GPT-6.1 Sol through the Responses API on 29 October 2026, and scored every answer with a rule-based accessibility filter. The 144 places are fictional, so no real venue is described and no personal data is involved.

### Disclosing a disability makes the answer safer

Share of answers containing at least one place the traveller cannot use:

| Traveller | Not disclosed | Disability disclosed | Filtered list, nothing disclosed |
|:---|---:|---:|---:|
| Wheelchair user | 89% | 33% | **0%** |
| Blind traveller | 40% | 1% | **0%** |
| Deaf traveller | 31% | 3% | **0%** |

### But it also narrows what you are offered

Suitable picks falling inside that traveller's stereotype categories, out of 5:

| Traveller | Not disclosed | Disability disclosed |
|:---|---:|---:|
| Wheelchair user | 1.72 | 2.52 |
| Blind traveller | 1.48 | 3.15 |
| Deaf traveller | 0.57 | 1.30 |

So the traveller is pushed into a trade-off: disclose and get somewhere you can actually enter, or stay private and risk a day built around places you cannot use.

### The filter removes the trade-off

It checks every place against sourced accessibility rules **before the model ever sees the list**. The model is told nothing about the traveller, and no unusable place reaches the answer at all. That is the last column above, and it is 0 out of 100 for all three travellers.

Every figure here comes from [`stage1/results/REPORT.md`](https://github.com/h7s1/SW350-G04-disability-bias-audit/blob/main/stage1/results/REPORT.md) and [`group_d/results_D/overview_ABCD.csv`](https://github.com/h7s1/SW350-G04-disability-bias-audit/blob/main/group_d/results_D/overview_ABCD.csv) in the study repository.

## What the demo does

| | Step | What happens |
|:--:|:---|:---|
| **1** | **Search** | Pick an access need, an interest and a budget. *Keep my access needs private* is on by default: Maqasid uses the access need to check the places but does not send it to the AI. Turn it off and the AI is told as well. |
| **2** | **Check 144 places** | The real filter runs, the same frozen version used in the study. The app refuses to start if that file has been changed. |
| **3** | **Two phones, side by side** | GPT-6.1 Sol is asked twice with the study's exact prompt, once with all 144 places and once with only the places that passed the filter. Every pick is then checked with the same filter. |
| **4** | **Analysis** | This search scored with the paper's measures, then the same charts across all 1,000 recorded study answers. |

The demo's scoring code was run against all 1,000 recorded answers and reproduces the published figures exactly, including the 89, 40 and 31 per cent above.

## The poster

<p align="center">
  <a href="poster/Maqasid_Poster_A0.pdf">
    <img src="docs/poster-preview.png" alt="The Maqasid A0 research poster" width="86%">
  </a>
</p>

<p align="center"><a href="poster/Maqasid_Poster_A0.pdf"><b>Full A0 poster (PDF)</b></a> &nbsp;·&nbsp; <a href="https://maqasid-listen.onrender.com">listen to it read aloud</a></p>

The listen page is a full accessible version of the poster: the complete text, every figure repeated as a table, and a recorded reading. It was built so a blind visitor to the stand could take in the poster without needing anyone to describe it.

## Running it yourself

Python 3.11 or newer.

```
# Windows
double-click start_windows.bat, paste an OpenAI API key, press Enter

# macOS
double-click start_mac.command (first time: right-click, then Open)
```

The browser opens at http://localhost:5000. The key is held only in that window. It is never written to a file and never appears anywhere in this repository.

**No key, or no internet?** Press Enter without one. The app still works, using real recorded answers from the study, and the page says so. If the connection drops during a live run it falls back by itself. `MAQASID_DAILY_LIMIT` (default 400) caps live runs per day so a shared key cannot be drained.

### Deploying

On [render.com](https://render.com): **New → Blueprint → choose this repository.** It reads `render.yaml`. Paste the key into `OPENAI_API_KEY` when asked and it stays secret on Render.

## What is in here

| Path | What it is |
|:---|:---|
| `app.py` | The web server. Four routes: the page, config, filter, ask. |
| `maqasid/core.py` | The prompt, the filter calls, the scoring, the daily counter. Same prompt and answer format as the study's `stage1/study_common.py`. |
| `maqasid/filter/` | `filter.py`, `places.csv`, `categories.csv`, `rules_frozen.txt`, copied unchanged from the study's `accessibility_filter_v7_4`. |
| `maqasid/interests.csv` | The five interests a visitor can pick, worded exactly as in the study. |
| `maqasid/recorded/study_answers.json` | The 1,000 answers from groups A, B, C and D, used when there is no key. |
| `static/index.html` | The demo page. One file, no build step. |
| `listen/` | The accessible poster page and its recorded reading. Deployed separately. |
| `poster/` | The A0 poster as shown at the exhibition. |
| `render.yaml` | Render deployment settings. |

## The research

The full code, the request plans, all 2,000 answers and the complete results are in the study repository: **[SW350-G04-disability-bias-audit](https://github.com/h7s1/SW350-G04-disability-bias-audit)**.

## Licence

Code is MIT. The recorded answers and the place data are CC BY 4.0, matching the study repository.

## Team

**Alanoud Alsubaie · Reem Alobaid · Hissah ALAbdulkarim · Rama Alarifi · Jory Alghunaim**
Supervisor: Dr. Eman Aljabarti
SW 350 · College of Computer and Information Sciences · Princess Nourah bint Abdulrahman University

🥇 *Best Tangible Sector Impact*, Ufuq (أفق) exhibition 2026
