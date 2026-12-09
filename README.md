# Discovery Piscine – AI Fundamentals · Module 02 "The Big Departure"

Solutions to **42 Amman – Discovery Piscine: AI Fundamentals, Module 02**.
The module offers 10 independent exercises; a student needs **at least 5 points**, including at least one 2-point exercise.
This repository contains **3 exercises = 5 points**.

## The story

You are a project manager at *Lumio* (a lamp company in Light City, planet Ursa Minor Beta) who is moving the family
and the company to the planet Magrathea in 5 weeks. Each exercise is one problem from that move.
The universe is fictional (it comes from *The Hitchhiker's Guide to the Galaxy*), and all data is made up.

## What is inside

| Exercise | Points | What it is | Files |
|----------|--------|------------|-------|
| **01 – The holidays** | 1 | A 5-day family trip to the ocean planet Santraginus V, with a budget under €1,500 (final cost €1,486), built from a tourist catalogue with small-print conditions (children's ages, closing days...) | `ex01_holidays/itinerary.txt` |
| **06 – Budget** | 2 | Analysis of 3 months of bank statements: spending by category and month, anomalies, savings and a forecast budget for Magrathea | `ex06_budget/analysis.txt`, `ex06_budget/chart.png` |
| **10 – Build without coding** | 2 | A small offline web app for the move: countdown to moving day, task list, progress bar, saved between visits, phone-friendly | `ex10_app/index.html`, `ex10_app/README.txt` |

## Repository structure

```
module02/
├── ex01_holidays/
│   └── itinerary.txt
├── ex06_budget/
│   ├── analysis.txt
│   └── chart.png
└── ex10_app/
    ├── index.html
    └── README.txt
```

## Highlights per exercise

### Exercise 01 – The holidays
- Family of 4 (2 adults, 2 children under 12), Saturday to Wednesday, 4 nights.
- Choices: *Deep Blue* spaceship (€540), Seaside Guesthouse (€480), meals (€400), activities (€66). **Total: €1,486.**
- Catalogue conditions checked: the 4-star hotel refuses children under 12, the campsite is closed, the boat trip does not run on Sunday, the water park is closed on Tuesday, the dive requires age 10+, and arrival and departure days count as full days for meals.

### Exercise 06 – Budget
- Source: `statements.csv` (77 transactions over 3 months). Totals were computed with a script, not by hand: **€11,022.35** spent for **€18,000** earned.
- 5 anomalies flagged, for example a duplicated supermarket charge (2 months ago), a streaming subscription billed twice every month, a new unexplained subscription and an unusually high fuel bill.
- 3 savings worth **€1,091.76 per year**.
- Forecast monthly budget on Magrathea (rent €1,650): **€3,042.98**.

### Exercise 10 – Move planner (web app)
- One self-contained `index.html`, no libraries, no internet needed.
- **To run it:** download the file and double-click it, or open `module02/ex10_app/index.html` in any browser.
- Countdown to **Wednesday 13 January 2027, 8:00 am** (5 weeks after 9 December 2026), task list (add / tick / delete), progress bar, and automatic saving with `localStorage`.
- Tested on a 375 px wide (phone) window.

## Rules of the module followed

- All files and folders are named exactly as requested.
- Only the exercises submitted are in `module02/`.
- No sensitive personal data is used: everything is fictional.

## Notes

- Dates in the original story use the "galactic calendar" (year 7419); the app uses the real calendar date of the day it was made.
- The final amounts in this repository can be checked from the data files provided with the subject (`resources/`, not included here).
