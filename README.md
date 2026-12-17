# mide-ext-template

Where a [mide](https://github.com/briar-systems/mide) extension starts. Press "Use this template", name the new repository `mide-ext-<name>`, and you have an extension that loads, a CI that checks it against the latest mide release, and this guide to writing the rest.

## Starting

1. Make a repository from this template, `mide-ext-<name>`, and clone it.
2. In `extension.toml`, change `id` to `<name>`, and `name`, `about` and `runs` to say what yours is and starts. `version` starts at `0.1.0`.
3. In `main.mevl`, change `template.` to `<name>.` in the names of the panel and the commands, as a program names what it adds after its own id. Then make the program yours.
4. `mide ext dev .` in the clone loads it in your editor from there, and loads it again on every save.
5. Push and open a pull request. CI checks it, and passes on the template as it stands.

## What an extension is

mide by itself is a text editor with a file tree, panes, terminals, a debugger view and settings. What it knows of any language, and everything else that is not for every person, comes from extensions: a folder holding a manifest, `extension.toml`, and a program in [mevl](https://github.com/briar-systems/mevl), `main.mevl`.

An extension can add

- languages: how a kind of file is colored, its language server, the tools that build, run, test and format it, and its debug adapter
- settings, shown in the Settings view with the editor's own
- commands, with keys, in the palette and on the key bar
- rows in the right button's menus
- panels: views of rows it fills, with keys of their own, in columns, filled on demand, with a detail and buttons
- views of the files it opens, in place of a text document
- things that happen by themselves: on a save, on a timer, when a file changes
- programs run apart from the editor, their output handed back
- pages of text in a tab, questions, and lines on the status bar

The modules are declared in mide's [`src/ext/api/`](https://github.com/briar-systems/mide/tree/main/src/ext/api), one file each, and those files are the reference: every record's fields and every function, with what each does. `mide ext api <folder>` writes them out, and a running editor keeps them in `~/.config/mide/api/`.

| module | what it is for |
|---|---|
| `mide.language` | a language: files, coloring, server, tools |
| `mide.setting` | settings of the extension's own |
| `mide.command` | commands and their keys |
| `mide.menu` | rows in the menus |
| `mide.view` | panels of rows |
| `mide.event` | saves, opens, closes, timers, watched files |
| `mide.process` | programs run apart from the editor |
| `mide.editor` | the open document, pages, the status bar, questions, the clipboard, openers |
| `mide.file` | part of a file and its size (api 1.1) |

## The manifest

```toml
id      = "template"
name    = "Template"
version = "0.1.0"
about   = "the lines that hold the words you choose, in a panel kept up to date on save"
mide    = "0.5.0"
runs    = ["grep"]
```

- `id` is the extension's name, lowercase letters, digits and dashes. Its whole id is `account/name`, and the account is not written here: it is whoever publishes it, which for one installed from an index is the account of its repository. So this one, published from `you/mide-ext-thing` with `id = "thing"`, is `you/thing`.
- `mide` is the least mide it runs on, and it is given what that release gives: the `mide.*` modules at the api it gives and the mevl it embeds. A later mide loads it, and an earlier one from 0.3.0 on refuses it with both versions named. What the modules' files mark (api 1.1) came in mide 0.2.0, so it needs `mide = "0.2.0"` or later, and (api 1.2) in mide 0.5.0.
- `api` is what mide before 0.3.0 read in place of `mide`, the least version of the `mide.*` modules it needs, `"major.minor"`. mide 0.3.0 and later read `mide` when both are there, and read `api` alone as a mide: `api = 1` or `"1.0"` as 0.1.0, and `"1.1"` as 0.2.0. A new extension leaves it out.
- `runs` lists every program it may start. A command line whose program is not listed is refused as the extension loads, so the question mide asks before installing it tells the whole of it.
- `version` is what a release is tagged, with a `v` before it.

## The program

`main.mevl` here is a panel of the lines in the folder that hold any of the words a setting lists, under a heading for each file, looked for again whenever a file is saved. It is one of each of the things most extensions are made of:

- a setting: `setting.add` declares `words`, a list a person sets in the settings file or the Settings view, and `setting.get("words")` reads it
- a panel of rows: `view.add` declares the panel, with `pick` called on the row a person chooses, and `view.rows` fills it, a heading row for each file and a row set in under it for each line
- a command with keys: `template.show` on `ctrl+alt+t` from anywhere, and `template.look` on `r` only in the panel, as its `at` names it
- a process: `process.run` starts `grep`, which `runs` lists, and `found` is handed its exit code and what it wrote when it ends
- a save event: `event.on("save", again)` looks again while the panel is on screen, and `event.on("settings", again)` does the same when the settings change

What a program names after its own id, as `template.show` or the panel `template.lines`, the editor keeps with the account before it, as `you/template.show`, so two accounts' extensions of one name never meet. A program writes its names without the account, and refers to its own the same way. Its settings are the table `["you/template"]` of the settings file.

`mide ext check .` loads it with no editor and says what it adds:

```
local/template 0.1.0
  runs      grep
  view      local/template.lines left
  command   local/template.show [ctrl+alt+t]
  command   local/template.look [r] at template.lines (view)
  setting   words
```

## How a program runs

The program runs once, as the extension loads, in two seconds at most. What it adds stays. If it left functions to be called, as `run`, `pick`, `done` and the function of an event are, it is kept, and otherwise it is let go and costs nothing more.

Nothing calls a program where a thing happens. A key pressed, a row chosen, a file saved and a program ended each put a call in a queue, and the queue is run once a frame, each call cut off after a quarter of a second. So a program never runs inside the editor's own work, and one that runs on is ended with its failure said, the extension still there.

**Only a person's doing may take the keyboard.** A call is a person's when it comes from a command they ran, a row they chose, an answer they gave, or the end of a program one of those started. Only such a call may ask (`editor.ask`, `pick`, `confirm`) or give a panel or a page the keyboard. What happens by itself may say things and fill panels, and what it shows does not take the place of what is being worked on.

**Programs are run apart.** `process.run` starts a program with its words given one by one, never through a shell, and hands what it wrote to `done` when it ends. Sixteen may run at once for an extension, and 8 MiB of each stream is kept.

**Settings** are in the table of the settings file named by the extension's id. One declared with `mine` is read only from a person's own file, never a folder's `.mide.toml`, and only such a setting may name a program. Settings files are read after extensions load, so a program reads its settings in `event.on("settings", ...)`, which is also called whenever they change, or later, as this one does when a person asks it to look.

## Working in your clone

An extension is loaded again whenever its `extension.toml` or `main.mevl` changes, so writing one is: edit, save, look.

```
mide ext dev ~/src/mide-ext-thing        load it from there
mide ext dev ~/src/exts --as you         a folder of several, under an account named here
mide ext dev                             each folder, and the extensions it holds
mide ext dev --remove ~/src/mide-ext-thing load from there no more
```

`mide ext dev` keeps the folders in `[extensions] dev` of your own settings file, each an absolute path, or `account=path` when `--as` named the account. A folder holding `extension.toml` is one extension, and any other holds one in each of its folders that does. Each loads from where it is and is watched there, so a save in the clone loads it again, and a running editor takes up a change to the list at once.

Its account is the one its git repository's origin names, so a clone of `https://github.com/you/mide-ext-thing` is `you/thing`. With no origin, or one that names no account, it is `local`. A dev extension loads in place of an installed one of its id, which is set aside and kept on disk as it is, and comes back as soon as no dev folder gives that id. The indexes never update, replace or write over a dev extension. The Extensions view lists one as `dev <path>`, and its detail names the folder it loads from and what it said last, which is where a failed load says why. In the view, Add Dev Extension does what `mide ext dev <path>` does, and Stop dev on a dev extension what `mide ext dev --remove` does.

## Views

`mide.view` is a panel of rows the editor draws, scrolls and docks. [Its file](https://github.com/briar-systems/mide/blob/main/src/ext/api/view.mevl) is the guide, and what it says is marked (api 1.1) came in mide 0.2.0 and needs `mide = "0.2.0"` or later in the manifest, and what is marked (api 1.2) came in mide 0.5.0: text laid out as a page is at the view's width, measured, wrapped and colored as a language, and views `beside` the document. An extension that names an older mide loads as it did and is refused each of these with a message naming the mide that gives it.

- A row is a `text`, or `parts`, each a text in a `tone`: the row tones, `lane1` to `lane8` for a graph's lanes, or `ref`, `head`, `tag` and `remote`, drawn as filled labels.
- `columns: [view.column{name, width, align}]` set a view's rows of `cells` in columns under a header, each cell a text or parts, cut short with `…`. A width is a number of cells or `"fill"`. `view.columns(name, columns)` changes them while it runs, and `view.count(name, n)` the count of a view filled on demand.
- A view of many rows gives `count` and `fill(from, n)` in place of `view.rows`. The editor asks for the rows on screen alone, from 1, and keeps them until `view.changed(name)` or `view.count(name, n)`. `view.select_at(name, index, stop)` goes to a row, and to a stop of it, and scrolls it into view.
- `moved(id, stop)` is told where the cursor rests. With `cursor: "part"` it rests on the parts that are `stop: true`, counted from 1 across the row in the order it is drawn, through the columns and the parts of each cell.
- A heading with an id folds the rows under it, and `folded: true` starts it folded.
- `side: "main"` opens it as a tab where documents open. `view.detail(name, rows, buttons, detail_columns)` fills the area beside its rows, with columns of its own, which `Tab` takes the keyboard to, with `detail_pick` and `detail_moved`. Call it again from `moved` for the row the cursor is on. A button runs a command, naming the key it is on, or presses a key in the view, and `off` greys it with the reason. `view.focused()` names the view a command at a view or an opener, or a button, runs in, which tells an opener's views apart. A command's `at` is found as it is used, so it may come before the view it names. `mide ext check` says what each command is at once the program has run, `view`, `opener` or `page or later view`, so a mistyped name stands out.

```
view.add(view.spec{name: "thing.log", title: "Log", side: "main",
    columns: [view.column{name: "", width: 3}, view.column{name: "SUBJECT"}, view.column{name: "WHEN", width: 4, align: "right"}],
    moved: fun(id: str, stop: num) do
        view.detail("thing.log", [view.row{id: "a.txt", mark: "M", tone: "changed", text: "a.txt"}],
            [view.button{label: "Push", command: "thing.push", off: "nothing to push"}])
    end})
view.rows("thing.log", [
    view.row{id: "c1", cells: [[view.part{text: "*", tone: "lane1"}], [view.part{text: "main", tone: "ref"}, view.part{text: " a fix"}], "2h"]}
])
```

## Opening files

`editor.opener` opens the files it takes in views of the extension's own (api 1.1). A file a person opens goes to an opener whose `patterns` fit its name, the longer pattern first and the first added on a tie, else to one that takes `binary` files, those with a NUL in their first 8 KiB, else opens as text. `open(path, view, asked)` is handed a view already in a tab, named for the opener and a number, and sets it up with `view.add` of that name. One that fails, or gives back without that, loses the file to a text document, and why is said. The event `closed` says when a view's tab closed. `file.read(path, from, n)` gives part of a file as a text, fewer bytes at its end, `""` past it and `nil` when it cannot be read, and `text.byte` reads each byte. `editor.open(path, 0, 0, "thing.bytes")` opens a file in that opener's view, whatever would be chosen.

```
editor.opener(editor.file_opener{name: "thing.bytes", binary: true, open: fun(path: str, name: str, asked: bool) do
    view.add(view.spec{name: name, side: "main", count: (file.size(path) + 15) // 16, cursor: "part",
        fill: fun(from: num, n: num) []view.row do
            ret rows_of(file.read(path, (from - 1) * 16, n * 16), from)
        end})
end})
```

## A language

`mide.language` is the largest module, and [its file](https://github.com/briar-systems/mide/blob/main/src/ext/api/language.mevl) is its guide. In short:

- `syntax` says how text is colored without any server: words, regions (strings and comments), marks, and what a word is by what stands before or after it. All of what it can say is in the index's [Coloring a language](https://github.com/briar-systems/mide-ext/blob/main/doc/coloring.md).
- `server` is a language server's command line. Names are then colored by what the server says they are, over the syntax's colors, and `server.colors` says what the server's own kinds of name are.
- `build`, `run`, `test`, `format` and `debug` are command lines with holes: `{file}`, `{root}`, `{out}`, and `{name}` for a setting of the extension. A list setting is a whole command line a person can replace or empty.
- `build.problems` says how the build's output is read into the problems list, by line patterns or by paths into JSON records, and with `outputs` which file the build wrote for each artifact (api 1.2).
- `language.offer` gives runs and tests for the folder, each shaped as a `[[run]]` table is, as one for each program the project builds. They're listed in `Alt+F5` as the extension's, beneath any run the person's settings name (api 1.2).

```
setting.add(setting.spec{key: "server", kind: "list", list: ["gopls"], mine: true, about: "the language server's command line, empty for none"})

language.add(language.spec{
    id: "go",
    files: [".go"],
    roots: ["go.mod"],
    server: language.server{run: ['{server}'], colors: ["variable.readonly=constant"]},
    build: language.tool{
        run: ["go", "build", "./..."],
        problems: language.reader{lines: ['{file}:{line}:{column}: {message}']},
    },
})
```

Words with holes are written in raw text, `'{file}'`, since `"{file}"` reads `file` as a name of the script.

### Coloring samples

`mide ext paint <folder> <file>` prints each line of a file and under it a letter for the class of each byte: blank for plain, `k` keyword, `t` type, `f` function, `c` constant, `n` number, `s` string, `#` comment, `a` attribute, `$` comptime and `.` punctuation. A language extension keeps samples in `test/`, each beside a `.paint` file of what that prints, and CI fails when the two differ:

```
test/sample.lua
test/sample.lua.paint      mide ext paint . test/sample.lua > test/sample.lua.paint
```

Write the sample to hold every kind of thing the syntax colors, read its `.paint` by eye, and keep it once it is right. `test/` is not installed. [mide-ext-lua](https://github.com/briar-systems/mide-ext-lua) is the reference: a language with a server, a formatter and run, its settings, and its samples.

### Tests

`mide ext test <folder>` plays each `test/<name>.test` with no editor and no program run, and compares what the extension did with `test/<name>.out`. A script is lines: fixtures say what a program the extension starts writes and the status it ends with, and steps do what a person would. This template's own are in `test/`.

```
# when it starts grep with these words, grep writes this line and ends 0
program grep -rnIF --exclude-dir=.git -e TODO -e FIXME .
out ./b.txt:1:TODO first
code 0

run template.show
choose template.lines ./b.txt:1
save a.txt
| TODO first
set words = ["NOTE"]
```

`run` runs a command as its key would, `choose` chooses the row of an id as enter would, `save` saves a file with the text of the `|` lines after it, and `set` changes a setting of the extension. The other steps are `open` and `close`, `hide <view>`, `answer [text]` and `dismiss` for what it asked, `wait <seconds>` for its timers and `change <path>` for a path it watches. What it did is written a line each: the steps, the rows and titles of its views, what it said and warned, its status, the settings it read, the command lines it started, the files and pages it opened. `mide ext test <folder> --write` writes that to each `.out`. Read it by eye and keep it once it is right, and CI fails when the extension comes to do something else.

## Checking

```
mide ext check <folder>...     load each, its program compiled, and say what it adds
mide ext paint <folder> <file> show how it colors a file
mide ext test <folder>         play test/<name>.test and set what it did against test/<name>.out
mide ext run <file>            run one of its files with no editor, as test/unit/all.mevl
mide ext lsp                   a language server for its program, for your editor
mide ext api <folder>          write the modules' declarations
```

mide is the whole toolchain, with no mevl of its own to install: it embeds the mevl an extension's program runs on, and each of these compiles the program against the `mide.*` that release gives.

A test script runs commands, opens and saves files, answers questions, scrolls and moves in views, folds headings, picks detail rows and presses buttons, with fixtures for the programs the extension starts and the files it reads. A program's `out` line is a line it writes, or one quoted word of exact bytes, as `out "a\0b"` for output parted by NUL, and `cursor <page> <line>` puts a page's cursor for `editor.line()`. mide's [`src/ext/trial.mach`](https://github.com/briar-systems/mide/blob/main/src/ext/trial.mach) documents every step.

`mide ext run test/unit/all.mevl` runs an extension's own unit tests from any folder, as its extension is the nearest folder at or above the file that holds an `extension.toml`. The file is loaded as the editor loads `main.mevl`, its uses found in the extension's folder, with the stage `mide ext test` plays behind every `mide.*` it calls, and as the author's own tests it is also given `std.file` and `std.console.read` to read its fixtures. It ends 1 when the program fails.

`mide ext lsp` is a language server for mevl over stdin and stdout that knows `mide.*`, for whatever editor an extension is written in.

CI, in `.github/workflows/ci.yml`, runs on a pull request and when started by hand. It takes the release of mide that `MIDE_VERSION` names, and checks that the extension loads, its program compiled against that mide's declarations, that each sample in `test/` colors as its `.paint` says, that each test does what its `.out` says, and, when there is a `test/unit/all.mevl`, that `mide ext run` runs it clean. Move the version up, and `mide` in the manifest with it, when the extension takes up what a newer release brings.

## Releasing

A tag, `v` and the version in `extension.toml`, is a release, as `v0.1.0`. There is nothing to build: the index pins the tag's commit and the hash of its files, and mide fetches the source at that commit. Every file but `.github/`, `test/`, `.gitignore` and `.gitattributes` is installed.

## Getting listed

The index is [briar-systems/mide-ext](https://github.com/briar-systems/mide-ext), which mide reads by default. An extension is listed by a pull request there adding `index/<account>/<name>.toml`, which its `tool/add.sh` writes from your repository at its newest release tag:

```
tool/add.sh https://github.com/you/mide-ext-thing
```

A maintainer reads every new entry, and every change to an entry's source, before it merges. Once listed, the index looks for a later release tag of every entry each hour and opens a pull request pinning it, which merges by itself once its CI passes, as long as it comes from the same source and lists no program the entry did not list before. One that adds a program waits for a maintainer.

## License

MIT, see `LICENSE`. An extension made from this template is yours to license as you like.
