# Rosterboard
Monthly roster planner for multi-brand operations teams. One static HTML file, no build, no keys.

**Run:** open `index.html`. **Deploy:** push to GitHub, then Settings > Pages > deploy from main.
Data is stored in each browser's localStorage. No login.

## Assumptions
One day shift. Capacity is a per-employee limit on processes per day. One weekly off per week, fixed weekday per month. Sample holidays are illustrative. Backups cover only when needed. Lumen (CS, NDR) deliberately has no backup, to show unresolved gaps.

## Demo a change
Data > leaves > Add row for any employee and date, then open Conflicts. Click a suggested person to assign cover.

## How I think
1. **Model:** pods, employees, brands, processes (brand, calendar, minimums), and assignments (employee, process, primary/backup). Leave, holidays, manual overrides and temporary covers are separate records.
2. **Generation:** a greedy heuristic picks each person's weekly off, penalising uncovered processes, crowded pod days and missed preferences. Each day is then checked: leave, off, calendar, primaries, then backups within capacity. Shortfalls, overloads and runs over 6 days are mandatory issues and block publishing. Preferences only warn.
3. **Single vs multi-resource:** same logic. A single-person brand depends on a backup; shared processes count all primaries against the minimum.
4. **Sole owner unavailable:** a backup covers if free. Otherwise the gap is listed with up to 3 candidates.
5. **Insufficient staff:** it never invents coverage. The issue stays visible and Publish is disabled.
6. **Automated vs human:** offs, standard backup cover and validation are automatic. Calling someone in, briefing a new person and publishing are human decisions, as they affect people and clients.
7. **At double size:** a shared database with login and roles, an OR-Tools CP-SAT solver, and server-side validation.
8. **With one more week:** automated tests, shift timings, a shared backend, approvals, and date-specific minimums.

## Limitations
Greedy scheduling may miss a feasible solution. No month-boundary check on consecutive days, no shift times, no pod-lead approval, data not shared between users.
