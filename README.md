## How I think

### 1. How did you model employees, brands, processes, pods, and their relationships?
Employees belong to pods, each with a lead. Each process belongs to a brand and has its own calendar and minimum staffing. Assignments link employees to processes as primary or backup. Leave, holidays, manual overrides and temporary covers are separate records.

### 2. How does your system generate a roster and check the constraints?
A greedy heuristic picks each person's weekly off, penalising uncovered processes, crowded pod days and missed preferences. Each day is checked for leave, offs, brand calendar, primaries and then backups. Shortfalls, overloads and runs over 6 days block publishing. Preferences only warn.

### 3. How did you handle single-resource and multi-employee brands?
Both use the same logic. A single-person brand depends on a backup. Shared processes count all primaries towards the minimum.

### 4. What happens when a sole owner is unavailable on a required day?
A backup covers if free. Otherwise the gap is listed with up to 3 candidates.

### 5. How do you handle conflicting requirements or insufficient staffing?
The system never invents coverage. The issue stays visible and publishing is disabled.

### 6. What is automated and what is left to people?
Weekly offs, standard backup cover and validation are automatic. Call-ins, briefing and publishing are human decisions because they affect people and clients.

### 7. What would you change if the team and brand count doubled?
Add a shared database with login and roles, an OR-Tools CP-SAT solver and server-side validation.

### 8. What would you improve first with one more week?
Automated tests, shift timings, a shared backend, approvals and date-specific minimums.

## Limitations
The greedy scheduler may miss a feasible solution. There are no shift timings, pod-lead approval, separate availability settings (only leave and weekly offs) or check for consecutive days across months. Data is not shared between users.
