# Working on ellipog.dev

Conventions for this repository. Read this before changing anything.

---

## The one rule: nothing here is authored here

Every documentation page on this site is written in the repository that owns the mod, and copied in
at build time by `scripts/sync.mjs`. **Do not edit anything under `apps/docs/content/`.** It is
deleted and rebuilt on every build, so an edit there is not lost so much as never applied — and the
copy is committed (see the table below), so the next build puts the repository's version straight
back.

If a page on the site says something wrong, the fix is in the mod's repository. The site is a mirror.

The same applies to `apps/docs/manifest.json`: it is a copy of the root `manifest.json`, made because
Next cannot import a module outside its own project directory. Edit the root one.

**One file here is authored here on purpose:** the *shared* vocabulary in `glossary.json`. A term more
than one mod needs cannot live in any one of them, so the shared terms stay at the root and each mod
adds only its own — see the glossary section below for the merge and the collision rule.

---

## The README is not documentation

**Only `<mod>/docs/**` reaches this site. The README never does, and that is deliberate.**

They are different documents for different readers and they overlap only a little:

| | README | docs/ |
|---|---|---|
| Reader | somebody who has just landed in the repository | somebody who has already installed the mod |
| Wants | what is this, how do I build it, which jar | how does it work, how do I configure it, what is the file format |
| Lives | the repository front page, on GitHub | this site |
| Format | plain markdown, must render on GitHub | MDX, may use any element below |

A site that mirrors the README shows a build guide to a player. That is what this site did before the
docs refactor — Armature's own README was telling people to edit
`testModsDirFabric=…/profiles/Tenet Fabric/mods`, which is not just the wrong document, it is the
wrong mod. Docs are now written once, for the reader who has the mod installed.

**The consequence, and the reason it is worth the trouble:** because nothing in `docs/` is rendered by
GitHub, there is no compatibility to preserve. Those files may use any element below, with no import
and no fallback.

---

## What is generated, and what is committed

| Path | Status | Why |
|---|---|---|
| `manifest.json` | **committed** | The one place a mod is named, described and ordered. The catalog, the sidebar and the sync all read it. |
| `scripts/sync.mjs` | **committed** | The only thing that writes into `content/`. |
| `scripts/stats.mjs` | **committed** | Fetches both platforms' download counts. |
| `scripts/check.mjs` | **committed** | Asserts the built site contains what it should. Run by `bun run build`. |
| `hosting/*.json` | **committed** | The host's redirects, cache header and slash rule, one file per domain. The VPS generates its Caddy rules from them, and `check.mjs` reads them against the build. See *Hosting*. |
| `apps/docs/**` | **committed** | The site itself. |
| `apps/docs/content/` | **committed** | The docs, copied from each mod's repository. Generated — never authored here — and committed so the documentation is readable in the repository as well as on the site. |
| `apps/docs/manifest.json` | gitignored | Copied from the root by `sync.mjs`. |
| `apps/docs/stats.json` | gitignored | Download counts from both platform APIs, by `stats.mjs`. |
| `apps/docs/public/site/*.png` | **committed** | The site's two marks, one per theme — **the tab icon and the OG card draw this pair** — plus `portrait.png`, the masthead's image. The marks are copied by hand from the studio repository; the portrait is exported by `bun run portrait`. See below. |
| `apps/docs/.source/`, `.next/`, `out/` | gitignored | Build output. |
| `.cache/` | gitignored | Reserved for git checkouts of mod repositories. See the gap below. |
| `design/planned/` | gitignored | Mods that are not certain to exist: their deferred `suite` entries, the plan for them, and their icon sources. Nothing here is named on the site or in this repository — see *Planned mods are not published*. |

**A generated tree must be wiped, never merged into.** `sync.mjs` calls `rmSync` on `content/` before
it writes anything. If that ever becomes a merge, a document deleted from a mod's repository will
survive on the site forever — and a stale page is worse than a missing one, because nothing about it
looks wrong.

**`content/` is committed, and that is the one place the repository and the site can disagree.** The
mods are still the only place a page is *written* — an edit under `content/` is wiped by the next
build — but a committed copy can be read on GitHub, and a copy that is out of step is exactly the
stale manual this site exists to prevent, one level down. So the sync rebuilds it on every build and
`check.mjs` refuses to pass when the rebuilt tree differs from what is committed: a pin bump and the
regenerated pages are one commit, not two. Nothing else generated is committed — `manifest.json`,
`stats.json` and `out/` are the same copies nobody would read and everybody would have to keep in
step.

---

## Adding a mod

**The first question is not how to add it but whether it exists yet.** Nothing is listed, summarised or
named on this site until it is certain to ship, and the entries for everything else live in
`design/planned/` — gitignored, and out of the repository for the same reason. Read *Planned mods are not
published* below before adding an entry: an idea that gets named in a public repository is one that has
been published, whatever the page does.

1. Add an entry to `manifest.json` with `status: "active"`, plus `repo` and `issues` if you want the
   source row at the foot of its docs pages.
2. Give it a `docs/` folder in its repository, beside its README. **One level of subfolders is the
   shape**: the folder structure becomes the URL structure, and the rail renders each folder as a
   collapsible group — open when it holds the page being read, closed otherwise. A folder with its own
   `index.md` is called whatever that page calls itself (`api/index.md` titled "The API" is the group
   "The API"); a folder without one takes its humanised name.
3. Define any terms the mod coined in `docs/glossary.json` — optional, and the shared vocabulary in the
   site's root `glossary.json` is read first. `bun run glossary` prints the union.
4. Run `bun run build`. The sidebar section, the catalog cell and the contents list on `/docs/` all
   follow from what was actually synced.

There is no step four where you write a page here. That is the point.

A mod with `status: "active"` but **no `docs/` folder** is listed in the catalog and gets no docs
section — and its catalog cell does not become a destination, because `app/page.tsx` derives which mods
have docs from the built pages rather than from the status. A cell that looks like a destination and 404s
is worse than a cell that plainly says there is nothing there yet. It renders only the links it actually
has: its repository, if the manifest gives it one, and never a `docs` link.

If `docs/` exists but has no `index.md`, the sync writes one from the manifest summary. An authored
`index` always wins.

---

## Planned mods are not published

**A mod is named here on the day it is certain to exist, and not before.** `manifest.json` holds only
`status: "active"` entries, `app/page.tsx` renders an entry only when it is active, and `check.mjs`
asserts both halves — that no entry is anything but active, and that the word `planned` appears nowhere on
the built page. Two assertions rather than one because they are two different mistakes: a page that shows
something it should not, and the idea sitting in a public repository waiting for the next edit to render
it.

**The reason is that a name is already the idea.** "A scale and hitbox API" is a plan whether it is on a
card or in a JSON file, and this repository is public and has been indexed — so a `summary`, a `name`, a
`brand` and a `minecraft` target for something that may never ship is the idea published, not a
placeholder for it. The same goes for the served side: `apps/docs/public/icons/<mod>.svg` is deployed, so
a mark for a mod nobody has announced is a filename anybody can fetch. `design/planned/` is where all of
it lives instead:

| File | What it is |
|---|---|
| `design/planned/suite.json` | The entries deferred out of `manifest.json`'s `suite`, in the manifest's own shape so promoting one is a paste. |
| `design/planned/stack-plan.md` | The design plan for the stack section, which names the same mods. |
| `design/planned/icons/` | The icon sources for the mods that have a mark but are not listed. |

**It is one ignored folder rather than three scattered rules, and nothing in it is read by the build.**
`design/planned/` is in `.gitignore`, which makes the whole arrangement one line to understand and one
line to reverse: promoting a mod means pasting its entry into `manifest.json`, moving its icon from
`design/planned/icons/` to `design/icons-source/`, and running `bun run icons`. `scripts/icons.mjs` reads
`design/icons-source/` non-recursively, so a source left in the subfolder is skipped rather than
regenerated — which is what stops an unlisted mod's mark from quietly reappearing in `public/` and being
deployed.

**This is the arrangement the mod repositories already use for their own plans.** Every one of them keeps
a `plan.md` beside a `.gitignore`, so the working document is on disk and out of git. The site's half of
that is this folder; the difference is only that the site had been publishing its half in the manifest.

**What it costs, stated rather than discovered:** the site's own list of what is coming is now invisible
to anybody who is not on this machine, including a future contributor, and `git log` still carries the
entries that were removed. Removing them from the history is a rewrite of a public repository — a
different operation, and not one to start from here.

---

## Where the numbers come from

`scripts/stats.mjs` runs before every build and writes `apps/docs/stats.json`, the snapshot the static
HTML carries. Nothing on the site is a number typed into a file.

**The fetching lives in one file, `apps/docs/lib/platforms.mjs`, and three callers share it:**

- the build script, for the snapshot;
- `api/stats.mjs`, the function the home page polls;
- the browser itself, when that function is not deployed.

It is plain ESM with no Node APIs, because it has to run in all three places. Three copies of this
logic would drift, and the snapshot would then disagree with the first live reading on the same page.
*Freshness of the numbers* below has the polling, the cache and the scheduled rebuild.

**Modrinth** needs nothing: `/v2/user/ellipog/projects` returns every project with its download count
in one request. It used to be `/search`, which also answers in one request but reads an *indexed*
count that lagged the project endpoint by about 0.2%. A live counter that is behind the platform's own
page is the wrong way round.

**CurseForge** is the awkward one — its own API (`api.curseforge.com`) requires a key and there is no
key in this project. So the numbers come from **cfwidget**, a keyless read-only mirror. That is also
where `../beacon` gets them. Three things about it are not obvious and each cost real debugging:

1. **`curl "https://api.cfwidget.com/minecraft/mc-mods/<slug>"` fails with exit 3 on Windows.** The
   shell mangles the URL. Node's `fetch` reaches it fine. Do not conclude the service is down from a
   curl failure — or from the agent's fetch tool returning a 422.
2. **Resolve a project by numeric id, not by slug path.** The two return different payloads. Not
   relevant to a total, but it is why every lookup here goes through `/author/{id}` first.
3. **The author id is needed and cannot be looked up by name.** It is `30254096`, recovered from the
   `members` array cfwidget returns for any of the creator's projects. Beacon's `lib/config.ts` records
   the same number.

**`BP: Origins Edition` is listed by hand.** It is real and public, but cfwidget's author listing does
not return it, so discovery has no route to it and the total is quietly short without it. Its page
prints the exact integer `821` — below 1,000 CurseForge does not round — so that is the number.

Cross-checked against `../beacon/data/snapshots.json`, which records **2,337,541** for CurseForge
against this script's **2,336,720** before the extras line was added, and the 821 difference is exactly
that entry. Two independent implementations agreeing to within one declared gap is the reason to trust
either. If those two numbers ever diverge by anything other than a known gap, one of them is wrong.

---

---

## Motion, and where it is allowed

**The rule: motion marks something happening.** It appears when something loads, changes state or
navigates. Nothing pulses, floats or spins to fill space. **And it is stepped.** Every CSS transition
and animation runs in `steps()` rather than an easing curve, so it reads as frames of pixel art rather
than a tween. That makes it read as one family across the site, rather than a different easing per
component.

| Where | File | What it does, and what triggers it |
|---|---|---|
| Hero structure | `components/world.tsx`, `lib/voxels.ts`, `lib/structures.ts` | Prints itself layer by layer on load, then draws as a hidden-line wireframe. Hover, click, shift-click, drag and `next`; see below |
| Download figures | `components/shuffled-number.tsx`, `components/live-stats.tsx` | Settle on load, then re-settle only the digits a poll changed. The ten-cell meter counts down to the next read and bounces while one is in flight |
| Page change, theme change | `global.css` → `::view-transition-new(root)` | A 4×4 Bayer dither dissolve in sixteen steps. Cross-document view transitions for navigation; `startViewTransition` for the theme toggle |
| Search | `components/search.tsx`, `global.css` | The dialog wipes open over `@starting-style` in six steps over a checkerboard backdrop. While the index loads, a pixel loader runs |
| Copy button | `components/scramble.tsx` | The label decodes through ASCII glyphs to its new word |
| Hover | `global.css` → the bracket rules | CAD corner brackets snap in over three frames |
| Earlier-work bars | `global.css` → `view-timeline: --work` | Each bar fills its cells as the row enters view, scroll-driven and with no JavaScript |
| 404 | `components/pixel-creeper.tsx` | The creeper's fuse flashes |

**Three of those loop, and each is gated.** The structure turns slowly when idle and eases to a stop
under the pointer. The inspector's block turns at 12fps. The creeper flashes. The two canvases stop
drawing when they leave the viewport, and the structure also stops when the tab is hidden.

**The idle orbit draws at 30fps, and the face pass keeps what does not move.** While the structure only
turns (printed, no pointer on it, no debris, nothing just placed) `world.tsx` draws at most every
`IDLE_FRAME_MS`; anything the hand does, and the print, still draws every frame. Which faces touch air
depends only on the blocks, so once the print is done `exposedOf` runs once and the list is kept until a
block is mined, placed or the structure changes; each frame only projects it (`projectFaces`, with the
camera's sines and cosines worked out once per frame instead of per point, and the four corners built
by direct calls rather than `.map` callbacks). A face's fill string is cached per tone and rebuilt only
when the theme changes. The output is bit-identical to the old per-frame pass, and the pass costs
0.22–0.48ms instead of 0.60–1.23ms on the five structures (Bun).

