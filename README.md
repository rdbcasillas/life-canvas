# the canvas ☕

An infinite board for your projects, tasks, and stray thoughts.

Pastel post-its on a canvas you can pan and zoom. Projects hold checklists, thoughts float free, string ties related tasks together, and where you put something on the board is part of what it means.

It's one HTML file. No build, no server, no dependencies, no account.

## Getting started

Download [`index.html`](index.html) and open it in your browser. That's it.

```
git clone https://github.com/rdbcasillas/life-canvas.git
open life-canvas/index.html
```

Press `?` in the toolbar for a tour of every icon and gesture.

## What's on the board

| | |
|---|---|
| **+ project** | A post-it holding a checklist of tasks. Click the title to rename. |
| **+ thought** | An oval bubble for a stray idea — no checklist, just words. |
| **✎ label** | A big heading naming an area of the board ("Work", "Home"). |
| **◉ focus** | Lift one task above a dimmed board: sub-tasks, notes, and a red pin for what you're on right now. |
| **⚯ string** | Tie two related tasks together — press ⚯ on one, then ⚯ on another. Click a string to cut it. |
| **#hashtag** | Type `#anything` in a task or thought and it becomes a tag chip. `＃ tags` opens the lookup. |
| **IDEAS** | A side pad on the right edge for sparks that aren't projects yet. |

Drag empty canvas to pan, scroll to zoom, drag a note's bottom-right corner to resize. Zoom far enough out and notes swap their contents for big readable labels — a bird's-eye view of everything. `Esc` backs out of focus, the help card, or a tag filter. `Enter` commits any inline edit.

## Your data

Everything lives on your own machine. Nothing is sent anywhere — there's no server to send it to.

By default the board is saved to browser **localStorage** under `nexus-canvas-v1`. That's fast, but it's also the thing that disappears when you clear site data.

So there are two sturdier options in the toolbar:

- **⛁ auto-save to a file** — pick a `.json` file on disk once, and every change writes through to it. This is the durable copy, and the one to set up on day one. Uses the File System Access API, so **Chromium browsers only** — Chrome, Edge, Vivaldi, Brave, Arc. Firefox and Safari will tell you it's unavailable.
- **⤓ / ⤒ backup and restore** — download a snapshot, or load one back. Works in every browser.

If you're on Firefox or Safari, the board works fine — just lean on ⤓ backups instead of ⛁ auto-save.

## Recommended: make it your new tab page

The failure mode for a board like this isn't a missing feature, it's forgetting the thing exists. A task tracker you have to *remember* to open has already lost.

So the way I actually use it: **the canvas is my new tab page.** No reminders, no notifications, no discipline required — I see the board a few dozen times a day because it's in the way. Every new tab is a glance at what I said mattered.

### Vivaldi

Vivaldi can point new tabs at a local file with no extension, which makes it the easiest browser for this.

1. `⌘,` (or Vivaldi menu → Settings)
2. **Tabs** in the sidebar → **New Tab Page**
3. Pick **Specific Page**, and paste the full path to your copy:
   ```
   file:///Users/you/path/to/index.html
   ```
4. Open a new tab to check. Settings save as you go.

Worth also setting **Settings → General → Startup → Specific Pages** to the same URL, so it's there when you first open the browser in the morning — not just on new tabs.

If the sidebar doesn't match, the search box at the top of Settings finds it: type "new tab".

### Other browsers

Chrome, Edge, and Brave don't expose this natively — the new tab page is locked down and overriding it needs an extension ("Custom New Tab URL" or similar). Firefox is the same story. Vivaldi and Arc are the ones that let you just set it.

If your browser rejects the `file://` URL, serve the folder locally instead — `python3 -m http.server 8420` from the repo directory, then use `http://localhost:8420/index.html`. Everything behaves like a normal web page, at the cost of a process that has to be running.

### About all those tabs

The board ends up open in a lot of tabs at once, which is fine and intended. Tabs watch for each other's saves and refresh themselves, so a tab left open since morning won't overwrite work done somewhere else. If you're mid-sentence in a task when another tab saves, the refresh waits until you stop typing. Each tab keeps its own pan and zoom, so a background tab won't yank your view around.

Two things to expect: Chromium re-asks for permission to write your save file once per browser session, and panning or zooming counts as a change, so even a throwaway tab you scroll around in will touch the file.

## A note on the name

This is the fourth take on the same idea. Before the canvas there was **the garden** (projects as plants that grew as you finished tasks), **the study** (a first-person library room with wall boards), and **nebula** (a 3D space scene with project orbs). Each one is in the git history, and each was a complete rewrite looking for the right spatial metaphor.

The canvas is the one that stuck. If you used the garden or the study, your projects migrate over automatically the first time you open it.
