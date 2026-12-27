# Semester Planner for LUMS

Your timetable, clashes, exam dates, grades and four-year plan on one page. Free, runs in your browser, no account.

> ## ⚠️ Prototype
>
> A student's learning project. An AI (Claude) wrote the code and no professional has reviewed it.
> **It can be wrong.** Check anything that matters on LMS, Zambeel and your handbook.
> Not an official LUMS tool.

![The three setup steps, the semester timetable, a clash fixed with one button, the degree plan and the privacy screen](assets/tour.gif)

## 1. Open it

- **In your browser:** https://mhdhali572.github.io/semester-planner/ then press **Open the planner**.
- **Or keep a copy:** download [`planner.html`](planner.html) and double-click it.

Nothing to install. Works on a phone too.

## 2. Set it up (about five minutes)

The planner opens on a setup card with three steps.

1. **About you.** Pick your programme and the year you started.
2. **Your files.** Drop them in.

   | File | Where you get it | What it gives you |
   |---|---|---|
   | **Class schedule** (PDF) | Registrar's email | Timetable, sections, clashes |
   | Exam schedule or exam matrix (PDF) | Registrar's email | Exam dates |
   | Course memo (Excel) | Registrar's email | Prerequisite checks |
   | Course outlines (PDF or Word) | Each course's LMS page | Grading weights, so it can work out your grade |

   Only the class schedule is needed. Add the rest whenever you have them.
3. **Your courses.** Tick what you are taking. Sections that fit together are picked for you.

No files yet? Step 2 has a made-up schedule you can try.

## 3. Use it

| Screen | What you do there |
|---|---|
| **My semester** | See your week, fix clashes with one button, keep your own to-do list, see what is coming up |
| **My degree** | Plan all four years against your requirements |
| **More** | Enter marks, see all dates, sync from LMS, change settings |

- **Marks:** type them on a course's page, or sync them from LMS and Zambeel (More → LMS, Zambeel and documents; needs a computer).
- **Back up:** press **Back up** on My semester. Your planner lives in one browser, so a backup file is how you move devices or undo a mistake.
- **Each new semester:** pick the semester on My semester, press **Add files**, drop in the new class schedule.
- **Once a week:** a card asks you to check that no date is missing. It takes five minutes.

## Outlines will not always read cleanly

Every instructor writes outlines differently, so expect one or two to need a hand. You do not need Claude or any other AI for this.

- An outline whose weights add to 100 is added to its course automatically.
- One that does not is listed on My semester under **Outlines to fix**. You get a small table to correct against the outline (graded part, weight, drop lowest, date), then press **Save to course**.
- Open each course once anyway and compare its weights with the outline. A drop rule written away from the grading table can be missed.

In testing it read 28 of 37 real outlines cleanly and flagged the rest.

## Your privacy

- No server, no sign-up, no tracking. The author cannot see anything you enter.
- Your planner and your files stay in your browser. Files are never uploaded.
- The planner never sees your LUMS password.
- The page tells the browser to block every connection except its fonts and its PDF reader.

How to check this yourself: [docs/PRIVACY.md](docs/PRIVACY.md).

## Limits

- Only BS Computer Science has a built-in course list. The other 20 programmes get their requirement blocks from the 2026–27 handbook. **Check them against your own handbook; they change every year.**
- It cannot see seats, holds or department consent. Use Zambeel.
- Predicted exam dates (from the exam matrix) were right for about 94 in 100 exams. Treat them as a first guess.
- Not tested on a real Mac, a real phone, Firefox or Safari.

## More

- [How it works](docs/HOW_IT_WORKS.md): what it reads, what it checks, what was tested.
- [Optional: your own Claude copy](docs/CLAUDE_COPY.md): adds one-button sync and the same planner on every device.
- Found a problem? Open an [issue](../../issues). Remove your name, roll number and grades from screenshots first.
- **Contributors:** never commit registrar files, outlines or backups. This repository is public.

## Thanks

- **Nook, by Hamza Ahsan.** This planner grew out of using it.
- **[LUMS Pro Planner](https://lumsproplanner.com/).** The semester screen borrows its ideas. Use it for live seats, swaps and the Zambeel cart.

Separate from both, and endorsed by neither. Designed by a LUMS student; all code written by Claude, Anthropic's AI.

[MIT licence](LICENSE). Not affiliated with LUMS or Anthropic.
