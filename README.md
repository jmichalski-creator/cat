Cats website

This is a simple single-page website about cats. It includes basic information and a small photo gallery which uses images from Unsplash (loaded via `https://source.unsplash.com`).

How to open

1. Open `index.html` in your browser. On macOS you can right-click and choose "Open With" → "Safari" or "Google Chrome", or run:

```bash
open index.html
```


Notes

- The site is static HTML/CSS and requires no build step or server. Open `index.html` to view it.
- Local images live in the `images/` folder. Current files in that folder:

	- `cat.jpg` (photo) — used as the first gallery image
	- `images.jpeg` (photo) — used as the second gallery image
	- `cat3.jpeg` (photo) — used as the third gallery image
	- `cat4.svg` (illustration) — used as the fourth gallery image
	- `cat1.svg`, `cat2.svg`, `cat3.svg` — additional SVG illustrations included previously

	Note: `cat4.svg` has been removed from the gallery.

To open the site locally:

```bash
open index.html
```

Adding more photos

- To add more photos, copy them into `images/` and tell me the filenames (or name them `cat5.jpg` etc.). I can then update `index.html` to include them and optionally generate responsive sizes and WebP versions.


