# Life Tasks: To-Do List App

**A to-do list app with no sign-up that groups tasks into your own categories and limits you to three daily priorities. Everything is saved in your browser.**

https://github.com/user-attachments/assets/26f12928-7098-4d56-a9c5-cf08b985ce27


🔗 [Live Demo](https://melonmuse.github.io/Simple_To_Do_List/)

## Overview
Most to-do apps are either too basic (one long list) or too heavy (accounts, subscriptions, syncing). Life Tasks sits in between: you organise tasks into your own categories, and a cap of three top priorities keeps you focused on what matters today. This was my first project built outside of my university coursework.

## Highlights
- **Custom categories:** create, rename, and delete categories such as University, Work, or Home.
- **Tasks** with checkboxes, due dates, and sorting by date.
- **Top 3 Priorities:** use the 🔥 button to move a task to the priorities box. The limit of three keeps your focus on what matters most.
- **Reminders** for quick notes that don't belong to a category.
- **Automatic saving:** every change is saved instantly and restored when you come back.

## Skills Demonstrated
- Creating, moving, and removing elements with the DOM API and no frameworks
- Saving app state as JSON in `localStorage` and rebuilding the page from it when it loads
- Event-driven UI design (adding, deleting, re-sorting, and moving elements between containers)
- A responsive CSS Grid layout with custom checkbox styling

## Tech Stack
HTML · CSS · JavaScript · localStorage · GitHub Pages

## Getting Started
No installation needed. Open the **[live demo](https://melonmuse.github.io/Simple_To_Do_List/)** in an up-to-date browser.

To run it locally, clone the repository and open `index.html`:
```bash
git clone https://github.com/melonmuse/Simple_To_Do_List.git
```

## Testing
- [ ] Add a category with a few tasks, refresh the page, and check that everything is restored.
- [ ] Give tasks different due dates and check that they sort by date.
- [ ] Try to add a 4th priority. An alert should say that only 3 are allowed.
- [ ] Delete a category and check that its tasks are deleted with it.

## Author
**Abeer Abu Shiekah**
