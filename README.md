# Module Grade Calculator

A single-page web app for students to work out their module marks and keep track of their overall grade across the year.

Students fill in one module when its results come out. They see the module mark straight away, can download their results, and come back later to add the next module by loading a saved file. The page never stores anything, so all the data stays in the file the student downloads.

The whole app is one file, [`index.html`](index.html), written in plain HTML, CSS and JavaScript. There's no build step and no server.

**Try it:** [martinsolent.github.io/Module-average-grade-calculator](https://martinsolent.github.io/Module-average-grade-calculator/)

## Video walkthrough

A 95-second narrated video takes students through every step: filling in a module, saving the JSON file, loading it again later, adding more modules and seeing the year grade. It plays at the top of the app page, and you can also [download the MP4](outputs/module-grade-calculator-walkthrough.mp4) to use elsewhere, for example in Moodle or a lecture.

## What it does

- **Video walkthrough.** A short narrated video at the top of the page shows each step.
- **One module at a time.** The page opens with a single module. Students add more with **+ Add another module** as the year goes on, up to six. The ✕ on a module removes it.
- **Module marks.** Each module has a name, a credit value (20 by default) and either two or three assessments. Each assessment has a name, a weighting and a grade. The module mark appears on the card as soon as every grade is filled in.
- **Results as you go.** Underneath the modules, a results card shows the average across every complete module, the grade it equates to, and a table of module marks. It updates as the student types, so there's no Calculate button.
- **Stop whenever you like.** The download buttons appear once a single module is complete. Empty or half-finished modules are simply left out and named in a short note, so they never block a download.
- **Downloads in three formats.**
  - **JSON**: the progress file used to carry on later.
  - **PDF**: a summary page with the average and module marks, followed by a breakdown table for each module.
  - **Spreadsheet (.xlsx)**: a *Summary* sheet with a live formula for the average, and an *Assessments* sheet listing every assessment and its contribution to the module mark.
- **Carry on later.** **Load saved results (.json)** brings back every module from a saved file, ready for the next one to be added.
- **Checks as you type.** Weightings must total 100% and grades must be between 0 and 100. A running weighting total turns green at 100%, and problems are shown in red on the module concerned.
- **Light and dark themes.**
- **Clear / Start again** goes back to one empty module. It doesn't affect any file already downloaded.

## Using it through the year

These steps are also shown on the page, just under the video.

1. **First result:** open the page and fill in the module. When every grade is in, the module mark and the download buttons appear.
2. **Save your progress:** click **JSON** and keep the file somewhere safe, such as OneDrive. Download the PDF or spreadsheet as well if you'd like a copy to read or print.
3. **Next result:** open the page again, click **Load saved results (.json)** and choose the file. Your earlier modules reappear.
4. Click **+ Add another module**, fill it in, and download a new JSON file. Use the newest file from then on.

Until four modules have been added, the results are labelled *Average so far* and *Grade so far*. From four modules onwards they become *Year average* and *Year grade*.

The site doesn't keep a copy of anything. If the JSON file is lost, the student has to type their earlier modules in again.

## How the marks are worked out

**Module mark.** Each grade is multiplied by its weighting, and the results are added up and rounded to one decimal place.

```
module mark = (grade 1 × weight 1 + grade 2 × weight 2 + ...) / 100
```

For example, 65% coursework weighted at 40% and 72% practical weighted at 60% gives 26.0 + 43.2 = **69.2**.

**Year average.** The module marks are averaged and weighted by credits, so a 40-credit module counts twice as much as a 20-credit one. If every module carries the same credits, this is the same as a plain average.

```
year average = sum of (module mark × credits) / total credits
```

**Grade bands.** Both the module marks and the overall average use these bands:

| Mark      | Grade | Classification      |
|-----------|-------|---------------------|
| 70+       | A     | First Class         |
| 60–69.9   | B     | Upper Second (2:1)  |
| 50–59.9   | C     | Lower Second (2:2)  |
| 40–49.9   | D     | Third Class         |
| Below 40  | F     | Fail                |

The bands are set in the `GRADES` array in `index.html` if they need changing.

## Running it

Open `index.html` in a browser. You can also host it with GitHub Pages; no setup is needed beyond turning Pages on for the repository.

The JSON download, file loading and all the calculations work offline. The PDF and spreadsheet buttons load two free libraries, [jsPDF](https://github.com/parallax/jsPDF) and [SheetJS](https://sheetjs.com/), from a CDN the first time they're clicked, so they need an internet connection.

## The saved file

The JSON file holds the date it was saved, the overall average and grade, and each complete module with its name, credits, mark and assessments (name, weight, grade and contribution). Files saved from the earlier one-module version of the calculator can also be loaded.

## Files

- `index.html`: the whole app (layout, styling and logic)
- `outputs/module-grade-calculator-walkthrough.mp4`: the narrated walkthrough video shown on the page
- `outputs/walkthrough-poster.jpg`: the still shown on the video before it plays
- `outputs/voice-samples-george-then-emma.mp3`: two narration voice samples used when choosing the video's voice (not used by the app)
- `README.md`: this file
