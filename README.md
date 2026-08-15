# WayFinder

An javascript-based interactive journey that guides each reader to the right way into a complex project.

## Ten audience destinations

1. General public, media & educators
2. Scientific & academic community
3. Government, territorial authorities & international organizations
4. Environmental organizations & conservation community
5. Engineering, technology & open-source community
6. Investors, foundations, philanthropists & sponsors
7. Volunteers, researchers & prospective inhabitants
8. Local populations, cultural institutions & civil society
9. Architectural, urban & design community
10. Strategic / long-horizon audience

## Internationalization

Included languages

- English
- French
- Spanish
- Portuguese
- German
- Chinese
- Hindi

The browser checks `navigator.languages` / `navigator.language` and selects the first supported language. Users can override it. Endpoint pages preserve the selection with `?lang=` and have their own selector.

The locale JSON files are deliberately isolated so professional translations can be dropped in without changing application logic.

## Run

Open `index.html` directly, or serve this directory with any static server:

`python -m http.server 8000`

Then visit `http://localhost:8000/`.

Replace the endpoint page copy with the real document entry-point descriptions.
