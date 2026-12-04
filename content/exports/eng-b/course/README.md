# English B — course lessons

`english-b-course.pdf` matches the English C course booklet's design and combines:

1. **Identity** — 11 lessons, 11 August–4 September 2026.
2. **The American South** — 12 lessons, 11 September–9 October 2026.
3. **South Africa** — cover and unit description only, with a link to [the course on Edaptio](https://app.edaptio.com/groups/857483/courses/62863); no individual lessons or worksheets are imported.
4. **The Future Is Written** — 7 lessons, 11–25 November 2026.
5. **Worksheets** — 23 distinct PDFs imported in full, indexed by unit.
6. **Notes** — eight analysis guides and models, with internal navigation.

The 153-page booklet preserves the English B lesson content and dates. Each unit includes an illustrated opening and its description, texts, and key terms. Hidden teacher notes are omitted; source Markdown is unchanged. YouTube videos appear as cached, verified titles with segment times where specified. Readings are referenced but not appended, matching the English C booklet.

Rebuild from the repository root:

```sh
node scripts/build_course_pdf.mjs --course --eng-b
```

Requires the repository's Node dependencies, LuaLaTeX, and EB Garamond. Static Noto Sans font files are bundled in `assets/fonts/` (from the notofonts/noto-fonts repository, under the SIL Open Font License). Video metadata is cached in `scripts/course_video_titles.json`, so rebuilding requires no network.

The editable source is `english-b-course.tex`. Keep `assets/` and `materials/` beside it when recompiling. The PDF itself is self-contained for images and worksheets.
