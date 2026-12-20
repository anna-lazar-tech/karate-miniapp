# 🥋 Karate Trainer

**Learn. Practice. Improve.**

Karate Trainer is a responsive Telegram Mini App designed to help Kyokushin Karate practitioners learn Japanese terminology and explore the philosophy of martial arts.

## Features

- Interactive terminology quizzes
- Japanese-to-Russian and Russian-to-Japanese training modes
- Customizable quiz length
- Topic-based learning
- Japanese terminology dictionary
- Search and category filtering
- Favorite terms with persistent local storage
- Dojo Kun in Japanese, Romaji, and Russian
- Immediate answer feedback
- Training results and mistake review
- Light and dark themes
- Telegram Mini App integration
- Responsive mobile-first interface

## Tech Stack

- HTML5
- CSS3
- JavaScript (ES Modules)
- Telegram Web Apps SDK
- LocalStorage API
- JSON
- GitHub Pages

## Architecture

The application uses a modular architecture with separated business logic, interface components, data storage, and styling.

```text
karate-miniapp/
├── css/
│   ├── variables.css
│   ├── base.css
│   ├── components.css
│   ├── menu.css
│   ├── quiz.css
│   ├── dictionary.css
│   └── dojokun.css
├── data/
│   ├── terms.json
│   └── dojokun.json
├── js/
│   ├── dictionary.js
│   ├── dojokun.js
│   ├── dom.js
│   ├── quiz.js
│   ├── storage.js
│   ├── telegram.js
│   └── utils.js
├── app.js
├── index.html
├── style.css
└── README.md
```

## Design System

The interface combines Japanese-inspired minimalism with a modern mobile-first design.

- Centralized design tokens
- Modular CSS architecture
- Responsive layouts
- Reusable UI components
- SVG icons
- Accessible focus indicators
- Reduced-motion support

## Running Locally

Clone the repository:

```bash
git clone https://github.com/anna-lazar-tech/karate-miniapp.git
cd karate-miniapp
```

Start a local HTTP server:

```bash
python -m http.server 8000
```

Open `http://localhost:8000` in your browser.

## Roadmap

- Flashcards
- Training with favorite terms
- Detailed learning statistics
- Vocabulary progress tracking
- Daily learning goals
- Spaced repetition

## Author

**Anna Lazar — Software Developer**

- Portfolio: https://annalazar.tech
- GitHub: https://github.com/anna-lazar-tech

---

**OSU! 押忍**