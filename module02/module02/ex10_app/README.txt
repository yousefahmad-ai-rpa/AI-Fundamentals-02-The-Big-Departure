Magrathea Move Planner

HOW TO USE IT
Double-click index.html: it opens in any browser, with no internet connection needed (one single file).
- Countdown: shows the days, hours, minutes and seconds left until moving day,
  Wednesday 13 January 2027 at 8:00 am (exactly 5 weeks after Wednesday 9 December 2026, the day this was made).
- Add a task: type it in the box and press Enter or click "Add".
- Tick a task with its checkbox (it gets crossed out); click the red cross to delete it.
- The progress bar shows the percentage of ticked tasks.
- Tasks are kept in the browser (localStorage) when you close and reopen the page.
  Note: they are stored per browser, so another browser or a private window starts empty.

WHAT I HAD TO ASK THE AI TO FIX
- The target date had to be calculated from the real day of the exercise, not guessed: 9 Dec 2026 + 35 days = 13 Jan 2027 (a Wednesday). The date is written in the code so the countdown does not move when the page is reopened.
- Saving: the storage calls are wrapped in try/catch so the page still works if the browser blocks storage.
- Safety: tasks are displayed as plain text, so typing something like <b>x</b> shows it literally instead of breaking the page.
- Phone width: checked at 375 px wide; the form stacks vertically, the countdown shrinks, and there is no sideways scrolling.
- Tested: add, tick, delete, progress bar value, and persistence after a reload.