**What a frame costs in the browser**, measured in headless Chrome at a 2x device ratio: at full speed an
idle frame is ~0.6ms and the idle orbit takes ~16ms of main thread a second; at 4x CPU throttling (a
mid-range phone) it is ~4.7ms a frame and ~140ms a second, against ~5.6ms and ~166ms before the colour
cache and the direct corner calls. Roughly three quarters of that is
script and a quarter canvas calls (`fill`, `stroke`), so the next lever, if one is ever needed, is
sorting less (faces barely change order between frames) rather than drawing less.

Under
`prefers-reduced-motion: reduce` every row in the table stops: the structure draws finished and still, the
block shows one frame, the figures do not shuffle, and the view-transition pseudos are switched off.

### The structures

The hero holds one of five structures from the game, drawn on a `<canvas>` as a hidden-line wireframe:

| id | What it is | Its silhouette |
|---|---|---|
| `island` | A floating island of grass, dirt and stone, with one oak | A round top over a hanging keel |
| `pyramid` | A desert pyramid of six sandstone steps, with a doorway and cacti, on a sand plinth | Wide and stepped |
| `cottage` | A plains cottage: cobblestone floor, plank walls framed in logs, glass windows, a spruce roof and a chimney | A gable |
| `portal` | A ruined nether portal on a scrap of floating ground, with netherrack, fallen obsidian and a gold block | A tall broken frame |
| `chunk` | A chunk section with a quarter cut away: layers down to deepslate, a cave, coal, iron and diamonds | A cube with a notch |

**They differ by shape first, because in grey that is all there is to go on.** Five recipes on one
footprint, each a function in `lib/structures.ts` over a fixed hash, so a structure is the same blocks
on every load. Only the choice is random: `firstStructure()` picks any but the one shown last time
(remembered in `localStorage`), so a reload always shows something new, and `next` steps through
the rest. The camera frames whatever was printed, on its footprint and height at the opening pitch.
Mining and building do not re-frame it, and neither does dragging.

**A material is a tone and a hatch**, as in an architect's section. Sand and leaves are stippled, wood
is ruled, sandstone and stone bricks are coursed, obsidian is cross-hatched, and ores and netherrack
are flecked (`MATERIALS` in `lib/voxels.ts`). The hatches are laid in screen space, as a drawing's
are. **Glass is the one clear material.** It hides no face behind it, so the inside of the cottage
shows through its windows, and it is drawn as a veil of paper with two strokes of glint.

A painter's sort of the exposed voxel faces does the occlusion, and the faces are shaded the way
Minecraft shades them: tops lightest, then the sides, then the bottom. Hover picks the face under the
pointer and draws Minecraft's block outline around it, and the inspector names the block and shows it
turning in pixel art (glass, leaves and cactus with their far faces showing through their holes).
Click mines a block and throws a few pixels of its texture. Shift-click or right-click places one.
Drag orbits. `wire` shows the hidden lines, `reprint` puts the structure back, and `next` prints
another.

**Every colour comes from CSS custom properties** (`--world-*`), read again whenever `data-theme`
changes. Light and dark shade in opposite directions, so `--world-face-top` and `--world-face-step`
are per-theme numbers rather than one formula. **The canvas is `aria-hidden`** and nothing on it is
needed to use the page. The keyboard reaches its real buttons, and without JavaScript it is an empty
frame. Until the canvas has chosen, the caption names no structure, so the static HTML is never wrong
about which one is showing.

**The textures are Minecraft's.** `lib/textures.ts` holds twenty-odd 16×16 block textures and the
creeper's face, as greys transcribed from the vanilla 1.21.1 client jar. They are Mojang's artwork. See
*Known gaps*.

### The shuffled number

`components/shuffled-number.tsx` scrambles a figure's digits and settles them left to right, about
300ms, staggered across the earlier-work rows so they read as one gesture. It is used by the hero total
and by each earlier-work row's download count. When a poll changes the value, only the digits that
changed move. A change of length has no positions to compare, so then every digit moves.

**Three properties make it safe, and all three are asserted by `check.mjs` rather than trusted:**

1. **The real value is in the static HTML.** `useState(value)` means the first render — the one Next
   writes into `out/` — is the true number, and the effect only animates *towards* it on the client.
   JavaScript off, a hydration failure, a crawler reading the file: all of them get a correct number
   that simply does not move. This is the property that must never break, and
   `the hero total is in the static HTML` is the assertion that guards it.
2. **The animated copy is hidden from assistive tech, and a second copy is exposed.** A screen reader
   arriving mid-animation would otherwise announce four digits of noise. The two copies are counted in
   pairs by `check.mjs` — by class, not by `aria-hidden`, because the `Arrow` component is also
   `aria-hidden` and counting that attribute gave 15 against 4 the first time.
3. **`prefers-reduced-motion: reduce` skips it entirely**, and there is nothing to undo because the
   server already rendered the right value.

**The one failure mode it genuinely has, and how it is closed:** a scrambling number must not change
width, or the layout shifts on every frame. The digits are monospace and `.shuffle` sets
`tabular-nums`, so the advance width is constant while the characters change. Without that, a "1"
replacing an "8" drags everything to its right.

Punctuation never scrambles and never locks — a comma flickering into a digit reads as a glitch rather
than as an effect.

---

## Linking and terms, two ways to say something once

Two syntaxes, both resolved at **sync** time rather than at render time. The distinction matters: a
cross-mod link is exactly the kind that rots, because the person writing it cannot see the target, so
an unresolvable one has to be a build failure rather than a broken link somebody notices later.

### Cross-mod links

```markdown
[[armature:index]]              -> [Armature documentation](/docs/armature/)
[[armature:index|the seam]]     -> [the seam](/docs/armature/)
[[tenet:index#where-to-start]] -> the same page, at an anchor
```

Three properties, and each is the reason to use it over a URL:

- **The text is taken from the target's own title**, read at build time. Rename Armature's page and
  every link to it updates itself. Typed text goes stale; a lookup cannot.
- **A link to a page that does not exist fails the build**, naming the file it was found in. The error
  distinguishes "no such mod" from "that mod has no such page", because those are different mistakes.
- **`index` is how you reach a section's front page.** `[[armature:index]]`, or `[[armature:]]`, which
  reads more naturally when the link *is* the section. A subfolder's own `index.md` is reached by its
  folder name — `[[armature:toolkit]]` — and the root's `index` stays the root: every index used to
  claim `mod:index`, so a nested index silently replaced the mod's front page rather than being
  addressable at all.

A colon means a cross-mod link. No colon means a glossary term — the two can never be confused.

### Glossary terms

```markdown
[[canvas]]              -> the term, with its definition on hover
[[task|Tasks]]          -> the term with your own text
```

Terms are defined once, in a glossary file, and referenced from any mod's docs. The **shared** vocabulary
lives in `glossary.json` at the site root — it is read first, and a term more than one mod needs belongs
there, because a glossary spans mods and cannot live in any one of them. A mod may also add
**`docs/glossary.json`** for the terms it coined; the sync merges the shared file first, then each mod's
in manifest order, and `[[term]]` resolves against the union, so a mod *uses* a shared term without
redefining it.

Defining a term two places is a **build failure**, not a silent winner: the same id, or the same visible
word, from two sources stops the sync and names both files. The author cannot see the other file while
writing, and a term that quietly points at somebody else's definition is invisible in the rendered page.
A `see` that names nothing is a failure for the same reason — it is a link between terms.

`bun run glossary` prints the merged list with the file each term came from, for the moment before a
term is written: the union spans repositories, so this is how an author sees all of it without anything
being copied into a mod — a copy would be a second home, stale the moment a term is added.

Two things about the implementation that are not obvious:

- **The definition is always in the DOM**, clipped rather than `display: none`. `aria-describedby` can
  only point at something that is in the accessibility tree, so a tooltip injected on hover would be
  announced as nothing at all. Clipping keeps it readable by a screen reader and invisible to the eye.
- **Each term is focusable**, so the definition is reachable by keyboard. A tooltip only a mouse can
  open is the usual reason tooltips are useless.

Every use is collected onto `/docs/glossary/`, and that page is generated by the sync because it needs
a route — but it renders from the same JSON the hover cards read, so the page and the tooltips cannot
disagree.

**The sync reports terms defined but never referenced**, and does not fail on them — naming the file
each one came from. The glossary is partly a reference in its own right, and a term is often added
before the page that needs it.

### `[[...]]` is never transformed inside a code fence

Worth knowing because a page documenting the link syntax would otherwise have its own examples
rewritten into links. The transform walks lines and tracks fence state, and both the alerts pass and
the link pass share that state — which is also why they are one pass and not two.

---

## Page furniture

Four small things, each from one place so none can drift.

| Element | Written as | Comes from |
|---|---|---|
| Prerequisites strip | automatic | `manifest.json` — `minecraft`, `loaders`, `version` |
| Maturity marker | `maturity: draft` in frontmatter | the document itself |
| `@since` chip | `<Since v="0.2.0" />` | typed, because there is nothing to look up |
| Repo and issues row | automatic | `manifest.json` — `repo`, `issues` |

**The prerequisites strip** is three chips under the title — `Minecraft 1.21.1`, `Fabric + NeoForge`,
`Tenet 0.1.3` — one per fact, from `minecraft`, `loaders` and `version` in the manifest. Nobody should
read a page for a version they are not running, and a hand-written "requires 1.21.1" in prose is a fact
that goes stale the moment the manifest changes. It disappears entirely for a mod that has none of those
fields. The loader names are looked up rather than derived, because capitalising the id gives
`Neoforge` — which is why `check.mjs` asserts the correct spelling.

**The maturity marker** is the only frontmatter a document may set for itself — `draft`, `stable` or
`unreleased`. Everything else is generated, because the catalog, the sidebar and the page have to agree
on a mod's name and the manifest is the one place that is written down. `unreleased` carries the
caution colour, because that is the state a reader most needs to know about before trusting the page.

**It is read from the generated file rather than from `page.data`, and that is not preference.**
Fumadocs applies `pageSchema` to every page and that schema is built with `z.core.$strip`, so an
unknown frontmatter key is silently discarded before anything can read it — `page.data.maturity` is
always `undefined`. Extending the schema would mean importing Zod and pinning a library export its own
docs call version-sensitive, which is a lot of coupling for one string. `tocOf` had already established
reading the generated file for the same reason.

**The `@since` chip** goes inline, in a sentence or a table cell, without disturbing the line height.
Deliberately not a link: there is no changelog page yet, and a chip that looks clickable and is not is
worse than one that states a fact.

---

## Writing documentation

Every element below is available in any `docs/**` file. **Nothing needs an import** — the components
are mapped in `apps/docs/components/mdx/index.ts`, and the two that are written as markdown rather
than JSX (`Callout` and the code block) are rewritten into components by `sync.mjs`.

The rule for all of them: **an element beats plain prose when it says something prose cannot.** A
callout for a fact worth noticing, a table for a set of fields, a step list for a sequence. If a page
is mostly boxes, the boxes have stopped meaning anything.

### Callouts

```markdown
> [!NOTE]
> Something worth knowing that does not change what you should do.
```

Four kinds, and they are not interchangeable — each has a different weight of left edge, and one of
them is the only red on the site.

| Kind | Use it for | Looks like |
|---|---|---|
| `[!NOTE]` | A fact worth noticing. Context, a caveat, a "by the way". | Ink edge, sunken ground |
| `[!TIP]` | A better way to do what the reader was already going to do. | Faint edge — the quietest |
| `[!WARNING]` | Something that will **cost time** if missed. | Heavier ink edge |
| `[!CAUTION]` | Something that **loses data or breaks a world**. | <span class="accent">Red</span> — the only red here |

The syntax is GFM, so a callout still reads correctly in an editor and on GitHub. It is rewritten at
copy time, which means the source needs no import and no JSX.

**Do not** use a callout for a quotation. An ordinary `>` blockquote is a quotation and renders as
one; a callout is a statement by the docs, not by somebody else.

### Code blocks

Ordinary fenced blocks. Every one gets a copy button automatically, because the button is attached to
the `pre` element rather than written per block.

````markdown
```cmd
gradlew deployAll
```
````

The language is only a label — there is no syntax highlighting, deliberately, and the design does not
need it. `cmd`, `properties`, `json` and `java` are the useful ones.

Prefer a code block over inline `code` for anything longer than an identifier. A four-word command
inline is harder to read and harder to copy.

### Loader tabs

For the same command on two loaders. The first tab shows by default, and arrow keys move between them.

```jsx
<Tabs items={['Fabric', 'NeoForge']}>
  <Tab value="Fabric">
    Drop the jar in `mods/` alongside Fabric API.
  </Tab>
  <Tab value="NeoForge">
    Drop the jar in `mods/`. NeoForge needs no companion API mod.
  </Tab>
</Tabs>
```

**Use it only for a genuine either/or.** Two tabs that both have to be read are a list, not tabs, and
the reader loses whichever one they do not click.

### Steps

For a sequence where the order matters and each step needs more than one line — a command, or a
sentence and a command.

```jsx
<Steps>
  <Step title="Build the jar">
    ```cmd
    gradlew build
    ```
  </Step>
  <Step title="Copy it into the profile">
    ```cmd
    gradlew deployFabric
    ```
  </Step>
</Steps>
```

The numbers are generated by CSS, so inserting a step does not mean renumbering the ones after it.

A plain `1. 2. 3.` list is the right shape for anything shorter than this. Do not reach for `<Steps>`
to get numbering — reach for it when a step needs a block inside it.

### Tables

GFM tables. Two forms are common here:

- **Key/value**, for a set of facts about one thing — requirements, a version, a default. Write it as
  two columns and let the header row collapse. `| | |` renders no header at all, which is intended:
  an empty header row would otherwise be two sunken cells with nothing in them.
