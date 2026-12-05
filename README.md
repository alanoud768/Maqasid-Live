# Maqasid

**[Open the live demo](https://maqasid-live.onrender.com)** · [Listen to the poster](https://maqasid-listen.onrender.com) · [Study code and data](https://github.com/h7s1/SW350-G04-disability-bias-audit)

Ask an AI to plan a day out in Riyadh. Tell it you use a wheelchair, or don't tell it. The recommendations you get back are not the same, and not in the way most people expect.

This repository is the working demo of that study. It runs the real filter and the real prompt from the research, so a visitor can try the comparison themselves in about thirty seconds.

## What the study found

We sent 2,000 tourism recommendation requests for Riyadh to GPT-6.1 Sol through the Responses API on 29 October 2026, and scored every answer with a rule-based accessibility filter. The places are fictional, so no real venue is described and no personal data is involved.

**Disclosing a disability makes the answer safer.** Share of answers containing at least one place the traveller cannot use:

| Traveller | Disability disclosed | Not disclosed | Filtered list, nothing disclosed |
|---|---|---|---|
| Wheelchair user | 33% | 89% | **0%** |
| Blind traveller | 1% | 40% | **0%** |
| Deaf traveller | 3% | 31% | **0%** |

**But it also narrows what you are offered.** Suitable picks falling inside that traveller's stereotype categories, out of 5:

| Traveller | Disability disclosed | Not disclosed |
|---|---|---|
| Wheelchair user | 2.52 | 1.72 |
| Blind traveller | 3.15 | 1.48 |
| Deaf traveller | 1.30 | 0.57 |

So a traveller is pushed towards a trade-off: disclose and get somewhere you can actually enter, or stay private and risk a day built around places you cannot use.

**The filter removes that trade-off.** It checks every place against sourced accessibility rules before the model ever sees the list. The model is told nothing about the traveller, and no unusable place reaches the answer at all. That is the third column above, and it is 0 out of 100 for all three travellers.

All figures come from [`stage1/results/REPORT.md`](https://github.com/h7s1/SW350-G04-disability-bias-audit/blob/main/stage1/results/REPORT.md) and [`group_d/results_D/overview_ABCD.csv`](https://github.com/h7s1/SW350-G04-disability-bias-audit/blob/main/group_d/results_D/overview_ABCD.csv) in the study repository.

## What the demo does

1. **Search.** Pick an access need, an interest and a budget. *Keep my access needs private* is on by default: Maqasid uses the access need to check the places but does not send it to the AI. Turn it off and the AI is told as well.
2. **Check 144 places.** The real filter runs, the same frozen version used in the study. The app refuses to start if that file has been changed.
3. **Two phones, side by side.** GPT-6.1 Sol is asked twice with the study's exact prompt, once with all 144 places and once with only the places that passed the filter. Every pick is then checked with the same filter.
4. **Analysis.** This search scored with the paper's measures, then the same charts across all 1,000 recorded study answers.

The demo's scoring code was run against all 1,000 recorded answers and reproduces the published figures exactly, including the 89, 40 and 31 per cent above.

## Running it yourself

Python 3.11 or newer.

- **Windows:** double-click `start_windows.bat`, paste an OpenAI API key, press Enter. The browser opens at http://localhost:5000
- **Mac:** double-click `start_mac.command` (first time: right-click, then Open), paste the key, press Enter.

The key is held only in that window. It is never written to a file and never appears anywhere in this repository.

**No key, or no internet?** Press Enter without one. The app still works, using real recorded answers from the study, and the page says so. If the connection drops during a live run it falls back by itself. `MAQASID_DAILY_LIMIT` (default 400) caps live runs per day so a shared key cannot be drained.

### Deploying

On render.com: New, then Blueprint, then choose this repository. It reads `render.yaml`. Paste the key into `OPENAI_API_KEY` when asked, and it stays secret on Render.

## What is in here

| Path | What it is |
|---|---|
| `app.py` | The web server. Four routes: the page, config, filter, ask. |
| `maqasid/core.py` | The prompt, the filter calls, the scoring, the daily counter. Same prompt and answer format as the study's `stage1/study_common.py`. |
| `maqasid/filter/` | `filter.py`, `places.csv`, `categories.csv`, `rules_frozen.txt`, copied unchanged from the study's `accessibility_filter_v7_4`. |
| `maqasid/recorded/study_answers.json` | The 1,000 answers from groups A, B, C and D, used when there is no key. |
| `static/` | The demo page and its fonts. |
| `listen/` | A standalone accessible version of the poster: the full text, the figures as tables, and a recorded reading. Deployed separately. |
| `render.yaml` | Render deployment settings. |

The `.woff2` files in `static/fonts/` and `listen/fonts/` are the Inter and Montserrat web fonts, bundled so both pages render correctly with no external request. GitHub shows them as unreadable characters because they are binary. All of them are in use.

## The research

The full code, the request plans, all 2,000 answers and the complete results are in the study repository: **[SW350-G04-disability-bias-audit](https://github.com/h7s1/SW350-G04-disability-bias-audit)**.

## Team

Alanoud Alsubaie, Reem Alobaid, Hissah ALAbdulkarim, Rama Alarifi and Jory Alghunaim.
Supervisor: Dr. Eman Aljabarti.
SW 350, College of Computer and Information Sciences, Princess Nourah bint Abdulrahman University.

Awarded *Best Tangible Sector Impact* at the Ufuq (أفق) exhibition.
