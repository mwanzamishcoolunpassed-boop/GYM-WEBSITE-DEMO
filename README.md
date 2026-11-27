# MIZCYR — Premium Gym & Fitness Experience (Demo)

A responsive, frontend-only fitness website built with HTML5, CSS3 and vanilla JavaScript.

## Run locally
1. Extract `mizcyr-gym-website.zip`.
2. Open `mizcyr-gym-website/index.html` in a modern browser.
3. Internet access is recommended for Google Fonts and the Unsplash photography. The core layout and interactions run locally.

## Included
- Responsive landing page and mobile navigation
- Dark/light theme preference saved in LocalStorage
- Workout library with category filters, search and detail modals
- Fictional 3D-inspired toon coach directory with animated character cards and profile modals
- Goal-based general workout suggestions
- Nutrition inspiration cards and a local meal idea list
- Motivational quote rotation and saved favourites
- Progress dashboard, weekly target, session logging and history
- LocalStorage persistence and demo reset
- Classic 3D-inspired CSS motion, floating hero sculpture, toon character animation, reduced-motion support and keyboard-accessible controls

## Demo limitations
This is a demonstration project, not a real gym service. There is no authentication, membership, payment, booking, backend, cloud sync or professional coaching service. Coach profiles, statistics and content are sample/demo content. Workout suggestions are general educational ideas, not medical advice. Consult an appropriate qualified professional if you have health concerns or need individual guidance.

Progress, theme, meal ideas and favourite quotes are stored in LocalStorage in the current browser on the current device. Clearing browser site data may remove them.

## Project structure
```
gym-website/
├── assets/
│   ├── icons/
│   └── images/
├── index.html
├── styles.css
├── script.js
└── README.md
```

Photography is loaded from Unsplash image URLs; Google Fonts are loaded from Google Fonts. Replace those URLs with locally licensed images if you need a fully offline build or redistribution rights.
