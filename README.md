# Pain Index Calculator

A single-page, offline tool that converts a diagnostic AI model's published
**sensitivity** and **specificity** into the numbers that matter clinically at a
given disease incidence:

- **Positive Predictive Value (PPV)** — chance a positive flag is truly diseased
- **Negative Predictive Value (NPV)** — chance a negative result is truly disease‑free
- **Pain Index** — false positives per true positive (= `(1 − PPV) / PPV`)

## Use

Open `index.html` in any web browser (double‑click it). No install, no server,
no internet — all math runs locally in the page.

Enter:

| Field | Source |
|---|---|
| Sensitivity, Specificity | Usually cited in the model's documentation |
| Estimated incidence | **Your** estimate of true‑positive prevalence in the setting of use |
| Test‑set total / true‑positive cases | *Optional* — enables approximate 95% confidence intervals |
| AUC | *Optional* — reference only; does not affect PPV/NPV/pain index |

## The math

For prevalence `p`, sensitivity `Se`, specificity `Sp` (all as proportions):

```
TP = p·Se          FN = p·(1 − Se)
FP = (1 − p)·(1 − Sp)   TN = (1 − p)·Sp

PPV         = p·Se / [ p·Se + (1 − p)(1 − Sp) ]
NPV         = (1 − p)·Sp / [ (1 − p)·Sp + p·(1 − Se) ]
Pain index  = FP / TP = (1 − p)(1 − Sp) / (p·Se) = (1 − PPV)/PPV
```

**Confidence intervals** (when test‑set sizes are given) use Wilson score
intervals — sensitivity on the diseased cases, specificity on the non‑diseased
cases — and combine the bounds. Incidence is treated as a fixed estimate, so the
interval reflects sampling uncertainty in the model's reported performance only.

**Why it matters.** PPV and the pain index depend heavily on incidence. A model
with 90% sensitivity and 90% specificity yields ~11 false positives per true
positive at 1% prevalence — invisible if only sensitivity/specificity are
reported. This tool makes that downstream burden explicit before the model is
trusted in a low‑prevalence setting.

## References & attribution

The **"pain index"** framing — false positives per true positive at the
incidence of your clinical population — follows the teaching of **Nina Kottler,
MD, MS, FSIIM** (Associate CMO, Clinical AI, Radiology Partners; Associate
Fellow, Stanford AIMI), who emphasizes that PPV falls with prevalence so a
high‑sensitivity/specificity model can still yield many false positives per true
positive in low‑prevalence settings.

- Orenstein BW. "Getting Along With AI." *Radiology Today.* 2025;26(4):18 —
  <https://www.radiologytoday.net/archive/rt_MAY25p18.shtml>
- Kottler N. "Technological Innovation & Considerations for Post Market
  Performance Monitoring in Radiology." FDA Digital Health Advisory Committee;
  Nov 21, 2024 — <https://www.fda.gov/media/184101/download>
- Nina Kottler, Stanford AIMI profile — <https://aimi.stanford.edu/people/nina-kottler>
- "The false positive paradox … FDA‑authorized AI devices for radiology using
  clinical prevalence." medRxiv preprint, 2026 —
  <https://www.medrxiv.org/content/10.64898/2026.03.25.26349197v1.full>

> Note: "pain index" appears to be a verbal coinage from Dr. Kottler's
> presentations; it was not located as a defined term in a peer‑reviewed
> publication. Attribution is to the concept and framing, not a specific paper.

## Authorship

Written by **Claude** (Anthropic's AI assistant), implementing standard textbook
predictive‑value mathematics (Bayes' theorem). Concept suggested by
**J. M. Bramble, MD**. Educational decision‑support aid, not a scientific
publication.

## Files

- `index.html` — the entire application (HTML + CSS + vanilla JS, self‑contained)

## Disclaimer

Educational decision‑support aid only. Not medical advice; does not validate any
specific product. Reported performance from one test population may not transfer
to another (spectrum effect).
