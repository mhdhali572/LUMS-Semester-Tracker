# How it works

## In one minute

- The whole app is one file, `planner.html`. It runs in your browser. There is no server.
- Your planner is saved in that browser. **Back up** saves it as one file; **Restore from a backup** loads it on another device.
- You give it files. It reads them on your device and fills itself in.
- `index.html` is only the landing page.

## What it reads from each file

| File | What it takes | How well it read real files |
|---|---|---|
| Class schedule (PDF) | Every section's days, times and instructor | 1,565 sections over two semesters; 9 lines not understood, all weekend graduate rows |
| Final exam schedule (PDF) | Exam dates and times | 613 rows, none missed |
| Exam matrix (PDF) | A predicted exam date from your class time | Right for 387 of 411 exams (94%) |
| Course memo (Excel) | Prerequisites, anti-requisites, core lists, Phase I lists, pass/fail | Two semesters read |
| Course outline (PDF or Word) | Grading weights, drop rules beside them, dated exams | 28 of 37 read cleanly; 7 flagged; 2 not readable |

Scanned PDFs have no text and cannot be read. Old `.doc` files must be saved as PDF or `.docx` first.

**Outlines are the least reliable.** So the planner only adds one automatically when its weights add to 100. Any other outline goes to **Outlines to fix** on My semester: a small table the student corrects and saves to the course. The list is kept until each one is saved or discarded. The reader cannot split "Midterms 40%" into two exams, and it can miss a rule written away from the grading table, so open each course once and compare.

**Files get reissued.** One class time changed between the Registrar's PDF and three days later. Add the new file when that happens.

## What it checks

- Two of your classes overlap.
- Two finals on the same day.
- A course is not offered that semester.
- A prerequisite is not in an earlier semester, or a co-requisite is not in the same one.
- Two planned courses are anti-requisites.
- A semester is over or under the credit limits.
- Your plan is short of a degree requirement.

It checks what is on file. It cannot see seats, holds or department consent.

## The three screens

- **My semester:** one semester on one page. What needs attention, outlines to fix, your week as a timetable, your own to-do list, what is coming up, exams, and your courses. **Fix clashes for me** changes as few sections as it can.
- **My degree:** every semester of the degree against your requirement blocks, with a GPA forecast.
- **More:** grades, all dates, this week, an optional study routine, LMS and Zambeel sync, things to confirm, the change log, and settings.

## Programmes

BS Computer Science has a course list and a sample four-year plan. Twenty other programmes have their requirement blocks, total credits and first-year credit cap from the 2026–27 undergraduate handbook; you add the courses. Anything else starts from a blank template.

The handbook changes every year and is not always consistent with itself. Each preset adds a note under Things to confirm with the handbook page, and says where the handbook's own figures disagree.

## Grades

1. Each assessment has a weight and a score. "Six quizzes, best five" is one assessment with one drop.
2. Earned points are added up. For work not yet marked, the planner uses a score you choose.
3. The total becomes a letter using the default cutoffs, or the ones you set for that course.

## Marks from LMS and Zambeel

Typing marks in always works. Sync is optional and needs a computer.

1. You sign in on the real LMS and Zambeel pages, in your own browser.
2. A reader runs on those pages and collects what they show you: marks, weights, due dates, timetable, exam dates.
3. You review what it found, then apply it. It never changes anything on LMS or Zambeel.

On the website or the downloaded file, you start the reader from a bookmark. A plain web page cannot do it by itself, because a browser will not let one site read another. [Your own Claude copy](CLAUDE_COPY.md) does it with one button.

## The weekly check

After seven days, My semester shows a card: sync, read the next two weeks against LMS announcements, mark it checked. This is what stops a moved quiz or a new assignment from being missed.

## Where it runs

| Place | What you get |
|---|---|
| A website (GitHub Pages) | Everything. Each visitor's data stays in their own browser. |
| A phone browser | Everything except sync. "Add to Home Screen" gives it an icon. |
| A file on your computer | The same. Works offline, with plainer fonts. |
| Your own Claude copy | Adds one-button sync and the same planner on every device. |

## What was tested

All automated, in desktop Chrome.

| Test | Result |
|---|---|
| Every screen clicked through, laptop and phone width | No errors |
| Setup from scratch with real registrar files and outlines | Works |
| All 21 programmes, every screen | No errors |
| Phone and tablet profiles | No sideways scrolling; PDF reading works |
| Damaged backups | The planner still opens |
| Script-injection text in every field and document | Nothing ran |
| Attempts to send data out of the page | Blocked by the browser |
| A tampered PDF reader | Refused by the browser |
| Back up, then restore on a second device | Works |
| Section times against LUMS Pro Planner | 150 of 151 identical; the one difference was a Registrar change |

**Not tested:** a real Mac, a real iPhone or Android phone, Firefox, Safari, Windows sync in this version, and real accounts outside one school. No student other than the author has used it.

## Limits

- Sync depends on the current layout of LMS and Zambeel and can break when they change.
- A backup does not include the Registrar's full files. Add them again on a new device to search for courses.
- Nothing here is checked by LUMS.
