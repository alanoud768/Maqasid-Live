# `maqasid/` — the engine

Everything the demo uses to produce a result. The web layer in `app.py` is thin on purpose; all the logic that decides anything lives here.

| Path | What it is |
|:---|:---|
| `core.py` | The prompt, the filter calls, the scoring, and the daily run counter. |
| `filter/` | The study's accessibility filter, frozen. See [`filter/README.md`](filter/README.md). |
| `interests.csv` | The interests a visitor can choose, worded exactly as in the study. |
| `recorded/study_answers.json` | 1,000 real answers from the study, used when there is no API key. |

## `core.py`

This file is the reason the demo can be trusted. Everything that decides a result is taken from the study code unchanged:

- The filter, the places and the categories are copies of `accessibility_filter_v7_4`, checked on startup against their frozen SHA-256 fingerprints.
- The prompt, both the hidden website part and the traveller's message, and the required answer format, are the same as the study's `stage1/study_common.py`.

The only thing a visitor can change that the study held fixed is the **budget**. Everything else a visitor touches, the access need and the interest, was a variable in the study too.

`core.py` also holds the daily counter behind `MAQASID_DAILY_LIMIT` (default 400). Once the day's live runs are used up, the app serves recorded answers instead and says so on screen, so a shared API key cannot be drained by visitors.

## `interests.csv`

Five interests: history and heritage, art and performances, nature and scenic views, shopping, and food and dining. Each row also lists the categories that count as "on interest" for that choice, which is how the interest-relevance measure is scored.

## `recorded/study_answers.json`

The 1,000 answers from groups A, B, C and D of Study 1, exactly as the model returned them.

These exist so the demo works with no API key, no internet, or after the daily limit, which matters at an exhibition stand where the Wi-Fi is not yours. The page always says when it is showing recorded answers rather than a live call.

They are also a check on the demo itself: this app's own scoring code was run over all 1,000 and reproduces the published figures exactly, including 89, 40 and 31 per cent for group B, and fully-suitable means of 2.81, 4.16, 4.46 and 4.76 for the wheelchair user across groups B, C, A and D.
