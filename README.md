# Health Articles Viewer

A simple, dynamic web application that demonstrates how to asynchronous fetch data from a local JSON file using the native JavaScript `XMLHttpRequest` API and dynamically manipulate the DOM to render UI elements.

## Features
* **Asynchronous Data Loading:** Reads unstructured article data from a structured `health_article.json` database without requiring a full page reload.
* **Dynamic DOM Manipulation:** Iterates through complex JSON arrays containing nested object paths (lists within articles) to generate clean HTML structures on the fly.
* **Modular Design:** Keeps concerns separated cleanly across `index.html` (structure), `health_article.json` (data), and `health_article.js` (logic).

## Project Structure
index.html           # Main entry point containing the base layout container
health_article.json  # Data feed containing article titles, body copy, and array details
health_article.js    # Ajax engine responsible for the HTTP GET call and UI building

### Live link
* https://mandisi65.github.io/Health_Articles/
