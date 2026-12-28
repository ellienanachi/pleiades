# LEARN.md

My learning log. After every step: what we built, how it works, why we
chose each tool, and one thing to try myself.

---

## Step 1: Planning docs

### What we built
- `README.md`: the front page of the repo. It says what the project is.
- `docs/PLAN.md`: the idea, the sections, and the step-by-step plan with checkboxes.
- `LEARN.md`: this file.

### How it works
These are **Markdown** (`.md`) files. Markdown is plain text with a few symbols
for formatting: `#` makes a heading, `-` makes a bullet, `**bold**` makes bold,
`[text](link)` makes a link, and `- [ ]` / `- [x]` make checkboxes.
GitHub turns these symbols into a nicely formatted page automatically.

### Why these tools
- **Markdown:** easy to write, readable even as raw text, and GitHub renders it.
- **Planning before coding:** a written plan keeps each step small and gives
  me a checklist to tick off.
- **Plain HTML/CSS/JS (for the coming steps):** nothing to install and no build
  tools, so I learn how web pages really work before using frameworks.

### Try it yourself
Open `docs/PLAN.md` and answer the two **Open questions** at the bottom
(what your level means, and your first achievements). Then look at the file
on GitHub after it's pushed and compare the raw text with how it renders.

---

## Step 1b: Workspaces and Claude agents

### What we built
- Three new **workspaces** next to this one: `feat-structure`, `feat-styling`,
  and `feat-interactivity`, each on its own branch.
- Three **Claude agents** in `.claude/agents/`: `html-builder`, `css-stylist`,
  and `js-tinkerer`.

### How it works
- A workspace is a **git worktree**: a second (or third, or fourth) folder
  attached to the same repository, each with a different branch checked out.
  The command was `git worktree add <folder> -b <new-branch>`. Run
  `git worktree list` to see them all.
- A new worktree starts from a **commit**, so the docs and agents had to be
  committed first. Otherwise the new folders wouldn't have them.
- An agent is a Markdown file with a short **frontmatter** header (`name`,
  `description`, `tools`) followed by instructions. Claude reads the
  `description` to decide when to use that helper, and the agent follows its
  instructions (including your learning rules).

### Why these tools
- **Worktrees instead of switching branches:** each area has its own folder,
  so switching tasks never mixes up uncommitted work.
- **One agent per area:** each helper stays focused. The CSS agent won't
  rewrite your HTML, and the JS agent asks for the hooks it needs instead
  of changing the structure itself.
- **Agents live in the repo:** every workspace gets the same helpers,
  because they're committed files.

### Try it yourself
Open `.claude/agents/css-stylist.md` and add one rule of your own (for
example, a favorite accent color). Then run `git worktree list` in a terminal
and find which folder each branch lives in.

---

## Step 2: Page skeleton

### What we built
`index.html`: every profile section as plain HTML with no styling yet.
Placeholders in `[square brackets]` are for you to fill in.

### How it works
- `<!doctype html>` tells the browser this is modern HTML. `<head>` holds
  information *about* the page (title, character set, viewport for phones).
  `<body>` holds what you actually see.
- **Semantic tags** describe what each part *is*:
  - `<header>`: the profile header
  - `<main>`: the main content, with one `<section>` per profile part
  - `<article>`: a self-contained item (the showcase project)
  - `<ul>` / `<li>`: lists (activity, achievements, badges, links)
  - `<nav>` inside `<footer>`: your links
- **Headings** go in order: one `<h1>` (your name), an `<h2>` for each
  section, and an `<h3>` for each item inside a section.
- **Classes** like `achievement locked` are labels for later. The CSS will
  make `.locked` look greyed-out, and the JavaScript can switch an
  achievement from `locked` to `unlocked`. One element can have several
  classes, separated by spaces.
- `aria-labelledby` and `alt` help screen readers. They connect each
  section to its heading and describe each image.

### Why these tools
- **Semantic HTML instead of `<div>` everywhere:** it's easier to read,
  better for accessibility and search engines, and gives the CSS clear
  things to target.
- **Structure first, style later:** if the content and order make sense
  unstyled, the design is built on solid ground.

### Try it yourself
1. Double-click `index.html` to open it in your browser. It will look
   plain, and that's expected.
2. Replace every `[placeholder]` with your real info.
3. Add a fifth achievement yourself: copy one `<li class="achievement locked">`
   block, change the text, and update the "2 of 4 unlocked" count.
