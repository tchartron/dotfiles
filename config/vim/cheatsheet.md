# Vim cheat sheet

Day-to-day memo: my custom keys, the fugitive workflow, and the habits that
make Vim feel natural. Preview it in Vim with `<Space>m`.

`<Space>` is the leader key. Everything marked *(macOS)* needs the LSP/ALE
layer and does nothing on a server. Anything not listed here is stock Vim.

---

## 1. My custom keybindings

### Find, open, navigate

| Keys | Action |
| --- | --- |
| `<Space>f` | Fuzzy file finder (ignored files such as `vendor/` included) |
| `<Space>/` | Live ripgrep over the project (ignored files included) |
| `<Space>b` | Open buffers |
| `<Space>o` | Outline of the current file (ctags) |
| `<Space>s` | Symbol search: class / function name across the project *(macOS)* |
| `<Space>e` | Explorer sidebar on the current file, with git markers (again to close) |
| `<Space><Tab>` | Previous file; again to come back |
| `-` | Open the parent directory (vinegar); `-` again goes up |
| `<Space><Space>` | Clear search highlighting |
| `<Space>m` | Preview the Markdown file, rendered (glow) |

Inside an fzf list: type to filter, `Ctrl-J/K` to move, `Enter` opens,
`Ctrl-T` / `Ctrl-X` / `Ctrl-V` open in a tab / split / vsplit, `Tab` marks
several results then `Enter` sends them to the **quickfix list**.

Other fzf commands (type with `:`): `:History` (recent files), `:GFiles?`
(changed files), `:Lines`, `:BLines`, `:Commits`, `:BCommits`, `:Commands`,
`:Maps`, `:Helptags`.

In the explorer sidebar: `<CR>` open, `t` / `s` / `i` open in
tab / vsplit / split, `m` menu (add, move, delete), `I` show/hide dotfiles, `?`
all keys. `<Space>f`, `<Space>/` and `<Space>b` also work there. Without the
plugin (server) the sidebar is netrw.

### Code intelligence *(macOS)*

| Keys | Action |
| --- | --- |
| `gd` | Go to definition. `Ctrl-O` goes back |
| `gr` | Find references |
| `K` | Hover documentation |
| `<Space>rn` | Rename (PHP: Intelephense needs a licence, use `:Rg` + `:cdo`) |
| `<Space>ca` | Code action |
| `<Space>d` | Full error message |
| `]d` / `[d` | Next / previous diagnostic |
| `<Space>F` | Fix / format now (prettier) |
| `Tab` / `Shift-Tab` | Walk the completion menu; `Enter` accepts the selected item |

### Git

