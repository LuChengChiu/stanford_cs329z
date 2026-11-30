# Episodes 1–2 conference deck

Slidev deck based on the repository's Episode 1–2 personal notes, cross-checked against the course summaries. The visual direction is inspired by technical conference talks; it does not use official AI Engineer branding.

```bash
cd slides/episodes-01-03
npm install
npm run dev
```

Use `npm run build` for a static website or `npm run export` for PDF (requires a browser supported by Slidev).

## Present with private notes

Run `npm run dev`. Open the URL Slidev prints in one browser window for the audience, and open the same URL with `/presenter` appended in a second window for yourself. Share only the audience window. Advancing slides in presenter view keeps the audience window in sync. The presenter view shows the current slide, your notes, and a preview of the next slide.

The notes live in `slides.md` as HTML comments at the end of each slide. Anyone with access to the source or a normal static build can potentially access them. Use `npm run build:public` when publishing a copy without notes.
