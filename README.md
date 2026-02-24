# 🎲 Tambola Ticket Generator

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge)](https://vignan2659.github.io/Tambola-Game/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

> **Try it live:** [https://vignan2659.github.io/Tambola-Game/](https://vignan2659.github.io/Tambola-Game/)

A browser-based **Tambola (Housie) Ticket Generator and Number Caller** built with vanilla HTML, CSS, and JavaScript. The application generates valid Tambola tickets following standard rules — each ticket is a 3×9 grid with exactly 5 numbers per row distributed across defined column ranges (1–10, 11–20, …, 81–90). It also includes an automated number caller with voice announcement using the Web Speech API, making it suitable for hosting Tambola game sessions directly from a browser.

---

## Features

- **Ticket Generation** — Generate single or multiple (up to 10) valid Tambola tickets at once
- **Interactive Marking** — Click on numbers to mark/unmark them during gameplay (green highlight)
- **Automated Number Caller** — Randomly calls numbers 1–90 with voice announcements via SpeechSynthesis API
- **Download Tickets** — Export all generated tickets as a combined PNG image
- **Session Statistics** — Tracks total tickets generated across sessions using localStorage
- **Keyboard Shortcuts** — Quick access keys: `G` (Generate), `M` (Multiple), `D` (Download All)
- **Responsive Design** — Works across desktop and mobile browsers
- **Glassmorphism UI** — Modern gradient-based design with backdrop blur effects

---

## Tech Stack

| Layer       | Technology                        |
|-------------|-----------------------------------|
| Structure   | HTML5                             |
| Styling     | CSS3 (Flexbox, Gradients, Animations) |
| Logic       | Vanilla JavaScript (ES6+ Classes) |
| Voice       | Web Speech API (SpeechSynthesis)  |
| Storage     | Browser localStorage              |
| Rendering   | HTML Canvas (for download export) |

---

## Project Architecture

```
Tambola-Game/
│
├── index.html        # Single-page application (HTML + CSS + JS)
├── package.json      # npm metadata and serve script
├── LICENSE           # MIT License
├── .gitignore        # Git ignore rules
└── README.md         # Project documentation
```

### Workflow

```
User Action (Generate / Call)
        │
        ▼
┌──────────────────────┐
│  TambolaTicketGenerator │
│  (JavaScript Class)     │
├──────────────────────┤
│ generateTicket()     │ ──► Creates 3×9 grid with valid number placement
│ createTicketImage()  │ ──► Renders ticket as interactive HTML table
│ displayTicket()      │ ──► Appends ticket to DOM with labels
│ downloadAllTickets() │ ──► Combines tickets on canvas → PNG export
└──────────────────────┘
        │
        ▼
┌──────────────────────┐
│   Number Caller      │
│   (5-sec interval)   │
├──────────────────────┤
│ Shuffled 1–90 pool   │
│ SpeechSynthesis API  │
│ Visual display       │
└──────────────────────┘
```

---

## Installation & Setup

No installation or build tools required. This is a **zero-dependency** static web application.

1. **Clone the repository**
   ```bash
   git clone https://github.com/Vignan2659/Tambola-Game.git
   cd Tambola-Game
   ```

2. **Open in browser**
   ```bash
   # Simply open the HTML file
   start index.html        # Windows
   open index.html          # macOS
   xdg-open index.html      # Linux
   ```

   Or use a local server (optional):
   ```bash
   # Using npm (requires Node.js)
   npm start

   # Or using Python
   python -m http.server 8000
   # Visit http://localhost:8000
   ```

---

## How to Run

1. Open `index.html` in any modern web browser (Chrome, Firefox, Edge)
2. Click **Generate Single Ticket** to create one ticket, or set a count and click **Generate Multiple Tickets**
3. Click on numbers in the ticket to mark them during gameplay
4. Click **Start Tambola Caller** to begin automated number calling with voice
5. Use **Download All** to save generated tickets as a PNG image

---

## Sample Output

When a ticket is generated, it displays a 3×9 grid where:
- Each row contains exactly **5 numbers** and **4 blank cells**
- Numbers are distributed across columns based on defined ranges (Column 1: 1–10, Column 2: 11–20, etc.)
- Clicking a number cell toggles it between yellow (default) and green (marked)

The number caller announces each drawn number aloud and displays it on screen at 5-second intervals.

---

## Repository Structure

| File           | Description                                                                 |
|----------------|-----------------------------------------------------------------------------|
| `index.html`   | Complete single-page application containing HTML structure, CSS styles, and JavaScript logic |
| `package.json` | Project metadata and npm serve script for local development                 |
| `LICENSE`      | MIT License                                                                 |
| `.gitignore`   | Specifies files and directories to exclude from version control             |
| `README.md`    | Project documentation and usage guide                                       |

---

## Contributors

| Name              | GitHub                                          |
|-------------------|-------------------------------------------------|
| Vignan Karthikeya | [@Vignan2659](https://github.com/Vignan2659)    |
| Contributor 2     | —                                               |

---

## License

This project is licensed under the [MIT License](LICENSE).