| Keys | Action |
| --- | --- |
| `<Space>gs` | Status window (the fugitive hub, see section 2) |
| `<Space>gd` | Side-by-side diff of the current file |
| `<Space>gb` | Blame |
| `<Space>gl` | Log graph |
| `]c` / `[c` | Next / previous hunk |
| `<Space>hs` | Stage the hunk under the cursor |
| `<Space>hp` | Preview the hunk (what changed) |
| `<Space>hu` | Undo the hunk (**discards your edit**, see section 3) |
| `ic` / `ac` | Hunk text objects (`dic` deletes a hunk's lines) |
| `gq` | Close a Git view (status, log, show, blame) |

### Copy

| Keys | Action |
| --- | --- |
| `<Space>yp` | Copy the file path, relative to the working directory |
| `<Space>yP` | Copy the absolute file path |

### Terminal

Bundled with Vim, so it works on a server too. One shell, in a split at the
bottom. Hiding it keeps the session (and anything running in it) alive.

| Keys | Action |
| --- | --- |
| `<Space>t` | Show / hide the shell; the same session comes back |
| `Ctrl-W t` | Same, typed from inside the shell |
| `Ctrl-W N` | Normal mode in the shell: scroll, `/` search, yank. `i` types again |
| `Ctrl-W h/j/k/l` | Move to another window (all `Ctrl-W` keys work in the shell) |
| `Ctrl-W .` | Send a real `Ctrl-W` to the shell (e.g. zsh delete-word) |
| `Ctrl-D` | Exit the shell for good; the next `<Space>t` starts a new one |

Quitting Vim ends a shell that sits at its prompt. If something runs in it
(server, build), `:q` refuses with `E947`: bring the shell back with
`<Space>t` and stop the job. Run one command without the shell: `:term make`,
or `:!make` for a quick one.

### Plugin keys you won't find on a fresh box

| Plugin | Keys |
| --- | --- |
| unimpaired | `]q` `[q` quickfix, `]b` `[b` buffers, `]f` `[f` files, `]<Space>` `[<Space>` add blank line, `]e` `[e` move line, `yow` toggle wrap, `yon` numbers, `yoh` highlight, `yol` list chars |
| surround | `ysiw"` surround word, `cs"'` change quotes, `ds"` delete quotes, `S"` in visual |
| repeat | Makes `.` repeat surround / unimpaired actions |
| eunuch | `:Rename` `:Move` `:Delete` `:Mkdir` `:Chmod` `:SudoWrite` |
| bundled | `gc` / `gcc` comment, `%` jumps between tags/keywords (matchit), `gx` opens the link |

---

## 2. Fugitive workflow

### The daily loop

1. `<Space>gs` opens the status window.
2. Move on a file and press:

   | Key | Action |
   | --- | --- |
   | `s` / `u` / `-` | Stage / unstage / toggle |
   | `=` | Show the diff inline, under the file |
   | `dd` | Side-by-side diff |
   | `I` | Stage by chunks (`git add -p`) |
   | `X` | Discard the change (the undo command is echoed) |
   | `<CR>` | Open the file |
   | `U` | Unstage everything |

3. `cc` commit: write the message, `:wq` to commit, `:q!` to abort.
   `ca` amends, `ce` amends without editing the message.
4. `:Git push` / `:Git pull`.
5. `gq` closes the status window.

`g?` in any fugitive buffer shows every key available there.

Other commands worth knowing: `:Git stash`, `:Git diff --staged`,
`:Git log -p %` (history of the current file), `:Gread` (restore the file from
the index, like a checkout of this file), `:Gwrite` (save and stage).

### Blame

`<Space>gb` opens a scroll-bound pane on the left with the author and commit of
each line.

| Key | Action |
| --- | --- |
| `<CR>` | Close blame and open the commit that added this line, **in the current window** |
| `o` | Open the commit in a horizontal split (blame stays) |
| `O` | Open the commit in a new tab |
| `p` | Preview the commit in the preview window |
| `-` | Reblame at that commit (who changed it before) |
| `gq` | Close blame, back to the file |

### Getting back

Fugitive opens a commit **in the window you are in**, replacing what was there,
so go back the same way you would after `gd`:

- **`Ctrl-O`**: back in the jump history. This is the main one. After blame
  `<CR>` it returns to your file; after log `<CR>` it returns to the log.
  `Ctrl-I` goes forward again.
- **`Ctrl-^`**: toggle between the last two buffers.
- **`gq`**: close a log / show output (`:bdelete`).
- **`:q`**: close the window, when the commit was opened in a split.

Easiest habit: press **`o`** instead of `<CR>`. The commit opens in a new split,
the blame or log stays untouched, and `:q` (or `Ctrl-W c`) closes the commit.

In the log (`<Space>gl`), `<CR>` on a commit opens it; inside the commit, `<CR>`
on a file opens that file as it was in that commit, and `<CR>` on a diff line
jumps to it. `Ctrl-O` steps back through all of that.

### Diff split (`<Space>gd`)

Left is the index version, right is your file. `]c` / `[c` move between
changes. `do` (diff obtain) pulls the change from the other side, `dp` (diff
put) pushes it. Close the `fugitive://` side with `Ctrl-W c`, then `:diffoff` if
the other window stays in diff mode.

---

## 3. Hunks (gitgutter)

A **hunk** is one contiguous block of changed lines in a diff: the part
starting with `@@ -10,3 +10,4 @@`. A file with edits in three places has three
hunks. The sign column shows them: green `+` added, yellow `~` modified,
red `_` deleted.

Gitgutter compares your buffer with the **index** (what is staged). So:

- `]c` / `[c` jump from hunk to hunk. Review your own work with them before a
  commit.
- `<Space>hp` shows the hunk's old lines versus the new ones, without leaving
  the file.
- `<Space>hs` stages only that hunk. The marker disappears because the index
  now matches. Use it to split one file's edits into two commits: stage the
  hunks that belong together, `cc`, then stage the rest.
- `<Space>hu` reverts that hunk to the index version, i.e. **throws away your
  edit** there. It is an ordinary buffer change, so `u` brings it back as long as
  you have not closed Vim.

Same thing as `git add -p` / `git checkout -p`, one block at a time, from the
spot where you are editing. In the fugitive status window the equivalents are
`I` (stage by chunk) and `X` (discard).

---

## 4. Getting fluent in Vim

### Habits

1. **Operator + motion.** `d`, `c`, `y` combine with a motion or text object:
   `ciw` change word, `ci"` change inside quotes, `dap` delete paragraph,
   `yit` yank inside a tag, `>ip` indent paragraph. Learn grammar, not commands.
2. **Stay in normal mode.** Go into insert to type, leave right after (`Esc` or
   `Ctrl-[`). Moving in insert mode is a smell.
3. **`.` repeats the last change.** Change something, move with `n` / `*` /
   `;`, press `.`. Prefer it to macros for most edits.
4. **Never press a key more than 3 times.** Use `w b e`, `f{char}` `t{char}`
   with `;` `,`, `{` `}`, `%`, `H M L`, `Ctrl-D` / `Ctrl-U`, or search with `/`.
   The relative line numbers exist for `5j`, `12k`, `d7j`.
5. **`*` and `#`** search the word under the cursor; `n` / `N` repeat.
6. **Jump list:** `Ctrl-O` back, `Ctrl-I` forward. Works after `gd`, search,
   fugitive, anything.
7. **Marks and registers:** `ma` then `` `a `` to return; `"ayy` / `"ap` to use
   register `a`; `:reg` lists them. `"0p` pastes the last yank even after a
   delete.
8. **Visual mode is for selecting, then act.** `V` lines, `v` chars,
   `Ctrl-V` block (edit many lines at once with `I` / `A`).
9. **Macros:** `qq` record, `q` stop, `@q` replay, `@@` again, `5@q` five times.
10. **Substitute:** `:%s/old/new/gc` (confirm each). `:s` on a visual selection
    limits it to those lines.
11. **Project-wide edit:** `<Space>/`, `Tab` to mark, `Enter` to fill quickfix,
    then `:cdo s/old/new/g | update`.
12. **Undo tree:** `u` undo, `Ctrl-R` redo, `:earlier 10m` goes back in time
    (persistent undo is on, it survives closing the file).
13. **Splits and tabs:** `Ctrl-W s/v` split, `Ctrl-W h/j/k/l` move,
    `Ctrl-W c` close, `Ctrl-W o` keep only this one, `Ctrl-W =` equalize.
14. **Help is good:** `:help <topic>`, `Ctrl-]` follows a link, `Ctrl-O` goes
    back. `:help text-objects`, `:help motion.txt`, `:help index`.

### How to practise

- **Disable the mouse for a week:** `:set mouse=` (and no arrow keys).
- **One new thing per day**, not ten. Write it here if it is worth keeping.
- Run **`vimtutor`** once, then again a month later.
- When you do something slowly (repeating keys, arrows, retyping), stop and ask
  "what is the Vim way?" Search `:help`, or look it up, then use it three times
  that day.
- Keep your config small. The stock keys work on every server you will ever SSH
  into, so every custom key you add is one you must unlearn there.

### Quick stock reference

| Keys | Action |
| --- | --- |
| `w` `b` `e` `0` `^` `$` | Word forward / back / end, line start / first char / end |
| `gg` `G` `{n}G` | Top / bottom / line n |
| `f{c}` `t{c}` `;` `,` | Jump to / before a char, repeat / reverse |
| `%` | Matching bracket |
| `o` `O` | New line below / above, in insert mode |
| `A` `I` | Append at end / insert at start of line |
| `cw` `cc` `C` | Change word / line / to end of line |
| `dd` `D` `x` | Delete line / to end of line / char |
| `yy` `p` `P` | Yank line, paste after / before |
| `u` `Ctrl-R` | Undo / redo |
| `~` `gU` `gu` | Toggle case, upper, lower (`gUiw`) |
| `>` `<` `=` | Indent, outdent, auto-indent (`>>`, `=ap`) |
| `zz` `zt` `zb` | Center / top / bottom the cursor line |
| `zo` `zc` `za` | Open / close / toggle fold |
| `:w` `:q` `:wq` `:q!` | Write / quit / both / quit without saving |
| `:e file` `:bd` `Ctrl-^` | Open file, delete buffer, toggle last buffer |
