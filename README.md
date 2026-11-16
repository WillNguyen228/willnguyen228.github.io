# Will Nguyen's website

A static portfolio for research, studio art, prizes, and contact information. Open `index.html` in a browser to preview it, or run `python -m http.server` in this directory and visit `http://localhost:8000`.

- `index.html`: introduction, research interests, CV link, and contact information
- `research.html`: research experience, publications, and conference presentations
- `art.html`: artwork organized by year
- `prizes.html`: awards, grants, and honors
- `styles.css`: shared styling

## Adding artwork

The gallery currently has placeholders because no artwork images were provided. Add image files to the repository (for example, in `assets/art/2026/`), then replace the corresponding `.gallery-empty` element in `art.html` with one or more figures inside that year's `.gallery-grid`:

```html
<figure class="artwork">
    <img src="assets/art/2026/example.jpg" alt="Describe the artwork" loading="lazy">
    <figcaption><strong>Artwork title</strong><span>Medium · 2026</span></figcaption>
</figure>
```

Use descriptive alternative text and update the title, medium, year, and image path for each piece.

## Publishing the CV

The CV links point to `Will Nguyen’s CV for.pdf` in the repository root. Include that PDF when publishing the site; it is currently untracked. Review its contact information before making it public, and only add the personal statement or SOP to the published repository if you intend to share them.
