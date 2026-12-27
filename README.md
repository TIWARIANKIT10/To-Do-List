# To-Do List

A small vanilla JavaScript to-do list app built with plain HTML, CSS, and JavaScript — no frameworks or build step.

## Features

- Add tasks from the input form
- Edit an existing task in place
- Delete individual tasks, or clear the whole list at once
- Success/danger alert messages for add, edit, and empty-input actions
- Tasks persist across page reloads via `localStorage` (key: `list`)

## Usage

Open `index.html` in any modern browser, or serve the folder with a static server:

```bash
npx serve .
```

Type a task (for example, "homework") and press **Add Task**. Tasks are saved locally in your browser, so they are still there when you come back.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page markup: task form, list container, clear button |
| `index.css` | Styling for the form, list items, and alerts |
| `index.js` | App logic: add/edit/delete/clear, alerts, `localStorage` persistence |
