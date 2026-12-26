# UP-Skill Material Hub

A responsive learning dashboard with Home, Edit, and About sections. The Edit section lets you change the dashboard title, paths, topics, and resource names/URLs, then download the updated JSON.

## Run

Open `index.html` through a local web server (for example, VS Code Live Server). A server is needed so the page can load `data.json`.

## Update the content

1. Open **Edit** and make your changes. Add or remove learning paths, topics, and resources as needed.
2. Select **Download JSON**.
3. Replace the existing `data.json` with the downloaded file. Browsers do not allow the page to overwrite local files automatically.

## Files

- `index.html` — dashboard layout and rendering
- `style.css` — page styling
- `data.json` — dashboard title, categories, and resource links
