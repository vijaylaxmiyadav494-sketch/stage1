# SeatCraft: Exam Seating Optimizer

OJT / Internship · Track 2: Logic Build · Vijaylaxmi Yadav · Roll No 59

SeatCraft seats 115+ students in classrooms that are not neat grids (broken benches, pillars, accessible seats). Every broken rule adds to a penalty score. The tool builds a quick first plan, then keeps trying seat swaps that lower the penalty.

Live demo: [add your GitHub Pages link]

## Features
- Visual bench grid and room editor (broken benches, pillars, accessible seats)
- Preset rosters of 115, 120 and 128 students
- Penalty score with a per-rule breakdown and worst-offences list
- Automatic assigner with a swap-and-improve loop
- Live seat-swap testing (before and after score)
- Late student and broken bench repair
- Hand plan vs tool plan comparison
- Printable chart per room and roll-number lookup

## Architecture
Room model, roster data, plan (seat to student map), scoring engine, assigner, improver, swap tester, repair, and views (grid, breakdown, print, lookup). Everything runs in the browser. There is no server and no database.

Data flow: Roster + Rooms → Assigner → Plan → Scoring engine → Breakdown and grid → Exam cell edits → Plan changes → Scoring engine again.

## Penalty rules
| Rule | Penalty | Why |
|---|---|---|
| Same subject side by side | 10 | Easiest position for copying |
| Same subject front/back | 6 | Visible, but harder to copy |
| Same subject diagonal | 3 | Weak sightline |
| Roll numbers within 2, side by side | 8 | Friends and copy-sheet neighbours |
| Roll numbers within 2, front/back | 5 | Same reason, lower visibility |
| Accessible seat not given to student who needs one | 50 | Harms the student directly |
| Student unseated | 100 | The plan has failed |

## Tech stack and reasons
| Part | Tool | Why |
|---|---|---|
| Pages and design | HTML, CSS, JavaScript | Runs in any browser, no install, no server |
| Bench grid | CSS Grid | Simple, responsive, easy to colour and click |
| Plan and score | JavaScript arrays and objects | Fast for 115+ students, easy to explain |
| Assigner | Swap-and-improve loop | Quick, and every step is explainable |
| Rosters | CSV import and export (planned) | Matches the exam cell's spreadsheets |
| Seating charts | Browser print | No extra library |
| Hosting | GitHub Pages | Free public link for the live demo |
| Version control | Git and GitHub | Change history and source link |

## Why swaps instead of trying every plan
The number of possible arrangements of 115+ students is far too large to check. Swapping two seats and keeping only changes that do not raise the penalty reaches a good plan in a fraction of a second.

## Run it
Open `index.html` in a browser.
