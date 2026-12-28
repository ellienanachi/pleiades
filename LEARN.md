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

## Step 1c: Summary workspace and one agent per workspace

### What we built
- A new `feat-summary` workspace with `content/summary.md`, where your
  About me text lives in Markdown.
- Each feature workspace now shows **only its own agent**:
  structure → `html-builder`, styling → `css-stylist`,
  interactivity → `js-tinkerer`. Summary shows none.

### How it works
- **Sparse-checkout** tells git: "keep tracking every file, but only put
  some of them in *this* folder." Each workspace has its own pattern list:
  ```
  /*                               ← show everything...
  !/.claude/agents/*               ← ...except all agents...
  /.claude/agents/css-stylist.md   ← ...but bring back this one
  ```
  `!` means "exclude", and later lines override earlier ones.
- The hidden agents aren't deleted. They're still in every branch, just not
  in that workspace's folder. `git ls-files -t` marks hidden files with `S`.

### Why these tools
- **Sparse-checkout instead of deleting files:** if each branch deleted the
  other agents, merging all three branches would delete *every* agent.
  Hiding is per-folder and never changes what's saved in git.
- **Summary as Markdown:** it's easier to write and edit than HTML. Later
  we'll have the page load `summary.md` with JavaScript. That works on
  GitHub Pages or a small local server, but not when you double-click
  `index.html`, because browsers block pages opened as files from reading
  other files.

### Try it yourself
Fill in `content/summary.md` with your real About me. Then, in the
`feat-styling` folder, run `git sparse-checkout list` to see that
workspace's pattern list.

---

## Step 1d: An agent for the summary workspace

### What we built
`.claude/agents/summary-writer.md`: a writing helper for `content/summary.md`.
Now every workspace has its own agent.

### How it works
Like the other agents, it's a Markdown file with frontmatter (`name`,
`description`, `tools`) plus rules. Its rules keep it to the summary file
only, and tell it to ask about you instead of making things up.
We also added one line to this workspace's sparse-checkout list so the new
file shows up here.

### Why these tools
- **A writing agent, not a coding one:** the summary is words, so its rules
  are about voice, length, and privacy instead of code.
- **"Ask, don't invent":** an About me should sound like you, so the agent
  asks questions instead of writing a fake bio.

### Try it yourself
Ask the `summary-writer` agent to interview you with three questions, then
write your About me from your answers.
