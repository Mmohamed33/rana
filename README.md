# Ahmed Hafez portfolio

React + TypeScript + Vite site. Pages: home, work, project pages, about, contact.

## Run
    npm install
    npm run dev        # local dev server
    npm run build      # production build into dist/
    npm run preview    # serve the built site locally

Deploy the `dist/` folder to any static host. For clean URLs like /work, set the host to fall back to index.html for unknown paths (single-page app routing).

## Edit
- `src/App.tsx`: pages, projects list, text, contact links (Contact function).
- `src/style.css`: all styling; the light theme is under `.ah-light`.
- `src/photos`: poster images.
