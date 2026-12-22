# Roster desk: Smart Roster Management System

Plain HTML, CSS and JavaScript in one file. No build step, server, login or environment variables (so no `.env.example`). Built with AI assistance.

## Run and deploy
In VS Code, open the project folder, install the Live Server extension, then right-click `index.html` and choose **Open with Live Server**. Opening the file directly in a browser also works. To deploy, push to GitHub and enable Settings → Pages → Deploy from branch (`main`, root).

## Try a change
1. Open January 2027. One gap shows on 1 Jan (Kite NDR). Use **Call in**, then **Publish roster**.
2. Click a working cell until it shows **L**. Coverage is recalculated, cover is reassigned or a conflict appears, and the changes since publishing are counted.

## Approach note
A deterministic, rule-based scheduler: it is explainable and repeatable. The roster is recalculated from data plus manual edits, so a change never needs a manual rebuild.

## How I think
**1. Data model.** Employees belong to a pod (with a lead flag). Each process belongs to a brand and has its own calendar, weekday and Sunday minimum, and shift. Assignments are a many-to-many list between employees and processes.

**2. Generation and validation.** Each person gets a weekly off that avoids brand-mates' days and balances the team; preference breaks ties. Then, day by day, leave, edits, offs and holidays are applied. Any open process below its minimum gets cover from someone on duty who handles the same process type and shift, within a daily cover limit. What is still unfilled is a conflict. Seven working days in a row, overlapping shifts and work during leave are also flagged.

**3. Single and shared brands.** Both use the same rules. A single-owner brand depends on backups from other brands on the owner's off days. A shared brand first counts its own assigned people, and their offs are staggered.

**4. Sole owner unavailable.** Each of their processes looks for a trained backup on duty. If none exists, the gap is flagged, and a trained person who is off can be called in with a comp-off.

**5. Conflicts and shortages.** Coverage and leave are mandatory; preferred offs are warnings. Publishing is blocked while conflicts remain. Minimums are never lowered silently.

**6. Automation and control.** Offs, cover and validation are automatic. Call-ins, leave, rule changes and publishing stay with the manager, because they affect people and clients.

**7. At double the size.** Move to a database with user roles, replace the greedy scheduler with a constraint solver (such as OR-Tools CP-SAT), and recalculate only affected dates.

**8. With one more week.** Explicit skills and backups per employee, a comp-off ledger, fair rotation of offs and tests for the scheduler.

## Assumptions and limits
- Skills are inferred from assigned processes; a shift is Day or Evening.
- Weekly offs are fixed by weekday. The 7-day check does not look into the previous month.
- Cover is greedy, so a valid roster may exist that it does not find.
- Data is stored in the browser only, so each visitor has their own copy.
- One published snapshot is kept.
