# Files, Folders and Tabs

## Opening and saving

| | |
| --- | --- |
| `Ctrl+N` | New document — named in place in the tree, or saved where you choose first (see below) |
| `Ctrl+O` | Open a file, in a new tab |
| `Ctrl+S` | Save |
| `Ctrl+Shift+S` | Save As — save the document somewhere else |
| `Ctrl+W` | Close the current tab |

The clock icon opens **Open recent** — the files you last opened or saved, newest first. The same
list is on the editor's Windows taskbar jump list.

Opening a file that is already open activates its existing tab rather than opening it twice.

## Tabs

One tab per open document. The tab shows the file's *name*; hover it to see the whole path (an
unsaved document says it has no file yet).

A dot on a tab means unsaved changes. Closing a tab with unsaved changes always asks first — that
applies to every way of closing, including the bulk ones below.

### The tab right-click menu

Right-clicking a tab acts on **that** tab, not on whichever one is currently active:

| Entry | What it does |
| --- | --- |
| **Pin tab** / **Unpin tab** | Moves the tab into or out of the pinned row |
| **Close tab** | Closes that one |
| **Close all tabs** | Closes everything, pinned included, leaving an empty workspace |
| **Close all but pinned** | Closes everything except the pinned row |

On both bulk closes you are asked about each unsaved document in turn, and **Cancel** on any one of
them stops there — keeping that document and everything not yet reached.

### Pinned tabs

A pinned tab moves to a row of its own above the ordinary tabs. That is what pinning is for: a
document that stays put through the comings and goings of the others, and that *Close all but pinned*
spares.

Pinning is bookkeeping about the tab and nothing else — it never touches the document, never changes
which tab is active, and never closes anything. Pins are remembered across restarts. Note that
**pinned is not "locked open"**: *Close tab* and *Close all tabs* still close a pinned tab.

Either row disappears entirely when it empties, except that the ordinary row stays visible while
nothing at all is pinned, so you always have a tab strip.

## The folder workspace

**Open folder** (the folder-with-arrow icon) points the editor at a directory and shows its folders and
Markdown files as a tree in the folder panel, laid out the way VS Code's Explorer lays out a folder. It turns the editor into a lightweight knowledge base — a vault,
a docs directory, a repository's `docs/`.

- **Double-click a file** (or select it and press `Enter`) to open it in a tab.
- **Every folder appears**, even an empty one, and of the files only the Markdown ones. Version-control
  stores — `.git`, `.svn`, `.hg`, `.jj` — never appear.
- Anything your `.gitignore` ignores — `node_modules`, `bin`, build output — is shown **dimmed** rather
  than hidden, exactly as VS Code dims it. It still opens and works like anything else; the grey just
  says "not your notes". Outside a Git repository, or without Git installed, nothing is dimmed.
- A dimmed **folder is only read when you expand it** — it shows *Loading…* for a moment, then its
  contents — so a repository full of build output opens in a fraction of a second instead of the
  editor walking every `bin` and `obj` folder first. Its own subfolders work the same way, one level at
  a time. Opening a document that lives deep inside one still highlights it: the folders on the way are
  read for you.
- Within each folder, subfolders come first, then files, each sorted by name.
- The tree **tracks the folder live**: a file or folder added, renamed or removed on disk — or an edited
  `.gitignore` — shows up without you doing anything. The circular arrow beside the folder name rescans
  on demand.
- The open folder is remembered and reopened next time you launch.
- **Double-click a `.md` file in Explorer** and the tree opens on the folder that file lives in, with
  the file highlighted — whether the editor was closed or already running. If the folder you already
  have open contains the file, that folder stays open. When the editor was closed, the file opens on its
  own, without last time's tabs, as in VS Code.

Browsing the tree never changes any document, and the folder panel keeps showing the folder even with
no document open, so you can browse to one.

### Go to file

Press **`Ctrl+E`** (or click the **Go to file** box at the top of the tree) and type a few letters of a
file's name or path — `ulang` finds `docs/domain/UbiquitousLanguage.md`. The letters only have to appear
in order, and spaces separate parts that must each match, so `domain inv` finds
`docs/domain/Invariants.md`.

- Matches appear as you type, best first: a match in the file's own name before one that needs its
  folders, then the closest match, then the shortest path.
