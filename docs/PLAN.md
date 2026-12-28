# Build plan

## The idea

A personal portfolio that looks like a game player profile. It's for fun and
for me, not for job hunting (that will be a separate, serious portfolio later).

**Theme:** space / the Pleiades star cluster. Dark navy background,
starlight blue-white accents.

**Rule:** inspired by gaming profiles, not a copy. No Steam logo, name, or
artwork; use my own colors and art.

## Profile sections

| Gaming profile idea | My version |
|---|---|
| Avatar, name, level | My avatar, name, and a level number |
| Status | "Currently playing:" what I'm working on or learning |
| Summary | Short about me |
| Showcase | My favorite project, shown big |
| Recent activity | Recent projects and things I learned |
| Achievements | Milestones I've unlocked; locked ones are my goals |
| Badges | Skills and tools I know |
| Friends | Links to GitHub, socials, friends' sites |
| Comments | Guestbook (bonus, maybe later) |

## Steps

Each step is small. Stop after each one, review, and update `LEARN.md`.

- [x] **1. Planning docs:** README, this plan, LEARN.md
- [ ] **2. Page skeleton:** `index.html` with every section as plain, unstyled HTML
- [ ] **3. Profile header:** avatar, name, level, status; set up the dark theme in CSS
- [ ] **4. Showcase and recent activity:** cards and layout (Flexbox / Grid)
- [ ] **5. Achievements:** locked vs unlocked styles; data kept in a JavaScript list
- [ ] **6. Badges and links**
- [ ] **7. Fun extras:** hover effects, "achievement unlocked" pop-up, starfield background
- [ ] **8. Put it online:** GitHub Pages (free)

## Workspaces and agents

Each area of work has its own workspace (a git worktree + branch) and a
Claude agent in `.claude/agents/` that helps with it.

| Workspace folder | Branch | Steps | Agent |
|---|---|---|---|
| `docs-planning` | `ellienanachi/docs/planning` | 1 | (none) |
| `feat-structure` | `ellienanachi/feat/structure` | 2 | `html-builder` |
| `feat-styling` | `ellienanachi/feat/styling` | 3, 4, 6 | `css-stylist` |
| `feat-interactivity` | `ellienanachi/feat/interactivity` | 5, 7 | `js-tinkerer` |
| `feat-summary` | `ellienanachi/feat/summary` | About me text (`content/summary.md`) | (none) |
| (later) | | 8 | (none) |

All agent files are saved in git on every branch, but each workspace uses
**sparse-checkout** to show only its own agent (feat-summary shows none).

Suggested order: finish and merge `feat/structure` first, because the CSS
and JS both need the HTML to exist.

## Open questions

- What does my **level** mean? (age, years coding, number of projects?)
- What are my first 2–3 **achievements** / **showcase** project?
