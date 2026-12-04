+++
title = "vi / vim"
date = 2026-11-26T12:00:00+00:00
draft = false
weight = 30
tags = ["cheatsheet", "reference"]
categories = ["HTB"]
summary = "Editing fast on a target: motions, operators + text objects, bulk edits."
ShowToc = true
+++

## vi / vim — edit fast on a target

**Modes:** Normal (start here; commands) · Insert (`i` `a` `o`) · Command-line (`:`) · Visual (`v` / `V` / `Ctrl-v`).
**`Esc` always gets you back to Normal.** Stuck? `Esc`, then `:q!` quits without saving.

```text
# move
h j k l          left / down / up / right       w / b       word forward / back
0 / $            line start / end               gg / G      file start / end
:42              go to line 42                  %           jump to matching bracket
/text  n / N     search forward, next / prev    Ctrl-o / Ctrl-i   jump back / forward

# insert
i / a            before / after cursor          o / O       new line below / above
A / I            end / start of line

# delete / change / copy      (c = delete, then drop into Insert)
x                char             dw / cw     word           dd / cc     whole line
D / C            to end of line   yy          yank line      p / P       paste after / before
u / Ctrl-r       undo / redo      .           repeat last change

# save / quit
:w   save        :wq or ZZ   save + quit        :q!   quit, discard changes
:%s/old/new/g    replace everywhere (escape dots: :%s/\.htb/.local/g)
```

### Speaking edits: operator + count + text object
```text
3dd   d2w   c3w   5j            counts multiply any motion/operator
ciw   ci"   ci(   cit           change inside word / quotes / parens / HTML tag — cursor ANYWHERE inside
diw   da"   di{   dap           same objects with d (i = inside, a = around incl. delimiters/space)
ma  then  `a                    set mark a, jump back to it
"ayy  "ap   "0p                 yank into register a, paste it; "0 = last yank (survives deletes)
```

### Bulk edits
```text
qa … q   @a   10@a   @@         record macro into a, replay, replay 10x, repeat last
Ctrl-v  select column  I# Esc   visual block: insert "# " on every selected line (type the SPACE too) (also A, d, r)
                                I = In front of the block's LEFT edge · A = After its RIGHT edge. Text shows on line 1 only until Esc.
                                Don't arrow-key around inside the block insert — it can cancel the copy to the other lines.
Ctrl-v  jjj  $A@x.htb Esc      append to the END of every line, even ragged lengths ($ first, or A pads to one column)
:g/TODO/d                       delete every line matching a pattern
:g/pat/normal @a                run macro a on every matching line
:%!sort      :%!jq .            filter the whole buffer through a shell command (u to undo)
:r !id                          insert a command's output into the file
:sort u                         sort lines and drop duplicates
```