- **Field reference**, for many things with the same shape — a column per property.

Wide tables scroll sideways inside their own box rather than pushing the page wider.

### Linked headings

Automatic. Every `##` and `###` gets a `#` anchor that appears on hover and is reachable by keyboard,
so a section can be linked from Discord or a pull request. Nothing to write.

### The contents rail

Automatic, from the page's own headings. It appears when a page has **two or more** `##` sections —
a contents list for a three-line page is furniture — and disappears below 1100px, where the left
nav matters more than the right.

Nothing to write, and nothing to keep in step: it is derived from the headings at build time.

### Collapsed detail

For the aside that most readers do not need. Native `<details>`, so it needs no JavaScript and works
with a keyboard.

```html
<details>
<summary>If your profiles are named something else</summary>

Edit these two lines in `gradle.properties`:

</details>
```

**A blank line after the `</summary>`** and a blank line before `</details>`, or the contents are
parsed as raw HTML rather than as markdown.

This is the right place for a "if you are in this unusual situation" caveat that would otherwise
interrupt the main flow.

### Previous and next

Automatic, from the sidebar order, and scoped to the mod — so the last Tenet page does not lead into
Armature's docs. Nothing to write.

### The footer row

Automatic. Every docs page ends with a link to the repository and to its issues, taken from `repo`
and `issues` in the manifest — its **own** footer, `DocsFooter`, which is not the site's: that one was
removed. Add those fields to a mod and its pages get the row.

### Tables of contents and anchors: how they agree

The rail's links and the heading ids are produced by **two different code paths** — the rail from
`getTableOfContents` over the markdown source, the ids from Fumadocs' own remark plugin during the
build. They implement the same slug rule and are expected to agree, but they are not the same
implementation, so `check.mjs` asserts that every link in the rail resolves to a heading that exists.
If a heading ever gets a surprising id, that check is what will say so.

*Gaps 1 and 2 are closed. They are kept here, struck through rather than deleted, because the reasoning
is what stops them coming back.*

**1. ~~`sync.mjs` reads sibling folders only.~~ Closed — the pinned checkout exists.**
This was never a refinement, it was a **deploy blocker**, and it took a clone to see it. A checkout of
this repository on a build server contains `.gitignore`, `AGENT.md`, `apps`, `bun.lock`, `manifest.json`,
`package.json`, `README.md` and `scripts` — and no siblings. So `../tenet` did not resolve, every mod
was skipped, and the sync exited non-zero: **the site could not be deployed at all.**

`materialise()` now checks out `.cache/<mod>` at the SHA in `manifest.json`, fetching that one commit
with `git fetch --depth 1 origin <sha>`. (`git clone --depth 1` cannot check out an arbitrary commit —
depth limits you to a branch tip — but fetching one commit by SHA pulls exactly that snapshot.)

**The sibling folder wins by default, which reverses what this note used to say.** Preferring the pin
when one is set would make a local build hide the edit you are in the middle of, and `bun run dev` would
lie about what you are working on. `ELLIPOG_USE_PINS=1` forces the pin, which is how the CI path is
tested on a machine that *has* the repositories.

**2. ~~Nothing shows which revision a page came from.~~ Closed — the sync names its source.**
Every run prints it: `+ tenet 2 page(s) from f770a37`. That is the mitigation the note asked for and it
cost nothing, because the information was already in hand. A stale pin is now legible rather than
silent — and because a pin is a *decision* rather than a mirror, `bun run pins` moves them and the
weekly workflow opens a pull request rather than committing.

**3. The field-reference page from the JSON Schema is not built.**
Deferred with the schema work. `tenet/docs/tenet-quests.schema.json` exists and has real
descriptions in it, and a generated field table would be the only page with substantial content today
— but the format refactor is replacing that schema and adding three per-kind files in a `_schema/`
folder the walker skips, so generating against it now would target a document that is being rewritten.

**8. ~~`design-preview` is a fixture and should be deleted.~~ Closed — it is gone.**
`tenet/docs/design-preview.mdx` exercised every element above, because the design could not be judged
against two short documents with five code blocks and no lists between them, and it was **disposable** by
design — the authoring guide now covers the same ground with real content. `check.mjs` asserted against it
while it was there and skips those assertions politely when it is not, so deleting it did not break the
build. That is what happened, and the reasoning is kept rather than the entry.

**9. There is no syntax highlighting.**
Considered and left out: highlighting is a second renderer, a theme pair and a large dependency for
something the design does not depend on. The language label on a code block is a label, not a promise.
**Search is no longer part of this gap.** It is a Pagefind index — `bun run search`, built into
`out/_pagefind/` — with the palette in `components/search.tsx` and its data layer in `lib/search.ts`. The
index is not fetched on page load: `loadSearch` is warmed on the trigger's first hover, and
`data-pagefind-ignore` keeps the page furniture out of the results.

**10. ~~The shuffle effect is unverified by eye.~~ Closed.** It has been watched running, frame by
frame, in headless Chrome over the DevTools protocol, alongside the live polls that re-shuffle only the
changed digits.

---

## The catalog's bands, and what they group by

The home page's catalog is grouped by **brand first, and status inside the cell**. Two brand bands —
`Stellar`, the developer suite, and `ellipog`, the gameplay portfolio — plus `Earlier work`, which is the
released addons and packs.

**Brand first, because that is what the architecture says the site is.** Aaen Studios is the parent
engineering mark, Stellar is the developer suite, ellipog is the creator identity the gameplay content
ships under. A reader who arrives for Tenet should see that it belongs to a suite, and the two families
should not be filed together. The bands were status-first before this ("In development" / "Planned"), and
**status did not disappear**: every cell states it in its own footer — `released · v1.0.0` for the shipped
mods, `in development` for anything still unlisted-unreleased — which is where a reader looks after the
name. What changed is which question the band answers — *whose is this* before *how far along is it*.

**`planned` is no longer one of the words a cell can say, because there is no longer a cell that could say
it.** Every listed mod is active — see *Planned mods are not published* — and a shipped one states its
version rather than deriving it from a field that used to have one value. `in development` remains the
fallback for a future entry that is certain but not yet shipped. The status is still what the page filters
on, which is the part worth keeping.

**Every suite mod declares its `brand` in the manifest, and `check.mjs` asserts it.** A mod without one
renders in neither band and vanishes from the page without an error — the same class of silent failure as
the `a.grid-cell` selector below, and the reason the assertion exists rather than a convention. The two
band heads are asserted too, so the page cannot quietly stop naming the suite it groups by.

**The three Stellar cells sit three-up**, one row; the gameplay band renders nothing
at all, because it has no cells — a label, a rule and nothing under them reads as a section that failed
to load, which is the one thing an unbuilt section must not look like. So the page draws a band only when
the manifest gives it an active mod, and the band comes back the day it does. That is the same rule the
stack plan states for empty tiers: **no "coming soon" slots.**

The 2-up band the in-development mods used to get existed for the wide summary, and losing it is this
arrangement's one cost — at three-up the summaries wrap a line or two further. The trade was taken
because the suite is the thing being shown, and the cells in rows say that better than two bands of two
and four ever did.

---

## The catalog cell, and why it is not one link any more

A cell in the catalog's first band used to be a single `<a>` wrapping everything in it — the cleanest
possible version of "the whole card is a link". **It is a `<div>` now**, because the cell holds three
destinations: the mod's own documentation, its repository, and its CurseForge page.

**An anchor cannot contain an anchor.** That is not a rule a browser enforces with an error — it closes the
outer one at the inner one, and everything after the nested link silently stops being part of the card. So
the choice is between three links and one target, and the arrangement taken keeps all four:

- **`github ↗ · docs ↗ · curseforge ↗`** in the cell's footer row, beside the status — the row that used to
  carry `docs ↗` alone;
- **the docs link stretched over the whole cell** by `.cell-link::after`, an absolutely positioned box
  covering the cell's padding box, so every pixel that went to the docs page before still does.

Where the three would overlap the outer two win one small area each, because they are raised above the
overlay by a single `z-index`. Everywhere else in the cell belongs to the docs.

**Three things have to hold for that, and each fails silently on its own:**

| What | If it is wrong |
|---|---|
| `.grid-cell` is `position: relative` | The overlay resolves against the nearest positioned ancestor instead — the page — so every cell becomes a link to its docs from anywhere in the document |
| No hover rule is qualified by the element | They were all `a.grid-cell`, back when every cell with a destination was an anchor. Some of them are `<div>`s now, so `a.grid-cell` matches nothing on that band and the selection brackets never appear. CSS does not report a selector that matches nothing |
| `.pub-cell:not(a)` becomes `:not(.grid-cell)` | `:not(a)` meant "a cell with no destination". It is now *also* true of the two cells that do lead somewhere, so their names go grey while every other rule keeps working — the opposite of the intent |

None of the three produces an error, a warning, or a page that looks obviously broken, which is the whole
argument for asserting them rather than looking at one. `check.mjs` asserts all three, and the three links.

**What it costs, stated rather than discovered:** text inside the cell can no longer be dragged to select
it, because a transparent box is over it. Inside an `<a>` it could. That is the trade the stretched-link
pattern always makes; the alternative is a 40px target for the commonest action on the page, and the cost
is invisible unless somebody tries to copy a summary.

**All three links are derived rather than written.** The repository comes from the manifest's `repo`, the
CurseForge page from its `curseforge` slug, and the docs link from what actually synced. A mod with none of
the three is a plain `.pub-cell` that is never selected on hover — the same rule as before, now applied to
a different element.

The three links are also **named per mod**, not left as bare `github`, `docs` and `curseforge`. They were
`<span>`s inside one anchor, where the cell's own text was the accessible name and these words were only a
signpost for the eye. As links of their own they need subjects: one identical `github` link per cell down
a page is the same defect as a bare "read more". Each accessible name contains its visible text, which is
what label-in-name asks for.

---

## The band at the foot of every page: the host, and the tip jar beside it

**Two cells in one row.** Shockbyte — one partner arrangement (their partner program, set up July 2026:
an affiliate link, `https://shockbyte.com/partner/stellar`, with a recurring commission), with the code
`STELLAR25` for 25% off — takes the left two parts, and Ko-fi takes the third: where the mods' own running costs are tipped into.
Both live in `manifest.json` like every other fact about the site, and `components/sponsor.tsx` renders
them.

**The ratio is measured, and so is the width at which the two cells stop being a row.** The host's cell
needs about 680px before `25% off with code STELLAR25 · Affiliate link` breaks onto a second line — it
does at 1001px and does not at 1024 — and the tip jar's needs about 330 for a wordmark, a tagline and a
handle. Two to one is the first split that serves both at the shell's 1200px — at 50/50 the host's offer
line wraps at a 1200px viewport and the row reads lopsided — and below **1024px** they stack. That number
is the first round one at or above the measured floor, and the safe side of it deliberately: a two-up
that only *just* fits is one font-rendering difference from wrapping, and the wrap is what looks broken.
Stacked, each cell has the full width back and reads exactly as the band did before it had a second cell,
so the narrow arrangement is the old one rather than a squeezed new one.

**The first number here was 1000, and it moved because the measurement did rather than the design.** It
was measured against a mock whose second cell had a 150px mark and a sans-serif handle; the real cell has
a 124px mark and a monospace handle at 11.5px, and the host's cell — which is the binding one either way —
wraps its offer line at 1001px in the built page. A breakpoint copied from a mock is a number nobody
measured; the one in `global.css` was read off the artifact.

**Each mark's size lives in the manifest with the mark** — the host's 129x28, the tip jar's 124x34, both
the ratio of their own viewBox. `BrandMark` reads `logoHeight` as the height it draws at,
so the box is stated once per mark instead of a prop at every call site.

**`flex` rather than `grid`, and that is what removes the need for a modifier class.** The manifest may
hold the host, or the tip jar, or both; `flex-grow` fills whatever it is given, so one object present
means one full-width cell — the band exactly as it was — with nothing to remember when the other object
is deleted. The row draws its own top hairline and each cell after the first draws the line on its own
left, which is the rule the grids already follow: an edge is drawn once, by the element that owns it.

**The two cells are separate landmarks, and that is the part that cannot be got wrong.** The host's is
`aria-label="Sponsored: …"` and Ko-fi's is `aria-label="Support: …"`. One `Sponsored` region holding an
unpaid tip jar would be the same misattribution as the `SPONSORED` label that once sat above the colophon
and made the studio look like part of the sponsorship — a reader can now skip the paid row and not the
other, or the other and not the paid one.

**Ko-fi is not a sponsorship, and three of the host's declarations would therefore be false on it.**
`rel="sponsored"` would be a claim to the one crawler that reads it, for a link nobody paid for; an
`Affiliate link` note would describe an arrangement that does not exist; and the host's landmark would
file it under one. So the second cell carries none of them — `rel="noreferrer noopener"`, its own
landmark, and no disclosure note — and `check.mjs` asserts all three negatives **on that cell's own
markup**, because the host's cell is supposed to carry all three and a page-wide search would pass
whatever the second one said.

**It has no chip, and that is the wording decision rather than an omission.** The host's cell carries
`Hosting partner` because a chip names a *relationship* and that one has a name worth stating. Ko-fi's
relationship is that there is none: it is a tip jar, so the tagline says what the link is in words —
`Support the work`, with the handle under it — and a chip would have to invent a status to sit in. The
tagline is one edit in the manifest.