- **Up/Down** pick a match, **Enter** opens it (a click works too), and **Esc** clears the box and
  brings the tree back just as you left it.
- Files your `.gitignore` ignores are left out, so build output never crowds out your notes.

(`Ctrl+P` stays Print — `Ctrl+E` is VS Code's other Quick Open shortcut.)

### The tree follows your tabs

Switch tabs and the file that tab is editing is **highlighted in the tree** — the folders above it open
and it scrolls into view — so you can always see where the document you are reading lives. A tab holding
a file from outside the open folder, or one you have not saved yet, leaves nothing highlighted.

This is also what decides where a **new** document is offered to be saved: with nothing highlighted it
is the open folder's root, and clicking a subfolder (after you have made the new document) offers that
subfolder instead. Clicking a file offers the folder holding it, so a new note lands beside the one you
were reading. It only chooses where the dialog opens — you can still save anywhere.

### Deleting a file

Right-click a file and choose **Delete file**, or select it and press `Delete`. You are always asked
whether you are sure first, and the file goes to the **Recycle Bin**, so a mistake can be undone from
Windows. If the file is open in a tab, that tab closes too, and any unsaved changes in it are asked
about first — cancelling there cancels the delete and keeps the file. Folders cannot be deleted from
the tree.

### Renaming a file

Select a file and press `F2`, or right-click it and choose **Rename file**, then type the new name
right there in the tree. Press `Enter` (or click away) to rename it, or `Escape` to leave it as it was.
You can leave off the `.md`, since the file keeps its extension. A name that can't be used — blank, one
with a character Windows forbids, a reserved name like `CON`, or one another file in the folder already
has — is explained and nothing changes, so a typo never overwrites another file. If the file is open in
a tab, the tab stays open under the new name, unsaved changes and all. Folders cannot be renamed from
the tree.

### Creating a file

Press `Ctrl+N` with a folder or file selected in the tree, or click **New file** (the page-with-a-plus
icon at the top of the tree), or right-click and choose **New file**. As in VS Code, an empty name box
appears in the tree — inside the selected folder, or beside the selected file, below that folder's
subfolders. Type the name and press `Enter`: the `.md` is added if you leave it off, a path like
`drafts/ideas` creates the `drafts` folder too, and ending the name with `/` makes a folder instead. The
new file opens in a tab with the cursor in it, ready to type. `Escape`, or a blank name, creates nothing.

With **nothing** selected in the tree — or no folder open — `Ctrl+N` asks where to save the new document
straight away, starting in the open folder, and opens the file you create. Cancel, and nothing is made.
So a new document is always saved from the start.

To put a document somewhere else later, use **Save As** (`Ctrl+Shift+S`): it asks for a new location and
the tab follows the document there, leaving the old file as it was.

### Creating a folder

Click **New folder** (the folder-with-a-plus icon beside the circular arrow at the top of the tree), or
right-click a folder, a file, or empty space and choose **New folder**. An empty name box appears right
in the tree:

- with a **folder** selected, inside that folder (it opens to show the box);
- with a **file** selected, beside it, in the folder holding it;
- with **nothing** selected — or after right-clicking empty space — at the top of the open folder.

Type the name and press `Enter` (or click away) to create it, or press `Escape` to change your mind;
leaving the name blank creates nothing, too. A path like `2026/q3` creates both folders. A name that
can't be used — one with a character Windows forbids, a reserved name like `CON`, or one that another
file or folder there already has — is explained and nothing is created. The new folder appears in the tree, highlighted, so a new document
you save next is offered that folder.

The folder panel and the [outline](Finding-and-Navigating) share the left edge as two tabs of one
dock, so neither costs you a whole column.

## Large documents

A document of 64 KB or more — about thirty printed pages — shows its first page straight away and loads
the rest in the background while you read and scroll. Typing waits until it has finished loading (a few
seconds for a very large file), so a half-loaded document can never be saved over the whole one. Spell
check, word counts and the outline catch up in the background too, and typing stays instant however long
the document is. Page View lays out only the part of the page you can see, so it is as quick as the
plain view.

## Next

- [Finding and Navigating](Finding-and-Navigating)
- [Live Updates and Conflicts](Live-Updates-and-Conflicts)
