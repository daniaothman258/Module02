Magrathea Move Planner

HOW TO USE IT
Double-click index.html to open it directly in any web browser with no internet connection. It shows a live countdown to the move (5 weeks from December 11, 2026, set to January 15, 2027 at 08:00 AM), lets you add, check off, and delete moving tasks, updates the completion percentage bar automatically, saves tasks across browser restarts, and adapts to narrow phone-width windows.

WHAT I HAD TO ASK THE AI TO FIX
1. Kept everything inside a single self-contained index.html file without external fonts, icons, or CDN scripts so it works 100% offline.
2. Set the countdown target explicitly to 5 weeks from today at 8:00 AM (January 15, 2027, 08:00) and added a safe localStorage fallback in case a browser restricts storage on local file:// pages.
3. Adjusted mobile responsive layout rules so the 4-box countdown grid and task input/button stack cleanly on narrow phone widths without horizontal overflow.