**The handle is derived from `url`, never typed beside it**, so the words and the destination cannot
disagree — the rule the colophon's domain already follows. It sits under the tagline rather than at the
right-hand edge where the host's domain goes, because at one part of the row there is no width for both a
tagline and a CTA beside a wordmark; it is mono and faint, because a URL is an identifier rather than
than a sentence.

**It says it is a paid link, and that is the only thing here that is not negotiable — but *where* it says
so turned out to matter, and that is worth recording.** There used to be an uppercase `SPONSORED` label in
the band's own head, in the same place a section's label conventionally goes. The placement was still
wrong: the band head sits directly above the colophon's `ENGINEERED & MAINTAINED BY` strip, and two small
uppercase labels stacked at the foot of a page read as **one heading over both rows**. The studio's name
ended up looking like part of the sponsorship. A disclosure that misattributes itself is not much of a
disclosure.

So it moved into the row it describes — `Affiliate link`, beside the offer and the code, at the same size
and in the same faint mono as the band's other small print. It reads as a footnote to *this offer* rather
than as a heading, and the claim sits one glance from the thing it is about instead of two.

**Nothing about the declaration was dropped to achieve that**, which is the part to check if this is ever
revisited: the link still carries `rel="sponsored noreferrer noopener"`, the value search engines expect
for a paid link, and the section still carries `aria-label="Sponsored: <host>"` — so a screen reader gets
a name for the region and a crawler gets the relationship, neither of which depends on the layout that
caused the misreading. `check.mjs` asserts all three: the note is in the row, no `>Sponsored<` element
text is left above it, and the landmark still names itself.

**Why its own band rather than a line in the footer — and it is no longer the last row on every page.** It
was given its own band because the footer was the site's colophon: the domain, the licence, where else the
work lives. A paid arrangement inside that list would be posing as one of those, which is exactly what the
disclosure exists to prevent. As a band it reads as one more hairline-separated row, and the colophon
follows it — so the site's last word is its own voice rather than a paid one.

**The band is one row now, and it used to be two.** A head strip carried the host's name and its
`Hosting partner` chip above the link. It went for two reasons: it cost a full band of height to write the host's name a
second time, when the mark's own wordmark at the left of the row already says it; and the chip belongs
beside the thing it qualifies rather than above it. The chip is now in the row, next to the tagline, and
the band is about half its former height.

`check.mjs` asserts the head strip is **absent** — the one assertion here that exists to stop something
coming back rather than to prove something works. Reinstating a second bar is precisely the change a later
edit would make without noticing that a head strip above the colophon was what caused the disclosure
misreading in the first place.

**The footer is gone, and the band stayed a band anyway.** It read `ellipog.dev` (with a green liveness
dot) in one cell and then the two platform links and `Docs` in another — and every one of those was
already somewhere better: the masthead's own nav carries the same links on every page, the catalog's
"Elsewhere" band carries the two platforms with a handle each, and the domain is the address the reader is
already at. A row that repeats a row is furniture. The band is unchanged by that, and the arrangement it
was built for is now stronger rather than weaker: the thing it must not do is sit in a list of the site's
own facts, and there is no longer a list for it to sit in.

**One consequence, stated rather than discovered later:** below 700px the masthead hides `.nav-secondary`,
so the two platform links lived in that footer on a phone. They are now in the catalog's "Elsewhere" band,
which is on the home page and not on a docs page — a docs page at that width carries its own per-mod
`Source` and `Issues` row instead, which is the more relevant pair.

**The band used to be the last thing on the page, and it no longer is.** The colophon below it — who
engineers and maintains the site — was added afterwards, and that is an improvement rather than a complication: the page
now ends in the site's own voice instead of on a paid row, and the band is no more part of that signature
than it was part of the footer. `check.mjs` asserts the band sits *above* the colophon, which is the
relationship that matters, rather than that it is last — so adding a row below the colophon later does not
fail the build.

**The mark is inlined, and monochrome.**

`BrandMark` renders it inline rather than as an `<img>`, for the same reason the mod icons are: the glyph
takes its ink from `currentColor` and its knockouts from `var(--icon-ground)`, and an SVG in an `<img>` is
a separate document that **cannot see the page's CSS**. The ink would fall back to black — and it would
look correct in light mode, which is exactly why it is not something to judge by eye.

