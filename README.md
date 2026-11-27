# Module Grade Calculator

A simple single-page web app that helps you calculate each **module mark** from individual assessment grades and weightings, and build up the overall **year grade** one module at a time as results come in (a year has 4 to 6 modules).

The UI and logic are contained entirely in [`index.html`](index.html) (HTML + CSS + vanilla JavaScript).

## Features

- **Builds up through the year**: the page starts with one module. **+ Add another module** adds more, up to 6, and the ✕ on a card removes it (there's always at least one).
- **Save and carry on later**: the JSON download is a progress file. Next time, **Load saved results (.json)** restores every module from that file so the student can add the next one. Files from the original single-module version also load. Nothing is stored on the site or sent anywhere.
- **Instructions on the page** explain the save/load cycle. They collapse once a file has been loaded.
- **2 or 3 assessments per module**: each module has its own switch (e.g. Coursework/Practical or Coursework/Practical/Final Exam).
- **Module name and credits** for each module. Credits default to 20.
- **Year grade**: the credit-weighted average of the module marks. Until 4 modules have been entered it's labelled *Average so far* / *Grade so far*, then *Year average* / *Year grade*. Because it's weighted by credits, a 40-credit module counts twice as much as a 20-credit one. If every module has the same credits, this is the same as a plain average.
- **Automatic weighting check**: shows the total weighting and highlights it until it equals **100%**.
- **Input validation**:
  - Weightings must add up to **100%**.
  - Grades must be between **0 and 100**.
- **Weighted average calculation**: calculates a final score (rounded to 1 decimal place).
- **UK-style grade banding** (based on the calculated score):
  - **A (First Class)**: 70+
  - **B (Upper Second / 2:1)**: 60–69.9
  - **C (Lower Second / 2:2)**: 50–59.9
  - **D (Third Class)**: 40–49.9
  - **F (Fail)**: < 40
- **Results**: each module card shows its mark and grade, and the results card lists every module with the average and classification. Changing any value hides the results until you calculate again.
- **Light/Dark theme toggle**.
- **Clear / Start again** button: goes back to a single empty module and hides the results. (It doesn't touch any JSON file you've saved.)
- **Download results** in three formats once there's at least one calculated module:
  - **Spreadsheet (.xlsx)**: a *Summary* sheet (module marks, credits and a live average formula) and an *Assessments* sheet listing every assessment with its contribution.
  - **PDF**: the year summary followed by a breakdown table for each module.
  - **JSON**: the raw inputs and results for the whole year, handy for importing elsewhere.

  The spreadsheet and PDF options load [SheetJS](https://sheetjs.com/) and [jsPDF](https://github.com/parallax/jsPDF) from a CDN the first time they're clicked, so they need an internet connection. JSON export and the rest of the calculator work offline.

## How it works

1. Enter the module's name and credits, the **weight (%)** for each assessment (the total must be **100%**) and the **grade (%)** for each.
2. Click **Calculate**, then download the **JSON** file to save progress.
3. When the next result comes in, open the page, click **Load saved results (.json)**, add another module, calculate, and download a new JSON file.

The app computes each module mark, rounded to 1 decimal place:

\[
\text{Module mark} = \sum (\text{grade}_i \times \text{weight}_i / 100)
\]

and then the year average from those module marks:

\[
\text{Year average} = \frac{\sum (\text{module mark}_j \times \text{credits}_j)}{\sum \text{credits}_j}
\]

Module marks and the year average are mapped to a letter grade and label using the thresholds in the `GRADES` array inside `index.html`.

## Run locally

No build step is required.

- Download / clone the repository
- Open `index.html` in your browser

## Project structure

- `index.html` — the entire app (layout, styling, and logic)
- `README.md` — project documentation
