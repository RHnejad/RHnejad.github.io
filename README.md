# RHnejad.github.io

Personal website of Reyhaneh Hosseininejad, a PhD researcher in robotics at EPFL's VITA Lab working on computer vision and machine learning for 3D human motion.

Live at: https://rhnejad.github.io

## Structure

- `index.html`: home (about, publications, contact)
- `projects.html`: projects across PhD, master's, undergraduate, and side work
- `cv.html`: full CV
- `beyond.html`: personal interests and non-work
- `styles.css`: all styling
- `assets/`: images, CV PDF, fonts, favicon
- `assets/photos/`: Beyond page photos (1800px) and `thumb/` copies (720px wide). Strip GPS/EXIF before adding a photo.
- `llms.txt`: short Markdown summary for AI agents ([llms.txt spec](https://llmstxt.org/))
- `cv.md`: Markdown copy of `cv.html` for AI agents. **Update it whenever `cv.html` changes.**
- `.nojekyll`: serves files as-is, so `cv.md` is not turned into a second `cv.html`

Static site, no build step. GitHub Pages serves from the root of `main`.
