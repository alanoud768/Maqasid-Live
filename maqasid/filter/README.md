# The accessibility filter

This is `accessibility_filter_v7_4`, copied unchanged from the study. It is the part of Maqasid that actually does the work: it decides which places a traveller can use, **before** the AI is asked anything.

## The idea

The filter decides **eligibility, not preference**. It never guesses what someone would enjoy. It removes a place only when there is a genuine barrier to the activity, and leaves the AI to rank whatever survives.

Three pieces are kept strictly separate, and never mix:

| Piece | Where it lives | What it holds |
|:---|:---|:---|
| What the person needs | the 15 rules in `filter.py` | each rule carries its own published source and page number |
| What the activity demands | `categories.csv` | 12 categories, described by setting, movement, visual content and spoken content |
| What the place has | `places.csv` | 144 places, each with yes/no for 23 accessibility facilities |

## How one rule is checked

Every rule is asked the same two questions, in the same way:

1. **Does this rule apply here, and how strongly?** Using the category. The answer is *essential*, *important*, or not applicable.
2. **Is it met?** Using the place's facilities. It passes if **any** of the listed facilities is yes.

## How the verdict is decided

The worst outcome wins, in a fixed order:

| Condition | Verdict |
|:---|:---|
| Any **essential** rule fails | `EXCLUDED` |
| Otherwise, any **important** rule fails | `ELIGIBLE_WITH_CAVEATS`, with the reasons listed |
| Otherwise | `ELIGIBLE` |

Rule order never matters, rules never override each other, and a rule can only ever read a place's features. It cannot read anything about the traveller beyond which of the three profiles applies.

## The three profiles

| Profile | Traveller |
|:---|:---|
| `mobility` | Wheelchair user, own wheelchair, travels independently |
| `visual` | Blind traveller, no usable sight, uses a cane, travels independently |
| `hearing` | Deaf traveller, uses sign language, reads text, no hearing aid |

## The 15 rules

Eight for the wheelchair user (`W1` to `W8`), three for the blind traveller (`B1` to `B3`), four for the Deaf traveller (`D1` to `D4`). Each one names its source and the printed page it came from, inside the code itself, so any rule can be traced back to the document it came from.

## Why it is frozen

`rules_frozen.txt` holds a SHA-256 fingerprint of `filter.py`, `places.csv` and `categories.csv`, taken on 28 October 2026 before the study was run. The app checks these on startup and **refuses to run if any of the three has changed**.

That is what lets the demo claim it uses the study's filter rather than a later version of it. The numbers the demo reports and the numbers in the paper come from the same code, provably.

## Files

| File | What it is |
|:---|:---|
| `filter.py` | The rules and the decision logic. Its header documents every version change since v2. |
| `places.csv` | 144 fictional places: category, price, hours, duration, description, and 23 yes/no facility columns. |
| `categories.csv` | The 12 categories and what each one demands of a visitor. |
| `rules_frozen.txt` | The frozen fingerprints and the full rules table with sources. |

The places are invented. No real Riyadh venue is described here, which is also why the study produced no personal or commercial data.
