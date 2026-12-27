# Optional: your own Claude copy

You do not need this. The website and the downloaded file do everything except the two things below.

**What it adds**

- One-button sync from LMS and Zambeel, instead of the bookmark.
- The same planner on every device, saved privately in your Claude account.
- On Windows, a background refresh every 6 hours while the planner is open.

**What you need:** a Claude account and the Claude desktop app.

## Install

1. On the repository page press **Code → Download ZIP**. Do not unzip it.
2. Start a chat in [Claude](https://claude.ai), attach the ZIP, and paste:

   ```
   Unzip the attached file. Publish the planner.html inside it as a private artifact
   for me, from the file on disk, exactly as it is. Do not open, print, rewrite or
   summarise its contents. Declare the capabilities db, user and desktop.
   Reply with one line when it is done.
   ```
3. Open the planner Claude makes in the Claude desktop app and choose **Install as app**.

## Update

Press **Back up** first. Then attach the new ZIP and paste:

```
Unzip the attached file. Publish the planner.html inside it over my Semester
Planner artifact, from the file on disk, exactly as it is, and keep the same
capabilities. Do not print or rewrite it. Reply with one line when it is done.
```

## A second opinion on an outline (optional)

The planner reads outlines by itself. If you want an AI to double-check one:

1. Open **More → LMS, Zambeel and documents** and press **Copy check sheet**.
2. Paste it into a chat with the outline attached. The sheet carries its own instructions.
3. Paste the corrected sheet back into the box on the same screen and press **Read pasted text**.

A check sheet is a small table of what the planner read, with the outline lines it used underneath:

```markdown
# Course outline check sheet
## ABC 101 — An Invented Course
| Assessment | Kind | Weight % | Drop lowest | Date | Time |
|---|---|---|---|---|---|
| Quizzes | continuous | 20 | 1 |  |  |
| Midterm | sitting | 30 |  | 2027-03-06 | 10:00 |
| Final exam | sitting | 50 |  |  |  |
Total: 100%
Evidence from the outline:
> Quizzes 20%
> • The lowest quiz will be dropped.
```

Pasting a corrected sheet updates weights and dates and adds missing rows. It never deletes anything.
