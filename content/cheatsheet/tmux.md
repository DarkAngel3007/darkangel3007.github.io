+++
title = "tmux"
date = 2026-11-26T12:00:00+00:00
draft = false
weight = 20
tags = ["cheatsheet", "reference"]
categories = ["HTB"]
summary = "Sessions, windows, panes, copy-mode scrollback and scripting layouts."
ShowToc = true
+++

## tmux — sessions, windows, panes, scrollback

`prefix` = the tmux prefix key (default `Ctrl-b`; many configs remap it). Press prefix, release, then the key.
All bindings below are tmux defaults.

```text
# sessions
tmux new -s htb        new named session        prefix d     detach (shells keep running)
tmux attach -t htb     reattach                 tmux ls      list sessions
prefix $               rename session           prefix s     session/window tree picker

# windows (tabs)
prefix c   new          prefix ,   rename       prefix n / p   next / prev
prefix 0-9 jump to N    prefix w   list/pick    prefix l       last window
prefix &   kill window

# panes (splits)
prefix %   split left|right          prefix "   split top/bottom
prefix <arrow>   move focus          prefix ;   last pane        prefix q   show numbers, press digit
prefix z   zoom pane / unzoom        prefix x   kill pane        prefix { / }   swap panes
prefix Ctrl-<arrow>   resize         prefix space   cycle layouts
prefix !   break pane out to its own window
prefix :join-pane -h -s <win>        pull a window back in as a pane (-h side by side; default -v = stacked)
prefix :select-layout even-horizontal   rearrange in place: side by side (even-vertical = stacked)
```
- **tmux's naming is inverted from how people say it:** `-h` = panes **side by side** (vertical divider), `-v` = **stacked** (the default for `split-window` and `join-pane`).
- `prefix Ctrl-<arrow>` moves the **shared border** in the arrow's direction, whichever pane you're in. After the prefix you can keep tapping it (repeat window ~0.5s).
- `prefix :` is a prompt for **any tmux command, minus the word `tmux`** — the same lines you'd put in `~/.tmux.conf`. Up-arrow recalls the last one.

### Copy mode (scrollback without the mouse)
```text
prefix [          enter copy mode (vi keys need: setw -g mode-keys vi)    q  quit
?word  Enter      search UP — the cursor starts at the bottom, so ? is what you want; / searches DOWN; n = next
F/  t:  w  e      vi motions to place the cursor: back to '/', up-to-before ':', word hops — faster than arrows
Space … Enter     start selection … copy                                 prefix ]  paste
```
- Search is case-sensitive. `Space` straight after a search selects just one character — move to the start first.
- Grab a **quoted value** (e.g. a password): `?bind_pw Enter  f" l  Space  t"  Enter` — anchor on the quotes; counting `w` hops breaks when the value is full of `@#!` (word-separators).

### Driving several panes / scripting
```bash
prefix :setw synchronize-panes on      # type once, runs in EVERY pane of the window (several hosts at once) — then: off
tmux send-keys -t %3 'id' Enter        # type into another pane from the CLI (pane ids: tmux list-panes)
tmux capture-pane -p -S - > pane.txt   # dump a pane's entire scrollback to a file (notes / writeups)
tmux capture-pane -p -S -50 > pane.txt # last 50 lines of history + the visible screen
tmux capture-pane -p -S -50 -E -1 > pane.txt   # ... history only (stop just above the screen)
tmux capture-pane -t %3 -pJS - > pane.txt   # ... of ANOTHER pane, with wrapped lines re-joined (-J) — long hashes/tokens stay whole
tmux list-panes -F '#{pane_index} #{pane_id} #{pane_active}'   # index (position, shifts) vs %id (permanent) — script with the %id

# capture-pane takes no filename: without -p it fills a paste buffer → -p (stdout) + > file.
#   -S sign matters: -S -50 = 50 lines BACK into history · -S 50 = line 50 of the VISIBLE screen (usually off the bottom → empty) · -S - = from the very start.
# send-keys: 'quoted text' is typed literally; Enter / C-c / Escape are key NAMES. Single-quote anything with spaces or $.
# synchronize-panes danger: C-c and every keystroke go to ALL panes — easy to kill your listener or run target cmds locally.
#   turn it OFF from the prefix : prompt, not by typing `tmux setw … off` in a shell — that line gets mirrored into every pane too.

# build a layout non-interactively: listener on the left, working shell on the right
tmux new-session -d -s work; tmux split-window -h -t work; tmux send-keys -t work.0 'nc -lvnp 4444' Enter
```

### `~/.tmux.conf` basics
```bash
set -g mouse on                  # click panes, drag borders, wheel-scroll
setw -g mode-keys vi             # vi keys in copy mode
set -g history-limit 100000      # much longer scrollback
# reload without restarting:  prefix :source-file ~/.tmux.conf
```
