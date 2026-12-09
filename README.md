# Grade What-If

**Live:** https://2004hrishikesh.github.io/grade-what-if/

A private, single-file grade calculator. Add your courses and weighted categories, type or paste your scores, and see:

- **Current grade** from the work graded so far
- **Projected grade** if upcoming work lands where you set the what-if sliders
- **Score needed on the final** to reach a target letter grade

![Grade What-If showing a course with current, projected and needed-on-final grades](assets/screenshot.jpg)

## Features

- Multiple courses, each with its own weighted categories (assignments, quizzes, midterm, final, or anything else)
- Paste scores straight from Gradescope (`Homework 1  9.5 / 10`) or a spreadsheet (`name, score, out of`)
- Optional "drop lowest N" per category
- Category scores combined by total points or with every item weighted equally
- Editable letter cutoffs (standard +/- scale by default) or a custom target percentage
- Warns when category weights don't add up to 100%
- Export and import a JSON backup
- Light and dark mode; works on phones and laptops

## Privacy

Everything runs in your browser. There is no server, no account, no analytics, and no third-party code. The page sets a Content-Security-Policy that blocks all network requests, so it cannot send your grades anywhere. Your data is saved in your own browser's local storage; use **Export** to keep a backup file.

You can also download `index.html` and open it directly from your computer, with no internet connection needed.

## How the math works

- **Category %:** earned points ÷ possible points (or the average of item percentages, if set to equal weight), after dropping the lowest N items by percentage.
- **Current grade:** weighted average of the categories that have graded work, rescaled by the weights of those categories.
- **Projected grade:** the same, with each upcoming (blank-score) item counted at its what-if value.
- **Needed on final:** the score the final category's upcoming items must average to reach the target, with all other upcoming work at its what-if value.

No rounding and no curves, so treat the result as a **conservative baseline**: curves, rounding up and extra credit usually only help. Check your syllabus for course-specific rules, and enter missed work as 0.

## Usage

1. Add a course and its categories with their syllabus weights.
2. Add items or paste scores into each category. Leave a score blank for upcoming work.
3. Pick a target grade and mark which category is the final (done automatically for a category named "Final").
4. Drag the what-if sliders.

## License

MIT
