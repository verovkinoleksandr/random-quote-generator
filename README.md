# Random Quote Generator

A minimal web app that displays a random quote and author from a predefined collection.
Built using plain HTML, CSS, and JavaScript without external libraries.

## Features

- Shows a random quote from an in-code list
- Displays quote text and author
- Loads a quote automatically on initial page load
- Generates a new random quote on button click
- Clean, centered, responsive layout

## Project Structure

```text
Random Quote Generator/
├── index.html   # App markup and quote container
├── style.css    # UI styling
└── script.js    # Quote data and random selection logic
```

## How It Works

The app stores quotes in an array:

```js
[
  { text: "...", author: "..." },
  ...
]
```

Runtime behavior:

1. JavaScript creates and appends quote text and author elements to `#quote-box`.
2. `showRandomQuote()` picks a random array index using `Math.random()`.
3. Selected quote is rendered to the page.
4. Clicking `New Quote` runs the same function again.

## Getting Started

No installation required.

1. Open the `Random Quote Generator` directory.
2. Open `index.html` in a browser.

## Usage

- Open the page to see an initial random quote.
- Click `New Quote` to display another one.

## Notes and Limitations

- Quotes are hardcoded in `script.js`.
- Repeated quotes can appear (random selection is independent each click).
- No external API integration is used.

## Improvement Ideas

- Fetch quotes from an API
- Avoid immediate repeats
- Add quote categories/tags
- Add copy/share actions
- Add transition animations between quotes
