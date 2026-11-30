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
prefix :join-pane -s <win>           pull a window back in as a pane
```

### Copy mode (scrollback without the mouse)
```text
prefix [          enter copy mode (vi keys need: setw -g mode-keys vi)    q  quit
?word  Enter      search UP — the cursor starts at the bottom, so ? is what you want; / searches DOWN; n = next
F/  t:  w  e      vi motions to place the cursor: back to '/', up-to-before ':', word hops — faster than arrows
Space … Enter     start selection … copy                                 prefix ]  paste
```
- Search is case-sensitive. `Space` straight after a search selects just one character — move to the start first.

### Driving several panes / scripting
```bash
prefix :setw synchronize-panes on      # type once, runs in EVERY pane of the window (several hosts at once) — then: off
tmux send-keys -t %3 'id' Enter        # type into another pane from the CLI (pane ids: tmux list-panes)
tmux capture-pane -p -S - > pane.txt   # dump a pane's entire scrollback to a file (notes / writeups)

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
