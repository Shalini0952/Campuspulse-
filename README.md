# Campusly — College Events

A lightweight, responsive college events directory built with vanilla HTML, CSS, and JavaScript.

## Features

- **Category filtering:** Filter campus events by *All events*, *Tech*, *Music*, *Sports*, *Career*, *Arts*, and *Food*.
- **Live search:** Search events in real time by title, category, or venue.
- **Event registration toggle:** Mark or unmark events as registered directly on each card during the session.
- **Responsive layout:** Adapts across desktop, tablet, and mobile screens.

## Project Structure

```text
campusly/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Getting Started

1. Extract the `campusly` folder.
2. Open `index.html` in any modern web browser (or serve the folder with a local static server).

## Customization

- **Add or edit events:** Update the `events` array in `script.js` with `title`, `category`, `day`, `month`, `time`, `place`, `attendees`, `icon`, and `art` (`tech`, `music`, `sports`, `career`, `art`, or `food`).
- **Update contact email:** Replace `events@yourcollege.edu` in `index.html` with your college or club's event submission address.
