<div align="center">

```text
                             ▄█▄                             
                      ▄█▄    ███    ▄█▄                      
                      ███    ███    ███                      
                      ███    ███    ███                      
                      ▀███████████████▀                      
                        ▀▀▀▀▀███▀▀▀▀▀                        
                             ███                             
                             ███                             
                             ▀█▀                             

████▄ ███ █▄  █ ████▄ ▄███▄ ███ █▄  █ █████ █████ ████▄ █   █
█   █  █  ██▄ █ █   █ █   █  █  ██▄ █   █   █     █   █ ▀█▄█▀
████▀  █  █▀█▄█ ████▀ █   █  █  █▀█▄█   █   ████  ████▀  ▄█▄ 
█      █  █  ██ █     █   █  █  █  ██   █   █     █  █▄ █▀ ▀█
█     ███ █   █ █     ▀███▀ ███ █   █   █   █████ █   █ █   █
```

### Psychiatric Differential & Criteria Pinpointer
**เครื่องมือคัดกรองอาการและเกณฑ์วินิจฉัยทางจิตเวช**

[![Single-File App](https://img.shields.io/badge/Architecture-Single--File%20HTML-0d9488?style=for-the-badge)](psychiatric_pinpointer.html)
[![Bilingual](https://img.shields.io/badge/Language-EN%20%2F%20TH-4f46e5?style=for-the-badge)](#bilingual-symptomatology)
[![Domains](https://img.shields.io/badge/Clinical%20Domains-10-0f172a?style=for-the-badge)](#diagnostic-domains--period-thresholds)
[![Zero Dependencies](https://img.shields.io/badge/Build%20Step-None-10b981?style=for-the-badge)](#quick-start)

</div>

---

## What is PinPointerX?

**PinPointerX** is a zero-build, single-file clinical reference and study web application built to help students, trainees, and clinicians rapidly map psychiatric symptomatology against **DSM-5 / Abnormal Psychology diagnostic criteria**, **strict duration & frequency thresholds**, and **differential rule-outs**.

Rather than functioning as a static textbook checklist, PinPointerX dynamically cross-checks **what** symptoms are present against **how long** and **how often** they have occurred—instantly surfacing exact differentials (for example, separating *Brief Psychotic Disorder* vs. *Schizophreniform* vs. *Schizophrenia*, or *Major Depressive Disorder* vs. *Uncomplicated Bereavement*).

---

## Key Features

- **Real-Time Differential Engine** — Ranks 45+ psychiatric conditions into three clear tiers:
  - **Criteria & Period Met** — Symptom thresholds, core requirements, and duration/frequency criteria align.
  - **Symptoms Match — Check Period** — Symptom criteria are satisfied, but timeline or frequency requires clinical confirmation.
  - **Partial / Rule-Out** — Partial symptom overlap or an active clinical exclusion flag triggered.
- **Timeline, Frequency & Rule-Out Context** — Dedicated selectors for primary duration (`< 1 day` up to `≥ 6 months`, `past 12 months`, and `since adolescence`), episode frequency (`≥ 1x/wk`, `≥ 3x/wk`, `daily`), and 8 targeted clinical rule-out flags (e.g., *Conduct Disorder before age 15*, *≥ 2 weeks of psychosis without mood symptoms*, *Substance/Medical etiology*, *Factitious vs. Malingering*, *Low BMI*, and *1-minute ejaculation threshold*).
- **Bilingual EN / TH Symptomatology** — Search instantly across English and Thai clinical terminology (e.g., `delusion`, `หลงผิด`, `insomnia`, `นอนไม่หลับ`) with category filters and a **Selected Only** view.
- **Deep Clinical Reference Modals** — Click any matched disorder to inspect full matched/unmatched criteria checklists, severity specifiers (such as Anorexia BMI tiers, Bulimia weekly frequency tiers, and SUD criteria counts), key differentials, and management summaries.
- **One-Click Sample Cases & Summary Export** — Test the engine immediately with built-in clinical vignettes and export structured screening notes via **Copy to Clipboard** or **Print**.

---

## Diagnostic Domains & Period Thresholds

PinPointerX covers all **10 core Abnormal Psychology / Psychiatry domains**:

| # | Domain | Thai Name | Key Period / Rule-Out Benchmarks |
|:-:|:---|:---|:---|
| 1 | **Anxiety & Trauma** | วิตกกังวลและภาวะวิกฤติ | GAD / Phobias (`≥ 6 mo`), PTSD (`> 1 mo`), Adjustment (`< 6 mo` post-stressor) |
| 2 | **Mood Disorders** | อารมณ์ | MDD (`≥ 2 wks`, `≥ 5/9`), Mania (`≥ 1 wk`), Hypomania (`≥ 4 days`), Bereavement (`< 2 mo`) |
| 3 | **Psychosis & Schizophrenia** | โรคจิตและจิตเภท | Brief (`1d–<1m`), Schizophreniform (`1m–<6m`), Schizophrenia (`≥ 6m`), Schizoaffective (`≥ 2w` psychosis alone) |
| 4 | **Somatic & Related** | อาการทางกาย | Somatic / Illness Anxiety (`≥ 6 mo`), Involuntary (Conversion) vs. Voluntary (Factitious / Malingering) |
| 5 | **Personality Disorders** | บุคลิกภาพผิดปกติ | Clusters A, B & C (`since adolescence/early adulthood`), Antisocial (`Conduct Disorder < age 15`) |
| 6 | **Dissociative Disorders** | ความแตกแยกทางจิต | DID, Dissociative Amnesia/Fugue, Depersonalization/Derealization |
| 7 | **Feeding & Eating** | การรับประทานอาหาร | Anorexia (BMI severity tiers & `3 mo` subtype window), Bulimia (`≥ 1x/wk` for `≥ 3 mo`) |
| 8 | **Sleep-Wake Disorders** | การนอนหลับ | Insomnia, Narcolepsy, Hypersomnolence, RLS (`≥ 3x/wk` for `≥ 3 mo`), NREM vs. REM parasomnias |
| 9 | **Substance Use** | สารเสพติด | SUD (`≥ 2/11` criteria within `12 mo`), Substance-Induced Mental Disorders (`< 1 mo`) |
| 10 | **Gender & Sexual** | เพศสภาพและเพศสัมพันธ์ | Gender Dysphoria (`≥ 6 mo`), Sexual Dysfunctions (`≥ 6 mo`; PE `~1 min`), Paraphilic (`> 6 mo`) |

---

## Quick Start

PinPointerX requires **no installation, no build tools, and no backend server**.

1. Clone or download this repository.
2. Open `psychiatric_pinpointer.html` directly in any modern browser (Chrome, Edge, Safari, or Firefox).
3. Select a **Duration**, **Frequency**, **Clinical Flags**, and **Symptoms**—or pick a **Sample Case** from the top bar to see the live differential engine in action.

```bash
# Example: open directly from terminal (macOS / Linux / Windows)
open psychiatric_pinpointer.html
```

---

## Roadmap & Future Ideas

- [ ] **MSE Quick-Capture Mode** — Reorganize symptoms into standard Mental Status Examination order for rapid intake review.
- [ ] **Local Case History** — Save, label, and switch between multiple study cases using `localStorage`.
- [ ] **Quiz / Flashcard Mode** — Hide disorder names during vignette review for active-recall exam prep.

---

## Clinical Disclaimer

> **For Educational & Clinical Reference Use Only.**
> PinPointerX is designed to assist with psychiatric symptomatology review, differential diagnosis study, and criteria verification. It is **not** a medical device and **must not** be used as a substitute for a formal clinical evaluation, psychiatric interview, or professional diagnosis.