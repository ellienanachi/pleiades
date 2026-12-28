---
tags:
  - pleiades
status: in progress
---

# HTML structure

`index.html` (in the `feat-structure` workspace) holds every profile section
as plain HTML. No styling yet, so it looks plain on purpose.

| Profile part | HTML tag | Class |
|---|---|---|
| Avatar, name, level, status | `<header>` | `profile-header` |
| About me | `<section>` | `summary` |
| Favorite project | `<section>` + `<article>` | `showcase` |
| Recent projects | `<section>` + `<ul>` | `recent-activity` |
| Achievements | `<section>` + `<ul>` | `achievements` |
| Skills | `<section>` + `<ul>` | `badges` |
| Links | `<footer>` + `<nav>` | `friends` |

> [!important] Key idea
> **Semantic tags** say what something *is*, not how it looks. `<header>`,
> `<main>`, `<section>`, and `<nav>` help screen readers, search engines,
> and later my CSS.

- **Headings in order:** one `<h1>` (my name), an `<h2>` per section, an `<h3>` per item.
- **Classes are labels for later:** `achievement locked` has two classes.
  CSS will grey out `.locked`, and JS can swap it to `.unlocked`.
- **`alt` and `aria-labelledby`** describe images and sections for screen readers.

**Related:** [[pleiades - Start here]], [[pleiades - Claude agents]]

**Read more:** [MDN: HTML elements reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)
