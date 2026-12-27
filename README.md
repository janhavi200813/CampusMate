# CampusMate
#### Video Demo: https://youtu.be/H22h_BVIMEo?si=_VzOFLluVz5lzABs
#### Description:

CampusMate is a web app that helps a college student keep their timetable, assignments, notes and goals in one place. I built it because student life is spread across many small things: a class schedule on one sheet, deadlines in a chat, notes on paper. I wanted one simple page that answers "what do I need to do today?" as soon as it opens.

The app is made with plain HTML, CSS and JavaScript. There is no framework, no build step and no server, so it runs by opening `index.html` in a browser. All data is saved in the browser's `localStorage`, so it is still there after a refresh.

## What the app does

- **Dashboard:** greets the user by time of day, shows the next class and how long is left, today's classes, the three most urgent pending assignments, and goal progress. A red warning appears when an assignment is overdue and links to the overdue list. Assignments can be completed, and goals can be added, straight from the dashboard.
- **Timetable:** a Monday to Friday grid. Classes can be added and removed, and today's column is highlighted.
- **Assignments:** each has a subject, title, due date and priority (high, medium or low). They can be edited, completed, deleted, filtered (all, pending, completed, overdue) and searched. Completed ones sink to the bottom, and the card edge is coloured by priority.
- **Goals:** a checklist with a progress bar.
- **Notes:** short notes with search.
- **Settings:** change the displayed name, download all data as a JSON backup, restore from a backup, or delete everything.
- **Dark mode**, remembered between visits.

## Files

- `index.html` is the dashboard. It contains empty containers, and `showDashboard()` fills them from saved data.
- `timetable.html` is the weekly grid page with the "add class" form.
- `assignments.html` has the assignment form, filter buttons, search box and list.
- `goals.html` has the goal input, progress bar and list.
- `notes.html` has the note form, search box and note cards.
- `settings.html` has the name setting, backup and restore buttons, and the reset button.
- `style.css` is the one stylesheet for every page. All colours are CSS variables at the top, and dark mode just redefines them.
- `script.js` holds all the logic, shared by every page. It is split into labelled sections: helpers, settings and dark mode, header, timetable, assignments, goals, notes, dashboard, settings and backup, and keyboard shortcuts.

## How it works

Every feature follows one pattern: **load the data from `localStorage`, change it, save it, then redraw the page.** For example, "Mark Complete" loads the assignment list, flips `done` on one item, saves the list, and calls `showAssignments()` to rebuild the cards. Because every page reads the same saved data, the dashboard is always consistent with the other pages. Nothing on it is typed in by hand.

`localStorage` only stores text, so `loadData()` and `saveData()` convert between text and JavaScript objects with `JSON.parse` and `JSON.stringify`. The same JSON format is what the backup file uses, which made export and import short to write.

## Design choices

**No framework or backend.** I considered React and a small server with a database. I decided against both because this app is for one person on one device, and a plain version let me understand every line. The cost is that data lives in one browser only. The backup feature is my answer to that: the data can be moved or saved by hand.

**One shared `script.js`.** I thought about one script per page. A single file with clear sections was easier to follow and avoided repeating the storage code. The tradeoff is that each page loads some code it does not use.

**The header is built by JavaScript.** At first I copied the navigation into every HTML file, which meant fixing broken links in several places. `renderHeader()` now builds it once, so the menu, the active page highlight and the theme button are identical everywhere.

**Dates as whole days.** Deadlines are compared by day, not by hour. `daysUntil()` turns a date into "Due Tomorrow", "Due in 3 days" or "Overdue by 2 days".

**Safe text.** Anything the user types goes through `safe()` before it is placed in the page, so typed text such as `<b>` cannot change the page.

**Usability over decoration.** Errors appear inside the form instead of in `alert()` popups, every field has a label, Enter submits and Esc closes a form, and the subject box suggests subjects from the timetable. Deleting asks for confirmation, and small messages confirm actions. I first tried a more decorative look with gradients and shadows, then removed it for a flat design with one blue accent. Priority colours carry real meaning, so I kept them.

## Limitations

Data is stored per browser, so clearing site data deletes it unless a backup exists. The timetable has weekdays only, and there are no accounts or reminders. These would be the next steps if I continued the project.

## Running it

Open `index.html` in any modern browser. No installation is needed.
