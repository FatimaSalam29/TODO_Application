<div align="center">

# 🚀 My Daily Tasks

**Your day, organized. Your priorities, crystal clear.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Responsive](https://img.shields.io/badge/Design-Responsive-30A46C?style=for-the-badge)


[Preview](#-preview) · [Features](#-features) · [Design System](#-design-system) · [Structure](#-project-structure) · [Roadmap](#️-roadmap)

</div>

---

## 📖 Overview

**My Daily Tasks** is an elegant, single-page Todo Application interface that brings tasks, deadlines and priorities together in one focused view. It is built with semantic HTML5 and CSS3.

> **Version 1** is a static design. Buttons and forms are not functional yet.

## 📸 Preview

| 💻 Desktop | 📱 Mobile |
|:---:|:---:|
| <img src="screenshots/desktop.png" alt="Desktop view" width="560"> | <img src="screenshots/mobile.png" alt="Mobile view" width="200"> |

## ✨ Features

- 📊 Progress ring showing completed tasks
- 📝 Form with task title, due date and priority
- 🔍 All, Active and Completed filter buttons
- 🎯 Color-coded priorities: 🔴 High, 🟠 Medium, 🟢 Low
- ✅ Line-through style for completed tasks
- 📱 Responsive on mobile, tablet and desktop

## 🛠️ Built With

| Technology | Purpose |
|---|---|
| HTML5 | Semantic page structure |
| CSS3 | Styling, Flexbox, Grid and media queries |
| Google Fonts | Bricolage Grotesque and Figtree |
| Git & GitHub | Version control and hosting |

## 🎨 Design System

| Role | Color |
|---|---|
| Ink (header) | `#102A43` |
| Accent (buttons) | `#5B3DF5` |
| Page background | `#EEF1FB` |
| High priority | `#E5484D` |
| Medium priority | `#F5A524` |
| Low priority | `#30A46C` |

## 🧩 Page Architecture

```mermaid
graph TD
    A[My Daily Tasks] --> B[Header with progress ring]
    A --> C[Main]
    A --> D[Footer]
    C --> E[Add Task form]
    C --> F[Filter buttons]
    C --> G[Task list]
```

## ♿ Accessibility

- Semantic HTML5 landmarks: `header`, `main`, `section`, `nav`, `footer`
- Labels linked to form fields and task checkboxes
- Visible keyboard focus outlines

## 📂 Project Structure

```
todo-application/
├── css/
│   └── style.css
├── screenshots/
│   ├── desktop.png
│   └── mobile.png
├── index.html
└── README.md
```

## ⚡ Getting Started

```bash
git clone https://github.com/YOUR-USERNAME/todo-application.git
cd todo-application
```

Then open `index.html` in your browser.

## 📐 Breakpoints

| Screen | Width |
|---|---|
| 💻 Desktop | Above 768px |
| 📲 Tablet | 481px to 768px |
| 📱 Mobile | 480px and below |

## 🗺️ Roadmap

- [ ] Add, edit and delete tasks
- [ ] Working filters
- [ ] Save tasks in the browser

## 👩‍💻 Author

**Your Name**
GitHub: [@YOUR-USERNAME](https://github.com/YOUR-USERNAME)
