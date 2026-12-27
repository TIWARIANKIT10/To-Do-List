<div align="center">

# ✅ To-Do List

**A clean, fast to-do list app built with vanilla HTML, CSS & JavaScript.**
No frameworks. No build step. Just open it and start checking things off.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![localStorage](https://img.shields.io/badge/localStorage-persistent-2ea44f?style=for-the-badge)

</div>

---

## ✨ Features

| | |
| --- | --- |
| ➕ **Add tasks** | Type a task and hit **Add Task** |
| ✏️ **Edit in place** | Update any existing task without re-typing it |
| 🗑️ **Delete / Clear** | Remove one task, or wipe the whole list in one click |
| 🔔 **Live alerts** | Instant success / warning feedback on every action |
| 💾 **Auto-saved** | Tasks persist across reloads via `localStorage` |

## 🚀 Quick Start

Open `index.html` in any modern browser — that's it.

Or serve it locally:

```bash
npx serve .
```

Then type a task (for example, *homework*), press **Add Task**, and it's saved in your browser for next time.

## 🗂️ Project Structure

```
To-Do-List/
├── index.html   # Markup — task form, list container, clear button
├── index.css    # Styling — form, list items, alerts
└── index.js     # Logic — add / edit / delete / clear, alerts, localStorage
```

## 🛠️ How It Works

1. On page load, saved tasks are read from `localStorage` (key: `list`) and rendered.
2. Adding, editing, or deleting a task updates both the DOM and `localStorage` immediately.
3. Clearing the list removes every item and deletes the stored list.

---

<div align="center">

Built with ❤️ by [Ankit Tiwari](https://github.com/TIWARIANKIT10)

</div>
