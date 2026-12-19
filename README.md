# Maison Levain

Interactive one-page tour of a fictional Paris bakery. The experience combines a photoreal bakery scene, room-to-room walk transitions, product discovery, switches, a minimap, and a personal bakery box.

## Preview

![Maison Levain bakery plan](https://d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20261217_031553_d9444395-c390-43ae-986b-1cf9208aca57.png)

## Features

- Full-screen single-page experience
- 3D view, Walk mode, and Plan mode
- Cinematic transitions between bakery rooms
- Interactive room tags and product pins
- Product cards with prices and add-to-box interactions
- Bakery switches for lights, ovens, street lamps, fresh bread, and front door
- Minimap navigation
- Drag-to-look interaction
- WASD and arrow-key navigation
- Responsive mobile layout

## Project structure

```text
maison-levain-final/
├── index.html
├── README.md
├── css/
│   ├── style.css
│   ├── core.css
│   └── components.css
└── js/
    └── app.js
```

## Run locally

Open `index.html` in a modern browser, or start a local static server from the project directory:

```bash
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## GitHub Pages

1. Create a new GitHub repository.
2. Upload all files and folders from this project.
3. Open the repository settings.
4. Select **Pages**.
5. Set the source to the `main` branch and the root folder.
6. Save the settings and open the generated Pages URL.

## External assets

The project loads fonts, photos, and MP4 walk clips from external URLs. An internet connection is required when the page is opened.

Fonts:

- Archivo
- Figtree

## Browser support

Use the latest version of Chrome, Edge, Firefox, or Safari for the best video, pointer, and responsive-layout support.
