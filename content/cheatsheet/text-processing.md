+++
title = "Text processing (terminal-fu)"
date = 2026-11-26T12:00:00+00:00
draft = false
weight = 10
tags = ["cheatsheet", "reference"]
categories = ["HTB"]
summary = "cut, awk, sed, grep -oP, sort/uniq — pulling clean lists out of messy tool output."
ShowToc = true
+++

## Text processing / field extraction

**The recurring task: "pull just column X out of this messy output into a clean list."**
Mental model — pick the tool by how the data is split:
- fields split by a **single char** (`:`, `,`, `\`, `/`) → `cut -d'<char>' -f<N>`
- fields split by **whitespace** (any run of spaces/tabs) → `awk '{print $N}'`
- need to **match a pattern inside a line** and grab part of it → `sed -E 's/.../.../' ` or `grep -oP`
- keep only lines that match / don't match → `grep` / `grep -v`

### cut — single-delimiter columns
```bash
cut -d':' -f1 /etc/passwd            # usernames (passwd is colon-separated)
cut -d':' -f1,3,7 /etc/passwd        # fields 1,3,7
cut -d',' -f2 data.csv               # 2nd CSV column
cut -d'\' -f2   # split on a backslash (one backslash; in '' no escaping needed)
cut -d',' -f2,4 --output-delimiter=':' creds.csv | tail -n +2   # user:pass, header dropped — pick fields AND rejoin with a new char
```
- `cut` splits on a **literal single char** and treats each one as a boundary (two `::` = an empty field). It does NOT collapse repeated spaces — for whitespace use awk.

### awk — whitespace columns + logic
```bash
awk '{print $2}'                     # 2nd whitespace field ($0 = whole line, NF = field count)
awk '{print $1, $3}'                 # comma in print = space between them
awk -F':' '{print $1}' /etc/passwd   # set a different delimiter with -F
awk -F'\t' '{print $2}'              # tab-separated
awk '/SidTypeUser/ {print $2}'       # only lines matching a pattern, then extract
awk -F: '$3 >= 1000 {print $1}' /etc/passwd   # condition on a field (real users)
awk '{print $NF}'                    # last field, whatever the count
```
- **Always single-quote the program** (`awk '{print $2}'`) — double quotes let the shell eat `$2`.
- awk collapses runs of whitespace automatically, so `$2` is robust to extra spaces.

### awk arrays — count / sum / dedupe across lines
```bash
awk '!seen[$1]++ {print $1}' access.log                          # unique IPs, FIRST-SEEN order (no sort)
awk '(/"POST / || /" 500( |$)/) && !seen[$1]++ {print $1}' access.log   # unique IPs that POSTed OR got a 500 — one awk, no grep|sort|uniq
awk '{c[$9]++} END {for (s in c) print c[s], s}' access.log | sort -rn     # count per status code
awk '{b[$1]+=$10} END {for (ip in b) print b[ip], ip}' access.log | sort -rn  # total bytes per IP
```
- Shape: `{ arr[GROUP-BY] OP }  END { for (k in arr) print arr[k], k }` — main block fills the notebook, `END` reads it.
- `$9` = a column of the **current line**; the array persists. In `END` there is no current line — `$1` there is just the last line's leftover. Print `k`, not `$1`.
- `++` adds 1; `+= $10` adds that field. `x + $10` on its own computes and **throws the result away**.
- `!seen[k]++` is a *filter* (true only on first sight) — drop it when you want to count every line.
- A bare `/re/` already tests the whole line — `$0 ~ /re/` is just the long form. `&&` binds tighter than `||`, so bracket the or-part: `(A || B) && !seen[$1]++`.
- `for (k in arr)` prints in **hash order**, not file order — `!seen[...]++` keeps the order and needs no `END`.
- Don't trust `$NF` to be the status code if lines can carry trailing junk — anchor it instead (`/" 500( |$)/` = right after the closing quote).

### awk — pass values in, quoted fields, two-file joins
```bash
awk -v ip=10.10.14.23 '$1==ip && $9>=400 {print $9, $7}' access.log   # shell value -> awk var (no $ inside awk)
awk -F'"' '{c[$6]++} END {for (u in c) print c[u], u}' access.log | sort -rn   # tally User-Agents (split on quotes)
awk -F: 'NR==FNR {c[$1]; next} /:::$/ && $4 in c {print $1}' cracked.txt secretsdump.txt   # who did I crack?
```
- `-v` only **defines** the variable — you still have to **use** it in the condition. Sanity-check by counting output lines.
- `-F'"'` turns each quoted chunk into one field. Line ends in `"` → `$NF` is empty, so the UA is also `$(NF-1)`.
- **Join skeleton:** `NR==FNR { load file 1; next }  test { act on file 2 }`. `NR` counts across all input, `FNR` resets per file, so `NR==FNR` is only true while reading file 1. `next` stops file-1 lines falling through.
- `arr[k]` alone creates the key (a set). Membership is **`KEY in ARRAY`** — key from *this* line, array = your lookup set.
- Filter on what a real line **looks like** (`/:::$/`), not on line numbers — headers and footer sections move.
- `sub(/.*\\/, "", $1)` = sed's `s///` on just one field (here: strip `DOMAIN\`). `-v OFS=:` makes `print a, b` join with `:`.

### sed — substitute / extract with regex
```bash
sed 's/old/new/g'                    # replace all
sed -E 's/.*\(([^)]+)\).*/\1/'       # capture text inside parentheses (\1 = group 1)
sed -n '5,10p'                       # print only lines 5-10
sed 's/^[0-9]*: //'                  # strip a leading "1104: " prefix
sed 's/DOMAIN\\//'                   # drop a DOMAIN\ prefix (\\ = one backslash in sed)
```
- **Extract-with-sed skeleton:** `s/ JUNK1 ( KEEP ) JUNK2 /\1/` — the pattern must match the **whole line**; anything it doesn't match survives into the output.
  ```bash
  echo 'MANAGER\Raven (SidTypeUser)' | sed -E 's/[A-Z]+\\([A-Za-z]+).*/\1/'   # -> Raven
  echo 'MANAGER\Raven (SidTypeUser)' | sed -E 's/.*\\([^ ]+).*/\1/'          # same, domain-agnostic
  ```
- In `-E` mode `( )` = **group**, `\( \)` = **literal** paren (plain `sed` without `-E` is the reverse). "invalid reference \1" = you escaped your group away.
- `\\` = literal backslash. A `/` right after it **closes the pattern** → "unknown option to `s'".

### grep — filter, and extract with -oP
```bash
grep PATTERN file                    # pattern FIRST, file SECOND (no cat needed!)
#   grep hanging? you gave a pattern but no file → it's waiting on stdin. Ctrl-C, check arg order.
grep SidTypeUser                     # keep matching lines
grep -v '\$'                         # drop lines containing $ (e.g. machine accounts)
grep -i foo                          # case-insensitive
grep '/bin/bash$'                    # ends with ...   ($ = end anchor, ^ = start anchor)
grep '\.sh$'                         # files ending in .sh — ESCAPE the dot (. = any char), $ = end
grep -oP '(?<=\()\w+(?=\))'          # print ONLY text inside ( ) — Perl lookarounds (?<=)(?=)
grep -oP '(?<=\\)\S+(?= \(SidTypeUser\))'   # lookupsid -> usernames, users only, ONE command
#   lookarounds must sit RIGHT NEXT TO the match — put the whole gap (" (SidType...") inside (?=...)
#   \w = [A-Za-z0-9_] — it drops the $ in SVC_SQL$. Use \S+ ("up to the next space") for names.
grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}'   # extract IPs (group+{3} repeat)
grep -oE '[A-Za-z0-9._-]+@[A-Za-z0-9.-]+' # extract emails
#   a char class matches ONE char — add +/*/{n} for a run: [a-z] -> [a-z]+
#   always single-quote the regex so the shell doesn't eat $ \ * 
# find files by extension on a box:
find / -name '*.sh' 2>/dev/null      # or: ls -la | grep '\.sh$'
```

### sort / uniq / wc / tr
```bash
sort -u                              # sort + dedupe
sort | uniq -c | sort -rn            # count occurrences, most common first
wc -l                                # count lines
tr 'A-Z' 'a-z' < users.txt > users_lower.txt   # lowercase (case matters for pw sprays!)
tr -d '\r'                           # strip carriage returns from Windows output
tr -s ' '                            # squeeze repeated spaces into one
```

### Worked recipes (the ones that keep coming up)
```bash
# lookupsid output: "1104: DOMAIN\Name (SidTypeUser)"  ->  clean username list
lookupsid.py anonymous@$DOMAIN | grep SidTypeUser | awk '{print $2}' | cut -d'\' -f2 > users.txt
#   grep -> only user objects | awk $2 -> DOMAIN\Name (field 2) | cut -> strip DOMAIN\
#   one-command version: grep -oP '(?<=\\)\S+(?= \(SidTypeUser\))'

# cracked NT hashes + secretsdump -> user:pass, appended to my creds file (pure awk)
hashcat -m 1000 nt.hashes --show > cracked.txt          # hash:plaintext
awk -F: -v OFS=: 'NR==FNR {c[$1]=substr($0,34); next}
  /:::$/ && $4 in c {sub(/.*\\/, "", $1); print $1, c[$4]}' cracked.txt secretsdump.txt >> creds
#   substr($0,34) = everything after "<32-char hash>:" -> passwords containing ':' survive
#   sub() strips DOMAIN\ from the username only (cut -d'\' on the whole line breaks if a password has a \)
#   several users, same password = reuse -> spray it. Hash 31d6cfe0d16ae931b73c59d7e0c089c0 = EMPTY password.

# nmap greppable: pull just the open-port numbers
grep -oP '\d+/open' scan.gnmap | cut -d/ -f1 | sort -un | paste -sd,   # -> 22,80,445,...

# extract emails / usernames from a page or file
grep -oE '[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+' page.html | sort -u

# CSV: 3rd column, skip the header row
tail -n +2 data.csv | cut -d',' -f3

# build a numeric wordlist (port fuzzing etc.)
seq 0 65535 > ports.txt        # or inline: -w <(seq 0 65535)
```
