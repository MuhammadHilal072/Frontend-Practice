# Frontend Practice

HTML, CSS, and JavaScript practice exercises from my web development learning journey — organized by topic, from page structure and styling to DOM manipulation and working with APIs.

## Overview

This repository is a collection of hands-on practice files rather than a single application. Each folder focuses on one area of frontend development, and most examples are kept as commented-out code blocks so they can be studied and re-enabled one topic at a time. It documents my progression from basic HTML forms and CSS selectors through JavaScript fundamentals, DOM events, and asynchronous programming with Promises, `fetch`, and Axios.

## Topics Covered

### HTML & CSS (`HTML & CSS/`)

- Page structure: headings, paragraphs, links, images, and lists
- Tables with captions, rows, and columns
- Forms and input types: text, password, number, date, time, color, checkbox, radio, range, select, and textarea
- Form actions, including a Google search form and a registration form
- CSS selectors (element, class, ID, descendant, and pseudo-classes) and specificity
- Box model, display, and positioning (static, relative, absolute, fixed, sticky)
- Flexbox and CSS Grid layouts
- Transitions, transforms, and keyframe animations (including a loading spinner)
- Media queries for responsive design
- Bootstrap 5 components via CDN (buttons, cards, badges, alerts) alongside custom CSS
- Icons with Font Awesome and Google Fonts (Material Symbols)

### JavaScript Fundamentals (`JavaScript/basics.js`)

- Template literals and operators (arithmetic, unary, assignment, comparison)
- Conditional statements, logical operators, and switch statements
- Alerts, prompts, and errors
- String methods and method chaining
- Arrays: methods, references, constant arrays, and nested arrays
- Loops: `for`, nested loops, `for...of`, and looping over arrays
- Objects: literals, nested objects, and objects with arrays
- The `Math` object and random number generation
- Functions: arguments, scope, function expressions, and higher-order functions
- Mini projects: a To-Do app and a Guessing Game

### DOM Manipulation (`JavaScript/dom.js`)

- Selecting elements with `getElementById`, `getElementsByClassName`, and query selectors
- Changing content, attributes, and styles (`style` and `classList`)
- DOM navigation (parent, children, siblings)
- Adding and removing elements (`append`, `prepend`, `insertAdjacentElement`)
- Events and event listeners, including `this` with listeners
- Keyboard, form, change, and input events
- Extracting data from forms
- Event bubbling
- Mini projects: a Text Editor and a To-Do app

### Asynchronous JavaScript & APIs (`JavaScript/advance.js`)

- The call stack and breakpoints for debugging
- Synchronous vs. asynchronous behavior and JavaScript's single-threaded nature
- Callbacks and callback hell
- Promises: `then()`, `catch()`, and promise chaining
- Async/await, including handling rejections with `try...catch`
- JSON: `JSON.parse()` and `JSON.stringify()`
- API requests with `fetch` and with the Axios library
- Sending headers and updating query strings with Axios
- Practice APIs: JSONPlaceholder, Dog CEO (random dog images), and a universities search by country

### HTTP Forms (`index.html` at the repo root)

- GET and POST request forms with username/password fields, built to practice how form data is sent to a server endpoint (`/register`)

## Tech Stack

| Technology | Used for |
| --- | --- |
| HTML5 | Page structure, forms, tables, and media |
| CSS3 | Selectors, layout (Flexbox/Grid), positioning, animations, media queries |
| JavaScript (vanilla) | Fundamentals, DOM manipulation, events, async programming |
| Bootstrap 5 | Component practice via CDN in `HTML & CSS/index1.html` |
| Axios | HTTP requests in the API practice examples (loaded via CDN) |
| Font Awesome / Google Fonts | Icons and fonts in CSS practice pages |

## Project Structure

```text
Frontend-Practice/
├── index.html            # GET & POST request form practice
├── HTML & CSS/
│   ├── index.html        # HTML practice: structure, tables, forms, inputs
│   ├── index1.html       # CSS/Bootstrap practice pages and components
│   ├── style.css         # CSS practice: selectors, layout, animations
│   ├── cat.jpg           # Practice image
│   └── dog.jpg           # Practice image
└── JavaScript/
    ├── index.html        # Demo page for the JavaScript examples
    ├── style.css         # Styles for the demo page
    ├── basics.js         # JavaScript fundamentals
    ├── dom.js            # DOM manipulation and events
    ├── advance.js        # Async JavaScript, JSON, fetch, and Axios
    ├── cat.jpg           # Practice image
    └── dog.jpg           # Practice image
```

## Prerequisites

- A modern web browser (Chrome, Edge, Firefox, etc.)
- Internet access for the examples that load Bootstrap, Axios, Font Awesome, or Google Fonts from a CDN, and for the API practice examples
- A code editor (such as VS Code) to uncomment and experiment with examples

## Getting Started

No installation or build step is needed.

1. Clone or download this repository.
2. Open any `.html` file in your browser:
   - `index.html` — GET/POST form practice (see Notes below)
   - `HTML & CSS/index.html` and `HTML & CSS/index1.html` — HTML, CSS, and Bootstrap practice
   - `JavaScript/index.html` — demo page for the JavaScript examples
3. For the JavaScript examples, open `JavaScript/index.html`, then press **F12** and check the **Console** tab. Most examples in `basics.js`, `dom.js`, and `advance.js` are commented out — uncomment the one section you want to try, save, and refresh the page. Note that `JavaScript/index.html` currently loads `advance.js`; to run examples from `basics.js` or `dom.js`, point the page's script tag at that file (or paste the example into the browser console).

## Notes & Limitations

- This is a practice/learning repository, not a production project. Files contain many small examples, most of them commented out, kept for reference and revision.
- The root `index.html` forms submit to `http://localhost:8080/register`; they only work when a local backend server is running at that address, and no backend is included in this repository.
- A few practice pages reference local images that are not in the repo (for example `image.jpg` and `Hilal.png`), so those images will appear broken.
- The active demo in `JavaScript/index.html` is a country/university search UI, but its logic in `advance.js` is commented out, so the search does nothing until that section is uncommented.
- Some examples depend on third-party CDNs and public practice APIs, which may change or be unavailable.

## Future Improvements

- Split the large practice files into smaller, topic-wise files or folders
- Add the missing practice images or remove the broken references
- Turn selected mini projects (To-Do app, Text Editor, Guessing Game) into standalone demo pages
- Add screenshots or short notes for each topic

## Related Project

My Spotify Clone, which grew out of this frontend practice, now lives in its own repository: https://github.com/MuhammadHilal072/Spotify-Clone

## Author

**Muhammad Hilal**

- GitHub: https://github.com/MuhammadHilal072
- LinkedIn: https://www.linkedin.com/in/muhammad-hilal-376197359/
