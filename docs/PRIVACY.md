# Privacy: where your data goes

**Short version: nobody runs a server for this planner.** There is no sign-up, no analytics and no tracking. The app is one HTML file that works on your own device.

You do not have to trust this page. The last section shows how to check it.

## What is stored, and where

| Thing | Where it lives | Who can see it |
|---|---|---|
| Your planner (courses, marks, plans, notes) | Your browser's storage on your device | You |
| The same planner, if you use your own Claude copy | Also your Claude account, in private storage for that copy | You. Not the planner's author. |
| Registrar files and outlines you add | Read in your browser. Only the rows for your courses are kept. | You |
| Backups | A file you export yourself | Whoever you give it to |
| Your LUMS password | Never read, never stored by the planner | Nobody through this app |

## What goes over the internet

| Request | When | Does it carry your data? |
|---|---|---|
| Fonts from Google Fonts | When the planner opens | No |
| A PDF reader from cdnjs | The first time you open a PDF | No |
| Your Claude account storage | Only in your own Claude copy, when you change something | Yes, to your own account |

Like any website, those two servers see that some device asked for a file. They do not receive anything from your planner.

**The PDF reader is pinned.** The planner carries a fingerprint (a SHA-384 hash) of the exact PDF reader files it was tested with. If the file on the internet differed by a single byte, your browser would refuse to run it.

**Outside Claude, the planner locks itself down.** When you open it from the website or as a downloaded file, it sets a browser rule (a Content Security Policy) that blocks every connection except the two above. The browser enforces it, not the app. If the code had a bug or was tampered with, a request to anywhere else would still be refused.

## LMS and Zambeel sync

- Sync runs **on your computer**. It opens a browser window where you sign in on the real LUMS pages.
- It reads what those pages show you: marks, weights, due dates, timetable and exam dates.
- It **only reads**. It does not submit, enrol, drop or change anything.
- What it reads goes to your planner and nowhere else. You review it before it is applied.
- One-button sync talks to that browser through a local port (9333) that only your own computer can reach.
- **Hidden sync** (Windows, off by default) keeps you signed in using the sync browser's own saved sign-in, on your computer. The planner still never reads your password.
- **Background refresh** (Windows, only with hidden sync) runs the same read every 6 hours while the planner is open. You can switch it off on the Sync screen. Nothing it reads is applied until you review it.

## Claude and other AI assistants

The planner does not use any AI by itself. An assistant only receives what you paste or attach in a chat yourself.

- A **check sheet** contains course weights and the outline lines they came from. It has no marks.
- If you use your own Claude copy, your planner is saved in your Claude account. Anthropic's privacy policy covers that storage.

## What the author can see

Nothing. The author has no server, no database and no logs. Issues you open on GitHub are public, so remove your name, roll number and grades from screenshots.

## Check it yourself

1. **Watch the network.** Open the planner, press F12 and choose the Network tab. Use every screen. You will see the fonts, and the PDF reader if you open a PDF. Nothing else.
2. **Go offline.** Load the planner, then turn off Wi-Fi. Everything works except sync and opening a PDF for the first time.
3. **Read the rule.** Search `planner.html` for `Content-Security-Policy`. The line `connect-src 'none'` is what forbids sending data. Search for `PDF_SRI` to see the PDF reader's fingerprints.
4. **Try to break it.** In the browser console, run `fetch('https://example.com', {method:'POST', body:'test'})`. The browser refuses.
5. **Read the code.** It is one file with no hidden parts.

## Limits of these promises

- They describe this code as published here. A copy someone else changed could behave differently, so get it from this repository.
- In your own Claude copy, Claude's platform sets the network rules instead of the planner.
- Your browser, your extensions and your device are outside the planner's control.
- This is a prototype written by an AI and not professionally audited.
