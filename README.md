# Will Nguyen's website

A simple static site. Open `index.html` in a browser to preview it, or run `python -m http.server` here and visit `http://localhost:8000`.

- `index.html`: short intro, links, and contact
- `cs.html`: research, publications, talks, awards, teaching
- `art.html`: painting, drawing, 3D rendering, animation, UI/UX
- `styles.css`: shared styling
- `assets/art/`: web-sized artwork (`thumb/` for the grid, `full/` opens on click)

## Adding artwork

Resize the image (about 1600px on the long side for `full/`, 640px for `thumb/`), put both copies in `assets/art/<category>/`, and add a figure to the right gallery in `art.html`:

```html
<figure><a href="assets/art/painting-advanced/full/15.jpg"><img src="assets/art/painting-advanced/thumb/15.jpg" alt="Title" loading="lazy"></a><figcaption><strong>Title</strong><span>Size, medium</span></figcaption></figure>
```

The raw `art portfolio/` folder (original files, .blend projects, large videos) is in `.gitignore` and is not published. GitHub rejects files over 100 MB, so upload long animations to YouTube or Vimeo and embed them instead.
