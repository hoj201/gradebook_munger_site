# Gradebook Munger

A single static page that reads a gradebook CSV export and produces:

1. **Copies to print** – how many copies of each assignment to print, based on students' missing work.
2. **Failing students** – everyone whose overall grade is below a cutoff, with their missing work.
3. **JSON / YAML download** – failing students mapped to their missing assignments.
4. **Student reports** – a printable page per student with their overall grade, per-category grades, missing work, scores for chosen categories and lined space for handwritten notes.

## Privacy

Everything runs in your browser. The CSV is never uploaded to a server, and the page loads no external scripts. Do not commit gradebook exports to this repo (`*.csv` is git-ignored).

## Usage

Open `index.html` in a browser (or the GitHub Pages URL) and drop in the gradebook CSV.

Settings:
- **Failing cutoff** – overall grade below this is failing (default 60).
- **Absent** – whether `Absent` counts as missing (default on). `Exempt` and blank cells never count.
- **Categories** – which grading categories to include (default Homework and Classwork).
- **Print copies for** – all students, or failing students only.

The category and Absent settings also apply to the JSON/YAML download.

Student reports (separate **Print student reports** button):
- **Reports for** – all students, failing students only, or one student.
- **Heading** – optional text such as the class name, shown under each student's name.
- **Show scores for** – categories whose assignments are listed with the student's score and percentage, e.g. to mark quizzes/tests to retake (default: categories with "quiz" or "test" in the name).
- **Teacher notes** – lined space that fills the rest of the last page (sized for letter paper). If little room is left, the notes go on a new page.

Reports list missing work in every category and follow the Absent setting. Category grades come from the export's `<Term> - <Category> - Category Score` columns; if the export has none, only the overall grade is shown.

## Expected CSV format

The export needs `First Name`, `Last Name`, `Unique User ID` and `Overall` columns, plus assignment score columns named like:

```
Assignment name (Max Points: 10, Due Date: 8/24/26 11:59pm, Grading Category: Homework)
```

The `Due Date` part is optional; some exports leave it out. Assignments that share a name (e.g. `HW`) are labelled with their due date, or numbered if they have none.
