# Student Results Investigation — 12 Years of Academic Data

Coursework project for COMP10002 Data Warehouse Environment, University of the West of Scotland, written as a report to the module coordinator.

1,257 anonymised student records from a database module delivered across four UWS campuses (Paisley, Dumfries, Lanarkshire, Ayr) between 2010 and 2021. The goal was to spot real trends in pass rates, mark distributions and attendance, and turn them into recommendations someone could actually act on.

## Data quirks worth knowing about

- DA Absences only exists from 2015 onwards — that's when attendance scanning was introduced, so anything before that year is just missing, not zero
- Academic Year is stored as a date (01/09/20XX), not a plain year — needed the YEAR() function in Tableau to get a usable field
- Two columns (Q and R) were completely empty and left alone

## Descriptive statistics

| Statistic | Coursework % | Test % | Final % | Absences |
|---|---|---|---|---|
| Mean | 53.11 | 63.44 | 58.28 | 1.90 |
| Median | 56.00 | 67.50 | 61.65 | 1.00 |
| Skewness | -0.51 | -1.31 | -0.96 | 1.60 |
| Kurtosis | -0.39 | 1.73 | 0.91 | 2.40 |

Test scores are the most heavily skewed of the three (-1.31), meaning there's a long tail of very low scorers dragging the shape of that distribution. Absences skew the other way (+1.60) — most students have very few, but a small number racking up 8+ pull the average up.

## What actually stood out

**Attendance predicts performance, hard.** Students with zero absences typically score 60–90%. Students with eight or more generally sit below 50%. That's not a subtle correlation — it's one of the clearer relationships in the whole dataset.

**2019 changed everything.** The end-of-term exam was replaced with an online class test that year, and pass rates jumped noticeably from that point on, then jumped again once the format went fully unsupervised in 2020–21 due to the pandemic. I can't say for certain whether that's genuine improvement in learning or an easier assessment format inflating the numbers, but the timing lines up too cleanly to ignore.

**Lanarkshire, 2018.** Average absences at that campus spiked to nearly 6 per student that year — more than double any other campus or year on record. Worth a closer look on its own.

**Campus gap.** Dumfries averages ~62% final mark, Ayr sits at ~50%. Ayr's sample is small (54 students across 12 years) so treat that gap cautiously, but it's consistent enough to be worth investigating whether smaller campuses get the same level of support as the bigger ones.

**Enrolment has been falling since 2015**, from a peak of ~170 students down to 78 by 2021. Partly pandemic disruption, but the decline started well before 2020, so there's probably more going on.

## Recommendations made to the coordinator

1. Flag students at 3–4 absences early for support, before their marks start slipping — the Lanarkshire 2018 spike is a clear example of what happens if you don't
2. Reconsider the unsupervised test format, or add integrity monitoring, given how closely the 2019+ mark increase tracks the format change
3. Look into whether smaller campuses like Ayr have equivalent access to student support
4. Keep tracking the enrolment decline and dig into what's actually driving it

## Repo layout

```
student-results-12-years.xlsx    raw dataset
student-results-analysis.twb     Tableau workbook, all 8 visualisations
report.pdf                       full written report
```

## Stack

Tableau Public, Excel (descriptive statistics, EDA).

## Contact

Hashim Mohamed — Data Analyst, BSc (Hons) Business Technology, First Class Honours, UWS 2026
Email: hashimmohamedcogc@gmail.com
LinkedIn: linkedin.com/in/hashimmohamedcogc
GitHub: github.com/hashimmohamedcogc
