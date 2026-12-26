# CLAUDE.md

Astro (AstroPaper) blog. Posts are markdown files with frontmatter in
`src/content/blog/`. Post content styles live in `src/styles/base.css` under
`.prose`.

## Spoilers

Write spoilers as plain HTML inside the `.md` file. No JavaScript is involved.

Use `<details>` for whole paragraphs. Keep a blank line after `<summary>` and
before `</details>`, or the markdown inside won't render:

```html
<details>
<summary>What the film is about (spoilers)</summary>

Markdown content here.

</details>
```

Use `.spoiler` for a phrase or sentence. Keep `tabindex="0"` so keyboard and
touch users can reveal it:

```html
The killer is <span class="spoiler" tabindex="0">the butler</span>.
```

The block spoiler styles apply to every `<details>` in a post except the
auto-generated table of contents (the one after `## Table of contents`).
