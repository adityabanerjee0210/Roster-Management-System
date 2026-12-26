# Rosterboard

A monthly roster planner for teams that handle operations for multiple brands.

**Live app:** https://adityabanerjee0210.github.io/Roster-Management-System/

## Running it
It's a single HTML file, so just open `index.html` in a browser. I deployed it with GitHub Pages. There's no login, and data is saved in your own browser.

## Assumptions
The brief left some things open, so I assumed one day shift, one fixed weekly off per person each month, and a daily limit on processes per person. Holidays are sample data. I left the Lumen brand without a backup on purpose, so you can see how gaps are reported.

## Try a change
Go to Data, choose leaves and add a leave. Then open Conflicts and pick one of the suggested people to cover.

## How I think

### 1. How did you model employees, brands, processes, pods, and their relationships?
Each employee belongs to a pod with a lead. Each brand has processes, and each process has its own calendar and minimum staff. Assignments connect people to processes as primary or backup. I kept leave and manual changes separate, so one change doesn't mean rebuilding everything.

### 2. How does your system generate a roster and check the constraints?
First it picks a weekly off for each person, trying to avoid leaving a process uncovered. Then it goes day by day, checking who is available and bringing in backups if needed. If something still doesn't work, it's flagged and the roster can't be published.

### 3. How did you handle single-resource and multi-employee brands?
The same logic handles both. A one-person brand relies on its backup, while a shared process counts everyone assigned to it.

### 4. What happens when a sole owner is unavailable on a required day?
The backup covers if they're free. If not, the app shows the gap and suggests up to three people.

### 5. How do you handle conflicting requirements or insufficient staffing?
Required coverage comes before preferences. If there aren't enough people, I'd rather show the problem than produce a roster that only looks complete.

### 6. What is automated and what is left to people?
The app handles weekly offs, backup cover and checks. A manager decides whether to call someone in and when to publish, since those decisions affect people.

### 7. What would you change if the team and brand count doubled?
I'd add a shared database, user roles and a stronger scheduling solver such as OR-Tools.

### 8. What would you improve first with one more week?
I'd start with automated tests, then add shift timings, a shared backend and pod-lead approval.

## Limitations
The scheduler takes one choice at a time, so it can miss a better solution. It has no shift timings, approval step, separate availability settings or cross-month check for consecutive working days. Data isn't shared between users. Known bug: A primary and backup can both get Sunday off, leaving Kettle and Willow uncovered on Sundays. The app flags this and blocks publishing.