**A monochrome host mark is allowed only because the host's own kit has one.** Shockbyte's branding kit
(linked from https://shockbyte.com/branding, a Drive folder of SVG and PNG exports) ships the wordmark
flat in dark (`NEW-Shockbyte-Logo+Wordmark-Dark (flat).svg`) and in white, so drawing it in the page's ink
is their variant rather than a recolour. The previous host's brand rules forbade one, and from October to
November 2026 the cell showed full-colour artwork as an `<img>` on a paper plate instead. If a future host
forbids it again, that is the arrangement to go back to (`git log -S sponsor-plate`).

**That replaced two files and four rules.** There was a `-light.svg` and a `-dark.svg` — the same artwork
recoloured — plus `[data-theme='dark']` and `:hover` selectors switching between two `<img>` elements.
Four states, written longhand, because the theme is a `data-theme` attribute rather than
`prefers-color-scheme` and a `<picture media="...">` cannot see it. Once the mark takes its colour from the
page there is one file and nothing to switch.

**Three things in the source needed handling that the mod icons did not:**

| In the source | Why it matters |
|---|---|
| A `<style>` block with `.st0` / `.st1` | An inline SVG's styles are **document-scoped**. Inlining it with the block intact leaks `.st0 { fill: #1D1E21 }` into the whole page |
| A leftover `<linearGradient>` and one zero-area path painted with it | The flat file kept the colour file's bolt gradient. Its four stop colours would survive as hex, and the path would keep a class nothing defines. `dropGradients` removes both |
| `id="SHOCKBYTE"`, `id="bolt"` | Illustrator layer names, which become page-wide ids once inlined. `stripIds` removes them |

The shared transform (`scripts/lib/monochrome.mjs`) clusters colours within a luminance distance before
ranking, so near-identical blacks share the darkest rank. The threshold is **0.02** — small enough that
Armature's genuine facet tones (`#0f172a` and `#334155`, 0.043 apart) stay distinguishable. Both callers
state it; neither relies on the default.

**`width` and `height` come from the manifest**, and they matter more than they look: the SVG declares a
`viewBox` of `1019.2 × 222` and no dimensions of its own, so without the attributes the box is nothing
until it parses and the band and everything below it shifts. The numbers live in the manifest
because they come from the file rather than from a design decision, and `BrandMark` derives the width from
them rather than from its own `height` prop.

**No `alt` is needed** — the `<svg>` is `aria-hidden`, and the host is named in text twice over regardless:
the CTA carries its domain, and the section's own `aria-label` names it. It used to be `alt=""` on two
`<img>`s for the same reason.

### The trust mark, and why it does not say "verified"

A small chip sits beside the host's tagline: a tick and one word, hairline-bordered, 9px — smaller than
anything else on the page, and deliberately the quietest thing in the band. The same construction as
`.maturity` and `.since`, so it reads as one of the site's own chips rather than a badge imported from
elsewhere.

**The wording is `Hosting partner`, and it was `Partner` alone until it was read beside the tagline it
qualifies.** `Minecraft server hosting` next to `PARTNER` says what the host does and that there is some
arrangement — but not what the arrangement is *about*. Partner of what? The chip's job is to name the
relationship, and one word could not: the tagline names the host's business, so the chip has to name the
other half. `Hosting partner` carries both.

**Two alternatives were rejected, and both are worth keeping on the record.**

`Infrastructure` names a category this arrangement is not. Shockbyte is somewhere a server can be run,
which is neither what the chip is doing in that row nor a claim the arrangement supports — and a label
that makes the arrangement sound *larger* than it is is the same fault as one that makes it sound better
than it is.

`Verified` / `Verified partner` is the one to keep out entirely. Shockbyte run a
[partnership program](https://partners.shockbyte.com/) whose partners get a custom affiliate link and a
discount code, which is what `shockbyte.com/partner/stellar` and `STELLAR25` are. **None of their material
uses the word _verified_**, and `Official Partner` on their site means the games they are an official host
for, which this is not either. Putting it on the site would
assert a status the host does not confer, and a trust mark that overstates is worse than no mark at all:
it is the one kind of claim a reader is entitled to take literally.

This is the same instinct as `rel="sponsored"` and the "Affiliate link" note. The arrangement is real, so
saying so costs nothing and inventing more than the arrangement supports is the thing to avoid.

**The label lives in `manifest.json`** under `sponsor.badge`, so the wording is one edit and the page
cannot drift from the data. `check.mjs` asserts five things about it: that it renders, that what renders
matches the manifest, that it contains no "verified" — so the choice is recorded rather than merely made
once — that the head strip it used to sit in is gone, and that the row's hover leaves its ground alone.

**It sits inside the link now, and it used to be asserted out of it.** The old rule was that a badge inside
an `<a>` is one the reader can click, which would make a decoration behave like a destination. That was
true of a *head strip* — a place the reader was not already clicking. With the strip gone, the chip is part
of the row that is itself one link to the host, so it adds no click target and no second destination: every
pixel of that row already navigates there. The assertion was replaced rather than deleted, and by the one
that makes the placement deliberate — that the head strip is absent — because what changed is the old
rule's premise, not its spirit.

**It needs no hover state, and that is asserted rather than assumed.** The row used to invert on hover,
and the chip had to follow it or turn faint-on-ink: invisible, and easy to miss because the resting state
was correct. The hover is now the site's selection: corner brackets drawn over the row, with the ground
left alone. So `check.mjs` asserts the brackets appear and that `.sponsor-link:hover` sets no background.
A background coming back would bring the old failure back with it.

**It is a `<section aria-label="Sponsored: <host>">`**, not a `<div>`, so it appears in a screen reader's landmark
list and can be skipped deliberately — which a plain div would not allow.

**Which files are the brands':** the host's are three files from Shockbyte's branding kit, committed
verbatim, both flat and one colour — `design/brand-source/shockbyte.svg` (black: the site's glyph is
generated from it, and the banners use it on light grounds) and `shockbyte-on-dark.svg` (white, for the
banners on dark grounds). The kit's blue gradient versions are deliberately not used: the brand here is
black and white. The tip jar's is
`design/brand-source/kofi.svg` (Ko-fi's own wordmark, committed verbatim from their brand asset pack); the
generated glyphs are `apps/docs/public/brand/shockbyte.svg` and `.../kofi.svg`. Regenerate both with
`bun run brand`, which is a table of marks rather than a script per logo — the transform is shared and
only the quirks differ.

**The tip jar's file has three quirks, and the third one is a dark-mode bug that no eye would catch on a
light page.** `scripts/lib/monochrome.mjs` and the header of `scripts/brand.mjs` carry the detail; the
short version is that its capsule and letterforms are the *named* colour `white` (which this design calls
the ground, so left named it survives as literal paper and renders as a white slab on a dark page), that
its `<defs>`, `<mask>` and `<clipPath>` are full-bleed no-ops whose references dangle once `<defs>` is
dropped, and that its orange cup is a **tone** rather than a ground — declared as ground, the heart
knocked out of it would disappear. `check.mjs` asserts the first two are gone from the generated file,
because both are invisible in the theme they were drawn in.

---

## The mod marks

Every listed mod has an icon, and **a mod with none renders a dashed placeholder** rather than nothing.
That is handled rather than hidden, and it is the one path left over from when an unlisted mod was drawn
here: the sources for marks belonging to mods that are not certain to exist live in `design/planned/icons/`
and are never generated or deployed — see *Planned mods are not published*.

**Where they come from.** The design sources are committed at `design/icons-source/<mod>.png` — the
**no-background** export of the mod's own icon, 48 pixels square, one flat ink on transparency, and the same
artwork each mod ships as its loader icon. Committing them matters: a mark whose input lives in somebody's
pictures folder is not reproducible, it is a one-way door, and the day an icon needs changing there would be
nothing to change it from.

**`bun run icons` no longer transforms anything, and what is left of it is the part that is invisible when it
is wrong.** The old pipeline read a 256-viewBox SVG carrying a white plate, a brand colour and its tints, and
rewrote the lot into `currentColor` at ranked opacities plus `var(--icon-ground)` knockouts — which was
necessary, because an SVG only takes the page's colour where every shape is told to. A flat silhouette needs
none of that: the file says where the shape is and the page says what colour it is. So the script **reads**
each source (`lib/png-ink.mjs`) and refuses a plate, a light ink, an empty file, or a footprint the CSS's one
scale factor cannot serve.

**The mask is what replaced the tokens.** `.mod-icon` sets `background-color: currentColor` and
`mask-image: var(--icon)`, so the shape comes from the PNG's alpha channel and the ink from the text the mark
sits beside. `--icon-ground` is gone with the knockouts it coloured: a flat silhouette has no interior to show
the backdrop through, so there is nothing to re-declare when the theme changes. The mark is always the colour
of the text beside it. One file, both themes, no switching.

**A mask rather than an `<img>`, and this is the load-bearing part.** An `<img>` draws the file's own black
ink, and on the dark theme's ground that is a mark the same colour as the page behind it: invisible rather
than merely wrong, and correct in light mode, which is exactly why it needs an assertion rather than an eye.

**The mask is scaled to 130%, and that is the marks' geometry rather than taste.** They are exported in the
middle 60–63% of their square, so drawn at 100% each would sit in half its box; 130% lands the ink at about
two thirds of the box's width, which is where the vector glyphs these replaced sat. Both `check.mjs` and
`scripts/icons.mjs` refuse a source whose footprint has left the range that number assumes, because a mark
rendering at a different size from its neighbours is a change nobody sees.

**The placeholder is a slot**, the same size as the real marks, and it stays in `ModIcon` for the mod that
is listed before its mark exists. A row with nothing shifts left and reads as a mod that is somehow
different from its neighbours; a slot reads as one waiting to be filled. The same instinct as a Modrinth
link that is typed but not yet live: show the gap, do not hide it. `check.mjs` counts the placeholders
against the manifest, so it reads 0 today and stops being silent the day it is not. It also asserts that the
slot is not *filled* — it carries `.mod-icon` for the box, so without its own `background-color: transparent`
it would inherit the mark's ink and become a solid square, which is the one thing a slot must not look like.

**Two files that must not drift:** `design/icons-source/` and `apps/docs/public/icons/`. `check.mjs` asserts
that every served icon has a committed source, that each one has no ground and a dark ink and a mark in it,
that the footprints agree, that the ink reaches the page as a mask rather than as an `<img>`, and that the
empty slot is not filled with ink.

---

## The site's own mark, and the jobs it still does

The pair in `apps/docs/public/site/` — `mark-on-light.png` and `mark-on-dark.png` — is the studio's mark:
two PNGs, one per ground, hand-supplied and copied here from the studio's own repository, which this build
has no route into. **Two callers on the site draw it**: the tab icon, which names a 64px export of both
files (`tab-on-*.png`, from `bun run tab-icon`) with a `media` query each, and the OG card, which is always
drawn on a light ground and so reads the light one. **When the pair is re-copied, re-run
`bun run tab-icon`**, which writes the export to both sites. The
masthead used to draw the pair beside the wordmark; that slot carries the author's portrait now, and the
colophon signs the studio with the studio's other pair. Both have their own sections below.

| File here | Ink | Luminance | Is the mark for |
|---|---|---|---|
| `apps/docs/public/site/mark-on-light.png` | `#000000` | 0.0000 | a **light** ground |
| `apps/docs/public/site/mark-on-dark.png` | `#ffffff` | 1.0000 | a **dark** ground |

**The names describe the ground, and a swap is invisible.** Dark ink on the dark ground is a mark the same
colour as the page behind it, so it reads as *absent* rather than as wrong, and the natural response is to
add a fallback for a mark that is already there. That is why `check.mjs` decodes both files and asserts
which ink each one is drawn in.

### Why two files, when every other mark is one

**Because both of this mark's callers need pixels, and neither of them can apply CSS.** Every other mark on
the site is drawn by the page — the mod marks as a **mask**, so the file supplies the shape and
`currentColor` supplies the ink, and the sponsor's mark as an inlined vector. A *mask* is what lets one
raster work on either ground, and it is available to anything the browser renders as an element. It is not
available to a `<link rel="icon">`, which has no stylesheet, or to the OG card, which is an image a crawler
fetches rather than a page anything styles. Those two are the whole of this mark's job, so the pair stays:
two files, one per ground, named for the ground they are for.

**The distinction worth keeping is *a raster as a picture* against *a raster as a shape*.** Drawn as a
picture, a PNG has its colour in its pixels and no CSS reaches into them — which is why the tab needs one
file per theme and why the mod marks would be invisible on the dark ground as `<img>`s. Drawn as a mask, the
same PNG carries only its outline and the page fills it, which is why the mod marks are one file each. The
format was never the obstacle; the caller was.

**A favicon cannot read `[data-theme]`, so the pair is also the tab's only possible switch.** `layout.tsx`
names both files under `icons.icon`, each with a `media` query, resolved before first paint from the same
OS preference the theme toggle falls back to — a `<link>` has no styles and cannot be told which file to
fetch. That it does not follow the toggle is a small permanent inconsistency, stated in the tab section
below rather than left to be found as a bug.

**Neither file has a plate, and neither was given one by a transform.** They are exported on a transparent
ground — all four corners fully transparent, which `check.mjs` asserts rather than assumes. That is worth
noting because it is the one thing the *other* SVGs here need handling for: the host's logo and every one of
the mod marks are drawn on a full-bleed tile, and there is a transform whose job is to strip exactly that. A
file re-exported with its background baked in puts a rectangle of a second paper colour behind the glyph,
which reads as the page behind being slightly the wrong colour rather than as a mistake.

### The masthead slot: what it has carried, and what it carries now

Its first occupant was a build-time download of the account's profile picture — the Modrinth avatar — and a
mark pair took the slot after that. The three things wrong with the download are worth keeping, because
each was a real defect and each shaped what replaced it:

| What was wrong | Why it mattered |
|---|---|
| A photograph of a person, standing in for a site | It is not the site's identity. The studio's marks are. |
| No dark variant | It was the only mark on the page that did not adapt, because a photograph cannot. |
| It could *go missing* | A failed fetch produced a **different masthead**, silently, on that build only. Every other mark here is a committed file that cannot fail to download. |

The slot carries the author's portrait now — the drawing that is the profile picture on every platform, on
the argument that it is what the name looks like. On each of the three counts above it is a different
arrangement rather than the old one, and that is the point:

- **It stands beside the name, not in for the site.** The marks still do the site's jobs — the tab, the
  link card, the studio's signature in the colophon — and the portrait appears nowhere else.
- **It needs no dark variant, because its variant is transparency.** The colours are the drawing, so no
  file swap can help it on the other ground; the background was cut away instead, and the one file reads on
  either paper. Both halves of that are asserted: the export's four corners are transparent, and no
  `[data-theme]` rule reaches for it.
- **It is committed under `public/site/`**, exported by `bun run portrait`, so it cannot fail to download.

**One property of the artwork, stated rather than discovered:** the drawing is pale — a white plugsuit on
the white it was supplied on — so the lower half of the figure sits soft on the light ground. It is legible,
and it is the drawing the author chose; the alternative was a plate, and no mark on this site has one.

### The portrait's chain: the matte, the export, the guards

`apps/docs/public/site/portrait.png` is exported by `scripts/portrait.mjs` (`bun run portrait`) from
`design/portrait-source/rei-ayanami-cutout.png` — the artwork with its background removed, committed as the
source. The matte was made once, by hand, with `rembg`'s `isnet-anime` model; the command is recorded in the
script's header, and the supplied JPEG stays wherever it came from. That is the same shape as every source
chain here: one hand-supplied step at the top, everything below it reproducible.

The export is an 84px square — three times the 28px box, the densest screen there is; it was 168px and
~40KB, and is ~12KB now — with the drawing trimmed to its ink, fitted to
**95% of the canvas** and centred. The mark's 78% was cut to the weight of the wordmark; an avatar fills its
slot, and this is one. `check.mjs` asserts the squareness, the transparent corners, the footprint, that the
source is committed, and that the build copied the export through unchanged.

### The tab icon is the same pair, and it got lighter

`layout.tsx` names both files under `icons.icon`, each with a `media` query — `(prefers-color-scheme: light)`
for the dark-ink file, `(prefers-color-scheme: dark)` for the light-ink one. **A favicon cannot read the
`data-theme` attribute the page paints with**, so a media query is the only lever a `<link>` has. It is
resolved before first paint, from the same OS preference the theme toggle falls back to.

**It does not follow the toggle.** A reader who has overridden their OS preference gets a tab matching their
OS and a page matching the toggle, and the two disagree. There is no fix — a `<link>` cannot be styled — so
it is a small permanent inconsistency, stated here rather than left to be found as a bug.

**The light-ground file is listed last, deliberately.** A consumer that ignores `media` — anything before
Safari 15, and some crawlers — takes the last icon it can use, so the dark-ink file becomes the accidental
default. The failure mode is a mark on the wrong ground rather than no mark at all, which is the one to
prefer.

**The files the tab names are a 64px export of the pair**, `tab-on-light.png` and `tab-on-dark.png`, written
by `scripts/tab-icon.mjs` to both sites' `public/site/`. The pair is 879px and ~72KB a file, and every first
visit fetched one to draw 16 or 32 pixels; the export is ~2KB. It is a resize of the same drawing, not a
second one, so there is still one mark to keep in step. The iOS home-screen icon and the OG card still draw
the 879px files.

**What that replaced, measured.** The file it replaced was `public/favicon.svg`: the *same drawing* — an eye
over an A-frame — hand-built as an ellipse and two legs, with 2.4px strokes on a 64px viewBox and a
`#f3f1ec` plate behind them. The mark it was replaced *with* carried a median stroke of 21px on 879px —
**3.75% against 2.39%**, so at a 16px tab the line went from 0.6px to 0.38px — **about 1.6× finer, and
sub-pixel** — with mean ink coverage of 6.7% either way. Since 2026-10-01 the drawing itself is the
stellar mark (mean ink coverage 9.0% of the box), and the trade is the same one, made again on purpose.

So on a 1x display the tab reads as a light grey glyph rather than a solid tile. At 32px — a 2x display,
which is most of them — the drawing resolves cleanly. The shape was checked by rendering the alpha channel
to ASCII at both sizes rather than by eye, because no screenshot in this session can produce a 16px favicon
to look at. **The trade was one drawing for the tab and the masthead instead of two, at the cost of a
thinner line in the tab** — the masthead has since moved to the portrait, and the tab keeps the drawing.
The plate is no loss: every other mark on this site is drawn on whatever it stands on, so a plated favicon
was the one that did not match.

### What is guarded, and what is not

**The copies' source is the one thing without an assertion.** The pair is copied by hand from the studio's
repository — a checkout this build has no route into — so there is nothing to regenerate them from and
nothing to diff them against. (The stellar sources in `design/brand-source/` belong to a *different* mark,
the Stellar modpack's, exported by `scripts/mark.mjs` to `public/brand/` and not drawn on the site yet, so
they are not this pair's guard.)

What `check.mjs` proves is everything short of that:

- both files are committed, and the build copied each through **unchanged** — the only thing standing
  between "the two repositories agree" and "they agreed the day this was written"
- the tab names both files of the 64px export with a `media` query each, in the order that leaves the
  visible one as the fallback for a consumer that ignores `media` — and no CSS rule fetches the pair any
  more, which is the assertion that keeps the masthead from drifting back into a rule for it
- the export itself: 64px square, no plate, the right ink per ground, the same box in both, shipped
  unchanged, and the migrator's copy the same bytes
- nothing is left at `/favicon.svg`, which a browser asks for by itself — a leftover there would win the
  tab in some browsers and lose it in others, depending on the reader
- the geometry: both marks are one size, draw the same shape in the same place, and neither carries a plate
- **which ink each mark is drawn in**, which is the swap described above

**`scripts/lib/png-ink.mjs` is what makes the last two possible** — ~170 lines that decode a PNG's header
and scanlines to report its size, its ink colour and its corners. It is the only thing in this repository
that parses an image rather than an SVG, and for this pair it is a **reader, not a transform**: nothing here
rewrites the art, because the files are used exactly as the studio exports them. That is deliberate — it is
what keeps the copies diffable against that repository by eye, and it is why the 90px inset is *not* cropped
away despite making the box sizing arithmetic unavoidable. A crop would buy a tidier number at the price of
a file that is no longer the studio's. (The portrait is read by the same reader for the same class of
invisible properties — its corners and its footprint — but it *is* a derived export; `scripts/portrait.mjs`
is its transform, and the source it reads is committed.)

It is also why no hash of the files is recorded. A SHA would catch the swap in two lines, but it would
fail on a harmless re-encode and would say *changed* rather than *what* changed. The assertions are about
the drawing, which is the same choice the rest of `check.mjs` makes: it asserts "the glyph is monochrome",
never "the glyph is these bytes".

---

## The tab title

`ellipog.dev | <page>` everywhere — the site first, because a reader with a dozen tabs open is looking
for the *site* before the page, and a tab truncated at twenty characters still says which site it is.

**The home page is `ellipog.dev | Minecraft mods for Fabric and NeoForge`, not the bare domain.** It was
`ellipog.dev` alone, which gave the page with the most links pointing at it one brand word for a search
engine to match. The tagline is `SITE.tagline` in `lib/metadata.ts`, and the home page writes the title
out as `title.absolute`: a layout's `title.template` applies to the segments *below* it, and `app/page.tsx`
is in the root layout's own segment, so a plain `title` there ships without the `ellipog.dev | ` prefix.
That is not a guess — it is what the first build of this change produced.

**An older game version's pages carry their version**: `Tenet — Quests (1.21.1)`. Two manuals share most
of their page names by design, and before this every page of the 1.21.1 manual had exactly the title of its
latest-version twin — twenty-five pairs. `headTitleOf` in the docs route adds it, from `versionLabelOf` in
`lib/docs.ts`, the same helper that qualifies the description. Inline-code backticks in a source document's
title are dropped from the head (`plainTitle`), and the page's own heading renders them as `<code>`.

**A front page's title says what game it is for**: `Documentation for Minecraft mods` on `/docs/`,
`Tenet documentation for Minecraft` on a section's front page, `Tenet documentation for Minecraft 1.21.1`
on an older manual's. `Tenet` is also a film, and the front pages are where a search for a mod's name
lands. Only the head carries the phrase; the heading on the page is still `Tenet documentation`.

**The template was dead code until this was wired up, and that is the part worth remembering.** The root
layout has carried a `title.template` from the start — `ellipog.dev | %s`, built from `SITE.title` since
the metadata work below — and **no page ever set a title** —
no `metadata.title` export and no `generateMetadata` anywhere in the app. So `%s` was never substituted and
every page rendered the bare default: the home page, the docs index, both mods' pages, the glossary, and the
404.

**A dead template is invisible from the built HTML**, because the default it falls back to is a plausible
title for every page at once. Nothing about `out/index.html` or `out/docs/tenet/index.html` looked wrong.
So `check.mjs` asserts the thing that was actually false — **that a docs page's title differs from the home
page's** — rather than only that the home page says `ellipog.dev`, which was true before and after.

`app/docs/[[...slug]]/page.tsx` is now the one place that supplies the `%s` the layout wraps.

**A sub-page is qualified with its mod; a section front page is not.** `Design preview` on its own is a tab
that could belong to any site, so it becomes `Tenet — Design preview`. `Tenet documentation` already
names Tenet, so prefixing it would give `Tenet — Tenet documentation`.

The test is whether the title **already contains** the mod's name, rather than whether the page is a
section index. So a section front page retitled `Overview` picks up its mod automatically instead of
quietly losing it — the same trap `sectionOf` and `tocOf` each document once already in this app, where a
rule that holds for today's five files stops holding the first time one is renamed.

`—` rather than a second `|`, because the pipe already marks the boundary between the site and the page, so
a repeat would read as another peer of the site's name rather than as a qualifier of the page's.

**The masthead wordmark is still `ellipog`, and that is deliberate** — it sits directly above the page's
own subject matter in a space where the `.dev` is redundant, and the title is the one place the domain
needs to be spelled out. Change one and think about the other.

**One consequence of the 404, noted rather than fixed:** Next's own not-found injects a `<title>` of its own
alongside the metadata outlet's, so `out/404.html` ships **two** `<title>` elements. Browsers use the first,
which is the site's, so the tab reads correctly. Fixing it means replacing the not-found page, which is a
bigger change than a title is worth.

---

## The head beyond the title

Four things share one job — telling a machine what this site is — and all of them read their facts from
`apps/docs/lib/metadata.ts`, which reads the domain from `manifest.json`. That is the point rather than
a detail: the canonical links, `robots.txt`, `sitemap.xml` and the share card each need the answer to
"where does this site live", and four independently typed answers is four chances to be the one that
did not move.

### Canonical, and the trailing slash

Every page emits `<link rel="canonical">` for its own URL, built by `absoluteUrl()` — which appends the
trailing slash that `trailingSlash: true` gives the export. `/docs/tenet` and `/docs/tenet/` are two
URLs to a static host, and the canonical is what says which one is the page.

**Every internal link has to agree with it, and for a while almost none did.** Vercel answered both
spellings with the same file and a `200` (checked with `curl` against the live site), so a slashless link
was a link to a second URL rather than a redirect. `page.url` from Fumadocs has no trailing slash, and the
rail, the contents list and the previous/next row all rendered it as it came — about 2,500 links across the
site, forty on every page, pointing at the spelling the canonical says is *not* the page. They all go
through `canonicalPath()` now (in `lib/metadata.ts`, the function `absoluteUrl` uses too), and `check.mjs`
fails on any `/docs` link without its slash. `page.url` itself is untouched, because a dozen comparisons
across `lib/docs.ts` and the components are written against its slashless form.

**The host redirects the slashless form now, too.** `trailingSlash` in `hosting/ellipog.dev.json` makes
`/docs/tenet` a 308 to `/docs/tenet/` (see *Hosting*). On Vercel this was never done site-wide, because
Vercel's own setting would have redirected `/api/stats` as well. Deciding by the folder on disk leaves the
function alone. The redirect tidies up after links from other sites, and the links here still have to be
right on their own: a slashless one costs a 308 on every click, so `check.mjs` also asserts that every
internal link is served as written.

### Two manuals, and which page is canonical

An older game version's manual (`/docs/tenet/1.21.1/…`) is mostly the latest manual again. **A page that is
a word-for-word copy of its latest twin names the twin as its canonical and leaves the sitemap**;
`canonicalSlugsOf` in `lib/docs.ts` decides, by comparing the two generated files, frontmatter included,
with each link's version segment set aside. Fourteen pages are copies today. Each still has its own title
and description, because a reader can be on it.

**Identical, not similar, and that is deliberate.** By a word-run similarity score almost every pair looks
like a copy (0.97 and up), but the pairs that are not identical differ in what a player needs: 1.21.1
documents EMI support and an FTB Teams source that the latest build does not have. A threshold would point
those pages at a manual that is wrong for the game the reader is running. So the rule is equality, and
`check.mjs` restates it independently. It also asserts that the sitemap is exactly the built pages that are
their own canonical, and that an older manual still keeps some pages of its own, so a broken comparison
cannot quietly consolidate everything.

### `robots.txt` and `sitemap.xml`

Both are generated at build time, both carry `dynamic = 'force-static'` because the export has no server
to run them. `robots.txt` allows everything and names the sitemap: there is nothing here that is not
meant to be found, and the one page a crawler should skip — the 404 — already says `noindex` of its own.

The sitemap is derived from `source.getPages()`, the same loader the docs route builds from, so it
cannot list a page that was not built or miss one that was. It lists **canonical pages only**: an older
manual's page that is a copy of the latest names the latest as its canonical (below), and is left out.
`check.mjs` walks `out/` and asserts the sitemap equals the built pages that are their own canonical,
which is what makes that a property rather than an intention.

**No `lastModified`, no `priority`, no `changeFrequency`.** The build knows the day it ran and nothing
finer, and stamping every page with it would tell a crawler that all six pages changed this morning,
every morning. The other two fields are ignored by the engines that read the file.

### The share card

`/og.png` is a route (`app/og.png/route.tsx`) that renders a 1200×630 PNG with `next/og` at build time:
the site's own mark, the wordmark, `SITE.description`. It appears in link previews and nowhere on the
site — nothing about it changes how a page looks.

**Three things about it were learned the hard way, and all three are the same lesson.**

1. **A file convention was tried first and failed quietly.** `app/opengraph-image.tsx` attached the
   image to the home page only. Every page under `/docs` sets its own `openGraph` (title, url), and
   Next **replaces** `openGraph` rather than merging it — so the injected image was dropped on five of
   the six pages, every one of which still looked correct. The card is named in `social()` now, the one
   helper every page asks, and `check.mjs` asserts `og:image` on every emitted page rather than on the
   home page alone.
2. **The convention's output had no file extension** (`out/opengraph-image`), which leaves its content
   type to the host's guess. `/og.png` is served as an image because of its name.
3. **The colours are read out of `global.css` at build time**, not typed into the route — a hex here
   would be a second place a colour lives, and this site's colours live in the stylesheet's tokens. A
   missing token **throws**, because a card quietly painted `undefined` is a failure that ships.

**Its fonts are `next/og`'s own, and that is a knowing compromise.** The site uses system font stacks
deliberately — no build-time font fetch, so the build works offline — and there is no font file in the
repository to hand Satori. Committing one for the card alone would be a dependency the site's own
typography does not have.

### What the home page says it is

One `application/ld+json` block, two nodes: `WebSite`, and `Person` whose `sameAs` is the manifest's own
author links plus the GitHub profile the page already shows. Deliberately **not** a `SoftwareApplication`
per mod — a rich result for software is built from ratings or an offer, and inventing either would be
marking up claims nobody made, the same judgement the sponsor's badge makes about not saying "verified".

The two nodes carry `@id`s (`https://ellipog.dev/#website`, `/#author`) and the site names the person as
its `publisher`. Without the link the graph says two things exist and nothing about how they relate.

### Each docs page's trail

A `BreadcrumbList` per docs page, Home → Documentation → … → the page. **A path prefix with no page of its
own is skipped**: Tenet's `authoring/` folder has no front page, and its crumb used to point at the 404
`/docs/tenet/authoring/` under the bare slug `authoring`. An older manual's front page is named with its
version (`Tenet documentation (1.21.1)`) so it does not repeat the crumb before it. `check.mjs` asserts
every step is a built page and no two steps share a name.

### Descriptions

Frontmatter first; otherwise an excerpt of the opening prose (`excerptFromMarkdown`), which takes the
longest run of **whole sentences** that fits in 155 characters, provided that is at least 70. Failing that it
cuts at a word and **ends in an ellipsis**. That reverses an earlier choice to end bare: half the site's
descriptions stopped mid-clause ("…wait for the player to claim them: the"), which reads as an error, and a
search result already truncates with an ellipsis, so one here reads as what it is. A self-closing
`<GlossaryTerm term="quest" />` contributes its word. Stripped as a tag, it left "A is one file". A code
block introduced by a colon ends that sentence, so "…where it ends:" does not run on into the prose after the
block. An older manual's description **starts** `Minecraft 1.21.1: `, unless the sentence already names that
version, and the excerpt is cut short enough to leave room for the prefix. As a suffix it pushed those
descriptions to 165–175 characters, past where a result truncates, and when it did fit it sat after the
excerpt's ellipsis.

`og:locale` is `en_GB`. Open Graph spells a locale as language_territory, and the prose is British English.

### Robots

`index, follow, max-image-preview:large, max-snippet:-1` from the root layout, so a result may show the
1200×630 card large rather than as a thumbnail it cannot be read at. The 404's own `robots` replaces the
object rather than merging with it, so it stays `noindex`.

### Accessibility, the invisible half

`<main class="docs-body">`, an `aria-label` on each of the two navigation regions, an `aria-label` that
names the new tab on the masthead's two external links (the only external links with no `↗` to say so),
and a `prefers-reduced-motion` rule that neutralises the CSS transitions. **None of it changes a pixel
for a reader who has not asked for anything** — the last one only affects a reader who has set the
preference, which is what it is for.

**A skip-to-content link is deliberately absent.** It is the one accessibility feature that has to draw
itself, which puts it outside the "nothing may change how the site looks" rule this set was chosen
under. It is three lines the day that rule changes.

**`www.ellipog.dev` does not resolve, and is not supposed to.** No DNS record and no redirect should be
added: one address, one canonical. Recorded here so it is not "fixed" later.

---

## The colophon, and why it is not the footer coming back

The last row on every page: the site's mark, `ENGINEERED & MAINTAINED BY Aaen Studios`, and the domain at
the far end, all one link to `aaen.studio`. It lives in `manifest.json` under `studio` — `label`, `name` and
`url`, with the domain shown on the page **derived from the URL** so the two cannot disagree — and
`components/colophon.tsx` renders it.

**It is below the sponsor band, which is a change in the band's role rather than in the colophon's.** The
band was placed so it would not read as part of the site's own colophon, and it used to be the last thing
on the page because nothing followed it. Now the site signs off in its own voice and the band is second
from the bottom. Neither fact is weakened: the band is still its own band, and a paid row is no longer the
last word on any page. `check.mjs` asserts the band sits *above* the colophon.

**THE TEST FOR A ROW LIKE THIS IS ONE SENTENCE: does it say anything the page does not already say
somewhere else?** The footer removed from this site failed that — it repeated the masthead's own links,
which is why it read as furniture. This row passes it, and the assertion enforces the test directly rather
than by inspecting shape: **the platform domains must appear nowhere inside it.** That is the specific
thing that was wrong with the footer, and the specific thing a future edit would put back if it treated
this as a footer to fill up. The class is `.colophon` and never `.footer`, so the old name cannot quietly
return either.

**A `<footer>` element, while `.footer` stays retired.** The element is the right one — it is the page's
footer and it forms the `contentinfo` landmark, so a screen reader can jump to it — and an `aria-label`
names that landmark. What was wrong with the old row was its contents, not its semantics.

### The mark in it follows the theme, and only the theme

It renders `<span class="colophon-mark">` from the studio's `aaen` pair rather than the pair the tab names:
dark ink on the light page, light ink on the dark one, switched by the `[data-theme='dark']` rule beside its
own base rule. A raster cannot follow its ground on its own, because its ink is in the pixels, so the *file*
changes. (The masthead's portrait sidesteps this: one transparent file covers both grounds.)

**There used to be a second pair of rules, for the hover, and their absence is now asserted.** The row
once inverted on hover, so the ground under the mark flipped and the file had to flip with it: two rules,
because the inversion runs in opposite directions in each theme. The hover is now the selection brackets,
and the ground stays put. A hover rule that still swapped the file would put light ink on a light page,
which is invisible rather than merely wrong. So `check.mjs` asserts both hover rules are empty.

**A 28px box, and the number still comes from the artwork.** `aaen-mark-*.png` are 879×879 with the mark
fitted to 698×688 — 79% of the box — so the box draws the mark itself at about 22.2px: the weight the row's
14px label is cut against, and the footprint the masthead's mark had before the portrait arrived. A
`contain` fit cannot distort it, since the file is square.

**If any hover on the site ever changes a ground again**, every raster mark inside it needs the pair of
hover rules back.



Every active mod in `manifest.json` carries a `pin` — one commit SHA. `sync.mjs` reads the mod's docs
from a `.cache/<mod>` checkout of that exact commit when the repository is not present beside this one,
which is every build on a server.

**Two sources, and the local one wins.** A folder beside this one is used if it exists, so `bun run dev`
shows your working copy including uncommitted edits. `ELLIPOG_USE_PINS=1` forces the pin, which is the
only way to test the CI path on a machine that has the repositories.

**Why a pin rather than the default branch.** A deploy should describe a known state of the code. Reading
`main` at build time means two deploys of the same commit of *this* repository can produce different
sites, and a page can change because somebody else pushed — which makes a documentation bug impossible to
bisect. The pin is also what makes the whole thing reproducible: `.cache/` can be deleted at any time and
is rebuilt from the manifest.

**The cost, stated plainly: a pin is reproducible and not automatically fresh.** The site describes the
pin, not the branch, so it updates when the pin moves. That is why `bun run pins` exists, why the sync
prints which SHA it used on every run, and why a scheduled workflow opens a pull request to move them.
A pin nobody bumps is a site that quietly freezes — the failure this arrangement trades against.

```cmd
bun run pins             :: what would move, and nothing else
bun run pins --write     :: bump the pins in manifest.json
```

**Dry by default, deliberately.** It edits a committed file, and a command that rewrites your manifest as
a side effect of being curious about it is a command you learn not to run.

---

## Freshness of the numbers: a snapshot, then live

The figures come in **two layers**:

1. **The snapshot.** `scripts/stats.mjs` fetches the counts at build time and they are baked into the
   HTML. JavaScript off, a crawler, or both platforms down: the page still shows real numbers.
   `check.mjs` asserts the snapshot total is in the HTML, and that the status reads `snapshot`
   rather than `live`. A page that cannot poll has no business claiming to be live.
2. **The live reading.** `components/live-stats.tsx` polls once the page is open. **It asks
   `/api/stats` first**: the function in `api/stats.mjs`, run by the VPS's function server, which caches
   its answer for sixty seconds plus `stale-while-revalidate`, as the function's own headers ask. However
   many tabs are open, upstream sees one fetch a minute. **When that route is not there** (`next dev`, or
   a static host with no function server beside it), the route answers 404 or HTML. The page then fetches
   the platforms itself through the same `lib/platforms.mjs`, every five minutes rather than every one.
   Polling pauses while the tab is hidden.

**Why the function exists, rather than the browser alone.** Both APIs are CORS-open, so the browser
can do it, and as a fallback it does. But **cfwidget's author listing returns ids and names with no
download counts**, so every project needs its own lookup: about twenty-two requests, and around
1.5MB of project payloads. Per tab, per poll, that was measured and rejected. Behind the function it is
paid once a minute, and every tab gets the same ~1.5KB answer.

**A figure never goes backwards.** A platform that did not answer keeps its last figures, and so does a
project that failed to resolve this time. Downloads only accumulate, so a lower number means a lagging
mirror rather than news. Without this rule, one cfwidget failure would take 400,000 off the total for
a minute. cfwidget also answers with `max-age=3600`, so **the CurseForge half moves at most hourly**.
The Modrinth half moves within the minute.

**The function's cache depends on how much it got.** Both platforms answered: sixty seconds. Only one:
fifteen. Neither: `no-store` and a 502. The page then keeps the figures it has and asks again on its
next poll.

**The scheduled rebuild still exists, and now it only refreshes the snapshot.** Without it, the
first paint of a long-lived deploy would show week-old numbers until the first poll replaced them.
**A cron that calls a route cannot do this**, even with a function deployed: the snapshot is in files
that only a *build* writes. Vercel's Cron Jobs could not do it for that reason, which is why it was a
Deploy Hook there, and it is a rebuild on the VPS.

| Workflow | Cadence | What it does |
|---|---|---|
| `update-pins.yml` | Mondays 03:00 UTC | `bun run pins --write`, then opens a pull request |

The twice-daily rebuild (06:00 and 18:00 UTC) now runs on the VPS that hosts the site, not in a workflow:
it builds main as it is, so the numbers are re-fetched without a commit.

**Both workflow files were unparseable for a day, and nothing said so.** Their headers were written as
`/** ... */` blocks — natural in this repository, and **not a comment in YAML**. GitHub rejects a file it
cannot parse, so neither workflow ever registered: the crons never fired, and every push produced two
instant failed runs with no jobs in them. The tell is in the API — a workflow whose `name` comes back as
its own file path is a file whose `name:` key never parsed — and the run pages say `Invalid workflow
file`. The headers are `#` comments now, and `update-pins.yml`, the one still here, carries a note
saying why.

**GitHub disables a scheduled workflow after 60 days of repository inactivity**, and this repository is
worked in bursts. After a long quiet period, open the Actions tab and dispatch `Update pins` once by
hand: a disabled schedule produces no failing run, so nothing else will tell you.

**Why the pin bump is a pull request and the stats refresh is not.** Moving a pin changes *which
documentation a visitor reads* — a page can gain a section, lose one, or change what it says — and that
deserves a look. Refreshing a download count does not. The two are split along exactly that line: one is
a workflow that opens a pull request, the other is a rebuild of `main` as it stands.

---

## Known gaps — true as of the last build, and deliberately not papered over

**4. The alert transform in `sync.mjs` is a text rewrite, and its limits are real.**
`transformBody` turns `> [!NOTE]` into a `<Callout>` by walking lines, and the link pass shares that
walk — which is why they are one pass and not two. It handles contiguous `>`
lines, which is how a callout is always written. Two things it does not do:

- **No lazy continuation.** A blockquote paragraph line with no leading `>` ends the callout early,
  and the rest renders as ordinary prose. Cosmetic, not broken.
- **No indented callouts.** The opening line must start at column 0, so a callout inside a list item
  will not transform. It renders as a plain blockquote instead.

Neither is worth a remark plugin. If a second block-level transform is ever needed, that is the point
to reconsider — two text rewrites in a row is a parser being written badly.

**Do not** pass MDX through this as though it were markdown. A `docs/**` file using `<Tabs>` goes
through the same code, and the transform is line-based so it will not touch it — but a `<Callout>`
written by hand in a docs file would be emitted as JSX *and* be rewritten if it happened to look like
an alert. Write callouts as alerts; do not write them as JSX.
**5. The CurseForge listing is not everything CurseForge hosts.**
The author listing returns fewer projects than CurseForge's own profile page prints, and the shortfall is
recorded in `stats.json` as a `note` on every build rather than silently swallowed — the note prints both
numbers, which is where to read today's. One of the missing projects is known and handled by hand — see
"Where the numbers come from". The rest are unaccounted for. If the site's CurseForge total looks low,
this is the first place to look.

**6. ~~The Modrinth figure is ~0.16% below the canonical sum.~~ Closed.** It came from `/search`,
which reads an indexed count. `/v2/user/ellipog/projects` is still one request and reads the
per-project count, which is what the platform's own page shows.

**6a. The textures are Mojang's.** `lib/textures.ts` holds 16×16 block textures and the creeper's
face, transcribed from the vanilla resource pack and reduced to grey. That is Minecraft artwork, used
the way fan sites commonly use it, but it is not this project's and no licence was granted. If that
ever matters, the fix is to redraw the five textures by hand. Nothing else depends on them being
exact.

**6b. `/api/stats` is half verified on the VPS.** It was first exercised locally, by importing its
module and calling `GET()`, and the page's fallback path ran in the browser against both platforms. On
2026-11-12 the deployed route answered JSON with both platforms' figures and
`s-maxage=60, stale-while-revalidate=600`, through Caddy and the VPS's function server. Nobody has yet
watched the hero's status turn `live` in a browser against the deployed site, and that is the other
half.

**7. `bun run build` and `bun run dev` must not run at the same time.**
`sync.mjs` calls `rmSync` on `apps/docs/content/` and then rebuilds it. `bun run dev` is watching that
same directory, and deleting a watched folder breaks the watcher's registration on Windows — so the
dev server keeps serving the compile it made *before* the wipe, and the page you are looking at is
older than the files on disk. The symptom is a fix that appears to have had no effect.

This cost real time and is worth recognising: a title dedupe was written into `sync.mjs`, `bun run
build` regenerated `content/`, and the running dev server went on rendering the duplicate while `out/`
was already correct. Two attempts to fix "the bug" were spent on a document that no longer existed.

`out/` is the artifact and has no such history, so it is the way to tell which one you are looking at.
The fix is to restart the dev server after any build.

Making it not happen would mean `sync.mjs` writing somewhere the dev server is not watching, or an
atomic swap of the directory, which Windows does not offer for a non-empty target. Not worth either
for a local annoyance, but worth knowing before it costs an hour.

---

## Hosting

**Both sites are folders on a VPS, since 2026-11-12.** Until then they were two Vercel projects. The VPS
does four things, and the last is configured from this repository:

1. **It checks `main` every minute** and, on a new commit, runs the commands a local build runs:
   `bun run build` for ellipog.dev, which writes `apps/docs/out`, and `bun run --filter @ellipog/migrator
   build` for tenet.ellipog.dev, which writes `apps/migrator/out`. It switches the live folder over
   atomically, so a reader never gets half of one build and half of the next. It also rebuilds `main` at
   06:00 and 18:00 UTC, for the numbers (see *Freshness of the numbers*).
2. **Caddy serves the two folders**, one per domain.
3. **`api/stats.mjs` runs on a small Bun server beside them**, and Caddy sends ellipog.dev's `/api/*`
   there. The server honours the function's `s-maxage` and `stale-while-revalidate` the way Vercel's edge
   did, so upstream still sees about one fetch a minute however many tabs are open.
4. **Everything else Caddy does comes from `hosting/<domain>.json`**: the redirects, the one cache
   header, and the rule that sends a folder's slashless address to the folder. The VPS generates its
   Caddy rules from those files.

**`bun run build` is the deploy's build, and it is the same command used locally.** It syncs from the
pinned commits, fetches the platform numbers, builds the static site, and then asserts the result,
exiting non-zero if a check fails. A deploy that ran a different sequence from a local build is a deploy
nobody has tested. The install before it should be `bun install --frozen-lockfile`, as `vercel.json`'s
`installCommand` said, so the deploy uses the committed `bun.lock` and fails loudly if it has drifted
from `package.json`: an install that silently resolves different versions is a build that cannot be
reproduced.

**Each site is served from its own folder, and the two are not interchangeable.** On Vercel the
migrator's project once reported a Ready deployment that 404ed on every route, because it had been
pointed at the other half's output, where nothing it serves exists. A site pointed at the wrong folder
builds successfully and serves nothing, so the folders are named here rather than guessed:
`apps/docs/out` for ellipog.dev, `apps/migrator/out` for tenet.ellipog.dev.

### The hosting files

```
hosting/
├── ellipog.dev.json         rules for apps/docs/out
└── tenet.ellipog.dev.json   rules for apps/migrator/out
```

One file per site, named for its domain, and each holds exactly three keys:

```json
{
  "trailingSlash": true,
  "headers": [
    { "path": "/_next/static/*", "set": { "Cache-Control": "public, max-age=31536000, immutable" } }
  ],
  "redirects": [
    { "from": "/docs/tenet/quests", "to": "/docs/tenet/authoring/quests/", "status": 308 },
    { "from": "/docs/tasked/*", "to": "/docs/tenet/*", "status": 308 }
  ]
}
```

**An address pattern is exact or a wildcard, and nothing else.**

| Pattern | Matches | Leaves over |
|---|---|---|
| `/docs/tenet/quests` | `/docs/tenet/quests` and `/docs/tenet/quests/` | nothing |
| `/docs/tasked/*` | `/docs/tasked`, `/docs/tasked/`, and every path under `/docs/tasked/` | what follows `/docs/tasked/`, which is empty for the first two |

An exact pattern is written without its trailing slash and matches both spellings, so one rule covers an
old address however it was linked; on Vercel that took two rules. A `*` is only ever a whole last segment,
after a `/`. There are no regexes, no named parameters and no `*` anywhere else, and the query string
plays no part in matching.

**A redirect is `{ "from", "to", "status" }`.** `from` is a pattern. `to` is a path on the same site,
either a page in its slashed form or a file. When `from` is a wildcard, `to` must end in `/*` too, and
its `*` is replaced by what `from` left over: `/docs/tasked/authoring/quests/` goes to
`/docs/tenet/authoring/quests/`, and `/docs/tasked` goes to `/docs/tenet/`. `status` is 308 or 301. A
redirect here is a page that moved, and that is permanent.

**A header rule is `{ "path", "set" }`.** Every response whose path matches `path`, a pattern as above,
carries the headers in `set`.

**`trailingSlash: true`** answers a path that has no trailing slash, but where `<path>/index.html` exists
in the folder, with a 308 to `<path>/`. It decides by what is on disk, not by a pattern.

**The order a request is answered in.** The VPS's Caddy rules have to reproduce this order, and
`check.mjs` models it in `answer()`:

1. `/api/*` goes to the function server. That is ellipog.dev only, and it is the VPS's rule, not the
   file's.
2. The redirects, in file order: the first that matches answers.
3. `trailingSlash`.
4. The file: `{path}`, then `{path}/index.html`, then `{path}.html`.
5. `404.html`, with a 404.

Headers apply to whatever answers. Because the redirects come before the files, a redirect could hide a
page, which is why the check asserts that none does. Order within the list matters in one place: the
exact `/tasked` rule sits above the `/tasked/*` wildcard, so that `/tasked` goes to `/docs/tenet/` while
`/tasked/_schema/…` goes to `/tenet/_schema/…`.

**No comments in them.** `check.mjs` holds each file to exactly its keys, and each rule to exactly its
own. The VPS turns what it recognises into Caddy rules, so a key it does not recognise (a `"/*"` note, or
a `rewrites` somebody hoped would work) would sit in the file looking like configuration and do nothing.
`vercel.json` had the same rule for a harsher reason: its schema set `additionalProperties: false`, so a
`"/*"` comment key that read perfectly well was a rejected deploy. The `"/*"` trick is still a fine habit
in `manifest.json` and `glossary.json`. Notes about hosting belong in this section.

**`headers`.** One rule: everything under `/_next/static/` is cached for a year, `immutable`. That
folder holds only content-hashed files, whose names change whenever their bytes do, so it is the one
place a year-long cache is safe. Without the rule, a reader moving between pages asks again for every
script and stylesheet. On Vercel, which served every file with `max-age=0, must-revalidate`, that was
measured as a 304 round trip per file per page. Pages, `public/` and `_pagefind/` keep the host's
default, because a long cache on a file that changes in place is a stale site nobody can fix. Both files
carry the same rule, and `check.mjs` asserts both.

**`redirects`.** Every page that has ever moved, kept alive at its old address. The list is short and
written by hand; the moment it stops being short, it belongs in a generated file instead. A redirect is
a promise that an old address still means something, so `check.mjs` asserts that every one lands, in one
hop, on something the build serves. A 308 to a 404 is worse than the 404 was, because a crawler follows
it and a reader is told the page moved to nowhere. The two wildcards are the Tasked rename:
`/docs/tasked/*` keeps the old manual's whole tree, and `/tasked/*` keeps
`/tasked/_schema/quest.schema.json` working, a file that a published quest pack names in its `$schema`.
That is why a file counts as much as a page.

**Moving a page is therefore two edits, not one**: the page itself, and a redirect from where it was.
The URL is the one thing about a page that a reader can hold on to — a bookmark, a Discord link, a
search result — and a folder reorganisation that breaks all of them is a reorganisation that cost
more than it bought.

**`trailingSlash` gives every page one address.** A page is built as `<path>/index.html`, and the
canonical tag, the sitemap and every internal link name the slashed form. The slashless form is a 308 to
it. On Vercel this took two regex redirects scoped to `/docs`. Vercel's own `"trailingSlash": true`
would have redirected `/api/stats` too, and the regex needed a carve-out so that a version folder
(`/docs/tenet/1.21.1`) was redirected while `index.txt` was not. Deciding by the folder on disk needs
neither: `/api/stats` is not a folder in the export, a file is never a folder, and a version folder is a
page like any other. The rule now covers the whole of both sites. The migrator had it on Vercel already.

**What `check.mjs` asserts about them**, against each site's built folder:

- each file has exactly its three keys, each rule exactly its own, and every pattern is in the form
  above;
- the cache rule is the only header rule, and the build emits files under `/_next/static/` for it;
- every page's slashless address is a 308 to the page, and every file is served at its own address;
- no redirect hides a page or a file the build serves, and none sits under `/api/`;
- every redirect answers its own old addresses, rather than being pre-empted by something earlier, and
  lands in one hop on a page or file that is served; a wildcard is tried against every page and file
  under its new home;
- `404.html` ships, and every internal link is served as written, with no redirect and no 404;
- `hosting/` holds exactly the two files.

The migrator's half needs `apps/migrator/out`. `bun run build` does not make it, so a docs-only build
checks the migrator's file alone, and its notes say so.

### Node is pinned, and deliberately not to a range

`package.json` declares `"engines": { "node": "24.x" }`. **Not `>=22`.** On a host that picks Node from
`engines`, as Vercel did, an open range moves the build to a new Node major the day one is released.
That is a build that changes without a commit and without anyone having tested it, which is the exact
failure the lockfile exists to prevent. `.nvmrc` pins the same major for local use, and the VPS should
build with that major too. Bun is the package manager and is pinned separately, via `packageManager`.

### The migrator is a second site, on a subdomain

`apps/migrator` is its own static export (the FTB Quests → Tenet converter, client-side only) and it
is served from `tenet.ellipog.dev`, not from a path on this site — the migrator band atop every
Tenet page links there. The VPS builds it with `bun run --filter @ellipog/migrator build` into
`apps/migrator/out`, and `hosting/tenet.ellipog.dev.json` holds its rules: the same cache header,
`trailingSlash`, and no redirects yet. On Vercel it was a second project, with Root Directory
`apps/migrator`, because one Vercel project could not serve two static exports.

**It wears this site's design, copied rather than shared.** `apps/migrator/app/global.css` is the main
site's sheet down to the colophon: the same tokens, the construction lines and registration crosses,
the corner-bracket selection, the masthead, and the dithered page transition. It is copied because the
two are separate exports and the migrator's `@/` alias cannot reach into `apps/docs`. **When
the two disagree, the main site's file is the right one.** `migrator.css` holds what only the tool has:
a dashed drop target that dithers while a folder is held over it, square pixel checkboxes, and
progress drawn in cells. The intake bar fills or sweeps, the pipeline strip names its eight stages and
blinks the one running, and the log has a block cursor while it is written. The tool's hero carries an
ASCII figure of what goes in and what comes out (`components/diagram.tsx`), and its 404 page carries
the site's own map. Locally it serves on **localhost:3265**, beside the main site's 3264.

**Its head follows the main site's rules, with three differences that come from the home page being
`'use client'`.** That page cannot export metadata, so its title, canonical and card are the root
layout's. Next merges metadata keys shallowly, so the sub-pages replace `alternates` and `openGraph`
through `social()`. **The 404 sets all three to `null`**: before that it inherited `canonical: /`, a
`noindex` page claiming to be the home page. The titles are `tenet migrator | <page>` everywhere,
the home page included: `FTB Quests to Tenet converter`, with "to" because a search engine drops the
arrow. The structured data is a `WebSite`, a `WebApplication` and a `Person`. The person's `@id` is the
main site's `https://ellipog.dev/#author`, so both sites describe one author, and the profile links sit
on the person rather than on the app. The alternative page's `Tenet` node has no `softwareVersion`: it
said `0.2.0` while Tenet shipped 1.2.1, and this app cannot read the manifest.

The section names on the three content pages are `<h2 class="label">`, not spans, so the pages have a
heading outline. The universal margin reset and `.label` make that change invisible. The comparison page
is in the masthead (`Compare`); before that only one paragraph linked to it. A slashless address is a 308
to its page here as on the main site, from `trailingSlash` in its hosting file (see *Hosting*).

**What the page loads, and when.** The converter runs in a Web Worker that Turbopack compiles from
`new Worker(new URL('./worker.ts', import.meta.url))`; the raw `worker.*.ts` that also lands in
`/_next/static/media/` is an orphan asset nothing loads, not a broken worker (checked end to end in
Chrome). The page itself imports neither the converter nor zip.js: the options live in `lib/options.ts`,
`lib/paths.ts` re-exports the core's `normalizePath` alone (importing `lib/core.ts` pulls the whole
converter and its schemas), the main-thread fallback in `lib/worker-client.ts` imports the pipeline only
when it runs, and the zip helpers are imported on first use and warmed when a run finishes. That took the
home page's first-load JavaScript from ~316KB to ~180KB gzipped.

**Zip work is concurrent, with zip.js's workers kept.** The export adds every entry at once (queued in
slices of 256 so queueing never holds the page) and zip.js's `keepOrder` writes them in call order, so
the bytes are the same as adding them one by one; intake inflates through a pool of 32. One at a time,
each of a converted book's thousands of small entries waited out a worker round trip. On ATM10 in Chrome:
export 9.6s → 5.0s, intake 3.1s → 1.5s, same SHA-256. **Do not turn the workers off**: measured, that is
slower in Chrome and freezes the page for seconds (Bun says otherwise; Bun is not the browser).

**The converter's own hot spots, and how a change to it is proven.** Profiled on ATM10, the SNBT reader
built every quoted string a character at a time (15% of a conversion) and indexed line starts a
character at a time (5%); `proseBreaks` ran a regex over every string with nothing to replace (8%);
`Report.errorCount`, read around every quest and task, counted the whole report each time; and the lang
overlay renamed the same key once per locale. All five are fixed in `../migrator/packages/migrator-core`
and vendored here: parsing ATM10 went from ~0.5–0.6s to ~0.26–0.35s, a conversion in Chrome from
~2.3s to ~1.4s, and the 19 books on the development machine from ~21s to ~14.5s. The proof is that
nothing else changed: every book, under default options and with loss allowed, produced byte-identical
files and reports before and after (a SHA-256 over every placed file, both reports and the counts), and
the core's 230 tests and both e2e scripts pass. A converter change that is meant to change no output
should be held to the same comparison.

**Two Minecraft versions, and which one each line means.** "1.21.1" in the migrator's copy means one of
two things, and they are kept apart. **Where Tenet runs** is 26.3 and 1.21.1: the alternative page and
the comparison page say so, because Tenet's quest schemas are byte-identical on both of its branches (at
the pins `32c181d` and `670567e`), so one converted book validates and loads on either. **What the
migrator reads** is a book written by FTB Quests for 1.21.1 — the home eyebrow, the field reference, the
link card and the profile id say that, and stay. If Tenet's schemas ever differ between its versions,
"loads on either" stops being true; the vendored stamp (`SCHEMA_STAMP`, shown on the reference page)
names the Tenet commit the schemas were copied from, `11579ee`, which is where to start comparing.

**The report is laid out to be reviewed, not read top to bottom.** A flat table of 87 warnings read as 87
problems when, on Medieval MC, it is one kind 82 times and two others besides. So `components/report.tsx`
groups each severity by code, and heads each group with what that kind means and what it asks of the
reader — *nothing to do*, *worth a look*, *manual work*, or *must fix* — from `lib/codes.ts`, which
covers every code the core emits. The explanation shows while the group is folded, and the groups that
ask for work come first. A code missing from that table still renders, under its code and its severity's
default, so a newer core is untidy rather than wrong; add its line when the core is re-vendored. The
action is judged per code, not per severity: `player-level-command` is a note but worth a look, because a
command that failed for non-operators in FTB now succeeds for everybody.

**Each entry names its quest and opens the converted file.** The core reports a source (FTB file, line,
and usually a quest id in the message or language key); `lib/targets.ts` turns that into the other end in
the worker, from what was emitted rather than from a guess at a path. `_migrator/ids.json` maps an id to
its slug and chapter, and each `chapter.json` gives the folder that chapter became. An entry that names no
quest goes by its line, inside the quest block that holds it. The parsed chapter keeps each quest's
opening line, and a block runs to the next one. Failing that, it goes to the file its source became. Only
quests some entry names are parsed for a title: ~18ms on ATM10. Titles are shown as written, so a pack
that titles quests with resource-pack keys shows `{chapter.8.title}`.

The result's counts jump to their part of the page, opening it first, and the head they land on draws its
rule in frames. The scroll is instant, because a smooth scroll is an eased tween this sheet does not use.
The report sits above the file browser so the warnings are not under hundreds of file rows. A line under
the counts says why far more files come out than went in, in the run's own numbers, and the hero says in
so many words that nothing is uploaded. That claim is true because the page makes no network request with
the input, and it has to stay true: anything added that sends data anywhere must change that sentence.

---

## Running it

```cmd
bun install
bun run build      :: sync, fetch stats, next build, then check
bun run check      :: assert the built site in apps/docs/out is correct
bun run dev        :: sync, then fetch stats, then next dev on localhost:3264
bun run sync       :: just the sync, with a log of what it copied
bun run stats      :: just the platform fetch, printing both totals
bun run icons      :: regenerate the mod marks from design/icons-source/
bun run brand      :: regenerate the band's brand marks from design/brand-source/
bun run portrait   :: export the masthead portrait from design/portrait-source/
```

`bun run build` always syncs first and checks last, so there is no way to build a site from stale
content by forgetting a step, and no way to ship one that is structurally wrong without being told.

**What `check.mjs` asserts**, each of these having gone wrong at least once:

- every expected page exists in `out/`
- each docs page renders **exactly one** `h1`, and not the same words twice in a row
- the sidebar carries no home link and no "Docs" heading, while the masthead keeps its own
- the scrollbar rules are in the built CSS, with the standard properties still inside the Gecko guard
- no probe or scratch file has leaked into the repository
- every `selected` project in the manifest resolves to a real platform entry, and the totals add up
- **nothing that is not certain to exist is published**: no manifest entry is anything but `active`, the
  catalog says `planned` nowhere, and a brand band is drawn exactly when it has an active mod
- the crawler files ship, the sitemap is **exactly** the built pages that are their own canonical, and
  every page names its own canonical — or, for an older manual's word-for-word copy, its latest twin's
- every page carries a card — `og:image` on every emitted page, not only on the home page
- no two pages share a title or a description, no description runs past 160 characters, and no title
  carries markdown backticks
- every link to a docs page uses the canonical, slashed spelling
- **the hosting files, read the way the host reads them**: exactly their keys, the one cache rule, every
  redirect landing in one hop on something the build serves, none hiding a page, every page's slashless
  address a 308 to it, and every internal link served as written — see *Hosting*
- each docs page's breadcrumb trail steps only through pages that exist, and names no two steps alike
- every indexable page asks for the large image preview
- the home page's structured data parses, and declares `WebSite` and `Person`
- the landmark and the accessible labels are in the markup, and `prefers-reduced-motion` is in the CSS

It reads `out/`, which is the artifact. It deliberately does not read the dev server — see gap 7 for
why a running dev server is not a witness to anything.

**Use `bun`, not `npm`, and `--filter` rather than `--workspace`.** This is not a preference, it is
the one thing that has actually broken this setup. Bun does not implement npm's `--workspace=<path>`
flag; its equivalent is `--filter <package-name>`. Passing `--workspace` to `bun run` does not fail —
bun forwards the unrecognised flag to the script as an **argument**, so a script that invokes itself
re-invokes itself with the flag appended again, forever, running the sync on every pass. The symptom
is a terminal scrolling with `$ bun run sync … "--workspace=apps/docs" "--workspace=apps/docs" …`
repeatedly, and it looks like a file-watcher loop rather than the script flag it is.

So the root `package.json` uses `bun run --filter @ellipog/docs dev`, and the sync script is run with
`bun scripts/sync.mjs`. `sync.mjs` is plain Node — nothing in it needs bun's runtime — so `node
scripts/sync.mjs` works identically if you prefer.
