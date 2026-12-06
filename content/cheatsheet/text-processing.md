+++
title = "Text processing (terminal-fu)"
date = 2026-11-26T12:00:00+00:00
draft = false
weight = 10
tags = ["cheatsheet", "reference"]
categories = ["HTB"]
summary = "cut, awk, sed, grep -oP, find, sort/uniq, loops/xargs/comm, jq, encodings — pulling clean lists out of messy tool output."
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
- **Quote string literals:** `$1=="rot13"`. Bare `$1==rot13` compares against an (empty, unset) awk **variable** → silently no output.
- Value has spaces in it (`label  several words here`)? Don't list `$2, $3, $4…` — strip the label and print the rest: `sed -n 's/^label *//p'` (or awk `sub(/^label */,""); print`).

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
```bash
awk -F: '/:::$/ {u=$1; sub(/.*\\/, "", u); n[$4]++; who[$4] = who[$4] (who[$4] ? "," : "") u}
  END {for (h in n) if (n[h] > 1) print n[h], h, who[h]}' secretsdump.txt   # password REUSE: count hash user1,user2
```
- **Concatenation = juxtaposition.** awk has no `+` or `.` for strings: `a b` (side by side) joins them. `who[k] = who[k] "," u` appends.
- **Comma only between items:** `(cond ? A : B)` is the ternary. `(who[k] ? "," : "")` adds a comma only once the list already has something in it. Bracket the ternary when you concatenate it.
- Filter in `END` with a normal `if`: `for (h in n) if (n[h] > 1) print …` → only the hashes seen more than once.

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
- **Set vs lookup table:** `c[$1]` only records that the key exists (good for `KEY in c`). `c[$1]=$2` stores a value **per key** → read it back with `c[$4]`. A plain variable (`pass=$2`) holds ONE value — every line overwrites it, so every match prints the last one.
```bash
awk -F: 'NR==FNR {c[$1]=$2; next} /:::$/ && $4 in c && c[$4]!="" {print $1":"c[$4]}' cracked.txt secretsdump.txt   # user:password (drops empty-hash Guest)
```
- **Case-insensitive join:** lowercase the **key only** on both sides (`tolower($1) in en`; jq `ascii_downcase`) and print the original line, so the output keeps its real casing.
- **Joining two command outputs:** feed them in as files with process substitution: `awk '…' <(cmd1) <(cmd2)`. File 1 = the first `<( )`.
- The second-file rule must **exist**. `NR==FNR{…; next}` alone loads file 1 and prints nothing. A bare pattern (`tolower($1) in en`) is a rule whose default action is `print`.
```bash
awk -F: 'NR==FNR {en[$1]; next} tolower($1) in en' \
  <(jq -r '.[] | select(.enabled) | .samaccountname | ascii_downcase' ad_users.json) \
  userpass.txt                                         # keep only cracked creds for ENABLED accounts
```
- `sub(/.*\\/, "", $1)` = sed's `s///` on just one field (here: strip `DOMAIN\`). `-v OFS=:` makes `print a, b` join with `:`.
- `OFS` is a **variable**, not a flag — set it with `-v OFS=:`. `awk -OFS:` silently runs as `-O -F'S:'` (no error, wrong output). For two fields `$1":"$1` is shorter; `awk -F, -v OFS=: '{$1=$1}1'` rewrites a whole CSV as colon-separated.

### sed — substitute / extract with regex
```bash
sed 's/old/new/g'                    # replace all
sed -E 's/.*\(([^)]+)\).*/\1/'       # capture text inside parentheses (\1 = group 1)
sed -n '5,10p'                       # print only lines 5-10
sed 's/^[0-9]*: //'                  # strip a leading "1104: " prefix
sed 's/DOMAIN\\//'                   # drop a DOMAIN\ prefix (\\ = one backslash in sed)
sed -n 's/^rot13 *//p' f.txt        # strip a label (+ any padding spaces) and print ONLY the lines that had it
```
- **Extract-with-sed skeleton:** `s/ JUNK1 ( KEEP ) JUNK2 /\1/` — the pattern must match the **whole line**; anything it doesn't match survives into the output.
  ```bash
  echo 'MANAGER\Raven (SidTypeUser)' | sed -E 's/[A-Z]+\\([A-Za-z]+).*/\1/'   # -> Raven
  echo 'MANAGER\Raven (SidTypeUser)' | sed -E 's/.*\\([^ ]+).*/\1/'          # same, domain-agnostic
  ```
- In `-E` mode `( )` = **group**, `\( \)` = **literal** paren (plain `sed` without `-E` is the reverse). "invalid reference \1" = you escaped your group away.
- `\\` = literal backslash. A `/` right after it **closes the pattern** → "unknown option to `s'".

### sed advanced — ranges, extract-only, delete, in-place, multi-edit
```bash
sed -E '/^[[:space:]]*([#;]|$)/d' app.conf          # strip comments (#/;, even indented) AND blank lines
sed -nE 's/^pass = (.*)/\1/p' app.conf              # extract-only: print JUST the value after "pass = "
sed -nE 's/^bind_pw = "([^"]*)"/\1/p' app.conf      # value from inside quotes, quotes dropped
sed -nE 's/^([^=[:space:]]+)[[:space:]]*=[[:space:]]*"([^"]*)".*/\1: \2/p' .env   # EVERY quoted value, any key/spacing
sed -n '/^-----BEGIN .*PRIVATE KEY-----$/,/^-----END .*PRIVATE KEY-----$/p' dump.txt > id_key && chmod 600 id_key
sed -i.bak 's/^host = .*/host = 10.10.14.23/' app.conf               # edit in place, keep app.conf.bak
sed -i.bak '/^\[database\]/,/^\[/ s/^host = .*/host = 10.10.14.23/' app.conf   # ...only inside [database]
diff -u app.conf.bak app.conf                                         # old first, new second
sed -e 's/.*/&@manager.htb/' -e 's/^/smtp:/' users.txt   # raven -> smtp:raven@manager.htb  (& = whole match)
```
- `-n` = print **nothing** unless told to. `p` does the telling: `'5,10p'` (command) or `s/…/…/p` (flag: print only lines where the substitution matched).
- Extract-only must match the **whole line** (`^…` to `.*`) — `s///` replaces only the matched part, so anything outside leaks through (`# oldpass` kept its `# `). Unanchored `pass = ` also hits commented-out lines.
- A bracket class `[...]` is **one character** — `[[:space:]]*[#;]` is two pieces side by side, never `[[[:space:]]+#;]`. Inside brackets `$` is literal, not end-of-line.
- `^s*$` = zero-or-more letter **s** (works on empty lines by accident, misses whitespace-only ones) — you mean `^[[:space:]]*$`.
- Prefer `[^"]*` over `.*` between delimiters — `.*` is greedy and runs to the **last** quote on the line.
- `/re1/,/re2/` ranges: re-arm for every block; if re2 never matches (truncated dump) it prints to **EOF**. Use full, anchored markers — a stray "BEGIN … END" sentence fools `/BEGIN/,/END/`, and `OPENSSH` misses `RSA` keys.
- `-i.bak` — the suffix must be **glued on**. `-i .bak` = no backup, and `.bak` is read as the script ("unknown command: `.'").
- `-e` edits run in order on each line; `;` inside one script works too. Put an address before any command to scope it.
- **Once you use `-e`, every script needs its own `-e`.** `sed -nE 's/a/b/p' -e 's/c/d/p' f` reads the first script as a **filename** ("can't read s/a/b/p: No such file").
- Junk on both sides: the keeper is a **negated class up to its terminator** (`CN=([^,]+)`), and the tail must be **matched** (`,.*`) or it stays stuck to the result (`svc_ldapCN=Users,…`). Only bracket what you keep: `,.*`, not `,(.*)`.
- Typo watch: `\/1` is a literal `/1`. The backreference is `\1`.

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
grep -oP '(?<=data=)[^& ]+' web.log       # value of a URL query parameter: stops at the next & or space
#   once a negated class bounds the value, DROP the lookahead: [^& ]+(?= HTTP) MISSES ?data=X&page=2
#   \S+ is too greedy for parameters: it swallows "&page=2"
grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}'   # extract IPs (group+{3} repeat)
grep -oE '[A-Za-z0-9._-]+@[A-Za-z0-9.-]+' # extract emails
#   a char class matches ONE char — add +/*/{n} for a run: [a-z] -> [a-z]+
#   always single-quote the regex so the shell doesn't eat $ \ * 
# finding files on a box: see the find section below
```

### find — hunting the filesystem after a foothold
```bash
find / -type f \( -name '*.php' -o -name '.env' -o -name '*.conf' \) 2>/dev/null   # configs; quote globs, \( \) for OR
find / -type f -perm -4000 2>/dev/null                    # SUID        (-2000 = SGID)
find / -type f -perm /6000 -printf '%m %u %p\n' 2>/dev/null | sort -n   # SUID OR SGID, as "mode owner path"
find / \( -path /proc -o -path /sys \) -prune -o -type f -perm -o+w -print 2>/dev/null   # world-writable files, noise pruned
find / -type d -perm -o+w 2>/dev/null                     # writable dirs (uploads/, script dirs)
find / -type f -mtime -1 2>/dev/null                      # changed in the last 24 h   (-mmin -60 = last hour)
find / -type f -newer /etc/hostname 2>/dev/null           # changed since the box was built
find /var/www /opt /home -type f -exec grep -li 'pass' {} + 2>/dev/null   # files whose CONTENTS mention pass
find / -name '.*' ! -name . -type f 2>/dev/null           # hidden files (.bash_history, .env, .git-credentials)
find / -type f -size +1M -path '*backup*' 2>/dev/null     # big backups / dumps
find / -name '*.zip' -print0 2>/dev/null | xargs -0 ls -l # spaces in names survive (-print0 + xargs -0)
```
- Tests are **ANDed** left to right; `-o` is OR. Without parens, `-type f -name A -o -name B` means `(-type f AND A) OR B`. Group with `\( … \)`, which needs escaping and spaces around it.
- Always `2>/dev/null` on a real box: "Permission denied" on every directory you can't read buries the results.
- **`-perm` has three forms:** `-perm -4000` = these bits are set (others may be too), which is usually what you want. `-perm /6000` = **any** of these bits. `-perm 4755` = **exactly** this mode, so a `4750` SUID binary goes missing.
- `-prune` skips a subtree but needs an explicit `-print` at the end; otherwise the pruned path itself gets printed.
- `-exec cmd {} +` runs `cmd` once with many files (fast). `-exec cmd {} \;` runs it once per file. `{}` = the file.
- Plain `find | xargs` splits names on spaces (`old site backup.zip` → three missing files). Use `-print0 | xargs -0`, or skip xargs with `-exec … {} +`.
- What to look for: SUID binaries that aren't standard (custom paths, `vim`/`find`/`python` → GTFOBins), writable scripts that root's crontab runs, recently touched files on an old box, and `.bak`/`.old`/dumps/keys.
- Grepping for `pass` misses `mysql -pS3cret` in `.bash_history`. Read the history files directly.

### sort / uniq / wc / tr
```bash
sort -u                              # sort + dedupe
sort | uniq -c | sort -rn            # count occurrences, most common first
wc -l                                # count lines
tr 'A-Z' 'a-z' < users.txt > users_lower.txt   # lowercase (case matters for pw sprays!)
tr -d '\r'                           # strip carriage returns from Windows output
tr -s ' '                            # squeeze repeated spaces into one
paste -sd,                           # join ALL lines into one: a,b,c,d
paste -d: - -                        # join lines in PAIRS: a:b / c:d   (each - = next line of stdin)
```

### Loops / xargs / comm — one action per line
```bash
while read -r u; do echo "$u:$u"; done < users.txt          # loop over lines (ALWAYS -r; quote "$u")
tail -n +2 creds.csv | while IFS=, read -r id user url pass; do echo "$user / $pass"; done   # split CSV into named vars
while read -r u; do while read -r p; do echo "$u:$p"; done < passwords.txt; done < users.txt   # every user x every pass (11x4=44)
comm -23 <(sort users.txt) <(sort tried.txt)                 # users NOT yet tried (set difference)
seq -f 'http://target.htb/invoice/%g.pdf' 1 10               # numbered URL list (IDOR enumeration)
printf '%s\n' http://target.htb/invoice/{1..10}.pdf          # same with brace expansion ({001..010} keeps zero-padding)
grep -l target.htb data/* | xargs wc -l                      # stdin lines -> ARGUMENTS of one command
grep -l target.htb data/* | xargs -I{} sh -c 'echo "{}: $(grep -c target.htb {})"'   # one run PER line, {} = that line
```
- **FFTP — filter first, then pipe.** Skip the header *before* the loop (`tail -n +2 f | while …`). `… done < f | tail -n +2` hides the header's output, but the body still **ran** on it (a real tool fires a junk login as `username`/`password`).
- Feeding the loop from a pipe? Drop the `< file` after `done` — a redirect beats the pipe and silently brings the header back.
- Loop vs awk: just reshaping text → `awk '{print $1":"$1}'`; running a **command** per line → loop.
- Loop "only does the first line"? Something in the body (classically `ssh`) ate the loop's stdin → `ssh … < /dev/null`.
- `comm` columns: 1 = only in a, 2 = only in b, 3 = both; `-23` hides 2 and 3. Input **must be sorted** ("not in sorted order" = wrong answers) → wrap each file in `<(sort f)`. Flags go first.
- `cmd | wc -l` counts the lines of the **list**, not the files — `xargs` turns the list into arguments.
- Inside `xargs -I{} sh -c '…'`: grep still needs **PATTERN then FILE** (`{}`). No file → reads empty stdin → `0`; `data/*` → every file, every run. Single quotes keep `$( )` from running once in your own shell.
- For a plain per-file count, `grep -c pat files…` already prints `file:count` → `grep -c pat data/* | grep -v ':0$'`.

### jq — slicing JSON (BloodHound, ffuf -o json, nxc --json, APIs)
```bash
jq 'keys' f.json                          # top level: object -> field names | array -> indexes (0,1,2… = "it's a list")
jq '.[0] | keys' users.json               # field names of the FIRST element — learn the shape before querying
jq -r '.[].samaccountname' users.json     # one field from every element, raw (-r = no quotes)
jq -r '.[] | select(.enabled) | .samaccountname' users.json | paste -sd,          # spray list, one line
jq -r '.[] | select(.enabled and (.serviceprincipalname | length > 0))
       | "\(.samaccountname) \(.serviceprincipalname | join(","))"' users.json    # Kerberoastable accounts
jq -r '.[] | select(.description // "" | test("pass"; "i"))
       | "\(.samaccountname): \(.description)"' users.json                       # passwords left in descriptions
jq -r '.results[].length' ffuf.json | sort | uniq -c | sort -rn | head           # ffuf: find the junk-page size
jq -r '.results[] | select(.length != 4521) | "\(.status) \(.length) \(.input.FUZZ)"' ffuf.json   # ffuf: only the real hits
```
- **The pipe drops context.** Each `|` passes on only the last output — after `.samaccountname` you hold a bare string, so `.enabled` is gone ("Cannot index string with string"). **Filter first, then pick:** `.[] | select(…) | .field`.
- Inside `select` after `.results[]` you're already **in one element** — `.length`, not `.results.length`.
- Fields start with a dot. A bare word (`samaccountname`) is a **function call** → "samaccountname/0 is not defined".
- "Cannot index object with number" = top level is an object, not an array → `jq 'keys'` and go in by name (`.results[]`).
- `"\(…)"` interpolation only works **inside a double-quoted jq string**; each `\( )` takes any filter, pipes included.
- jq strings are always `"double"`. A `'` inside the shell's `'…'` closes the shell quote (`join(',')` reaches jq as `join(,)`).
- jq is not the shell: `paste`/`cut` don't exist in there → `join(",")`, `split(":")`, `length`.
- `test()` needs a string; missing fields are `null` → put the default **on the field, before test**: `.x // "" | test(…)`. Only `null` and `false` are falsy — `""` counts as **true**, so `test(…) // ""` keeps everything.
- `A and B` / `or` / `not` (words, not `&&`). Wrap piped sub-conditions in `( )`.
- "unexpected end of file, expecting ';' or ')'" = an unclosed bracket — count `(` vs `)`. Avoid deep nesting by **chaining** filters: `select(.enabled) | select(.description // "" | test("pass"; "i"))`.
- `test(regex; flags)` — flags is a string: `"i"` ignore case, `"x"` extended, `"g"` global.
- Always `-r` when the output feeds another tool — otherwise every line keeps its `"quotes"`.
- ffuf triage: a 403 (`backup`) or 302 (`dev`) is a lead too — don't filter to 200 only. `.git/HEAD` 200 = exposed repo → `git-dumper`.

### Encoding — base64, hex, URL, ROT13, JWT
```bash
awk '$1=="b64"{print $2}' f | base64 -d          # decode standard base64
echo -n admin | base64                          # encode — -n! plain echo adds \n: YWRtaW4= vs YWRtaW4K
echo -n admin | base64 -w0                      # one line, no wrapping (long blobs)
xxd -r -p <<< 6a77745f736563726574               # hex -> text   (-r reverse, -p plain hex, no offsets)
echo -n secret | xxd -p                         # text -> hex
python3 -c 'import sys,urllib.parse;print(urllib.parse.unquote(sys.argv[1]))' "$s"   # URL-decode (%2F -> /)
tr 'A-Za-z' 'N-ZA-Mn-za-m'                      # ROT13 (self-inverse: same command encodes and decodes)
echo "$JWT" | cut -d. -f2 | basenc --base64url -d | jq .   # JWT payload (header.PAYLOAD.signature)
```
- **Recognise it:** only `0-9a-f`, even length → hex. `A-Za-z0-9+/` ending in `=`/`==` → base64. Has `-`/`_`, no padding → base64**url**. Starts `eyJ` → base64 of `{"` (JSON / JWT). `%2F` `%3D` → URL-encoded.
- Base64 ending in `K` (or `Cg==` alone) = a **trailing newline** got encoded — the usual reason a decoded token/password "doesn't work".
- `base64 -d` dying **partway** ("invalid input" after some text) → look at the char where it stopped: `-` or `_` = it's base64url → `basenc --base64url -d` (no basenc: `tr '_-' '/+'`, then pad with `=` to a multiple of 4).
- `tr` ranges must ascend: `N-M` → "reverse collating sequence order". A wrap-around is two ranges: `N-ZA-M`.
- **In a pipeline, read stdin** instead of copying the value into a variable by hand: `… | python3 -c 'import sys,urllib.parse;print(urllib.parse.unquote(sys.stdin.read().strip()))' | base64 -d`. `.strip()` drops the trailing newline.
- Python one-liner shape: `python3 -c '<code>' "$value"` → the value arrives as `sys.argv[1]`. Only the `import` needs a `;` — calls nest: `print(unquote(x))`.
- Worth a shell function in `~/.bashrc`: `urldecode(){ python3 -c 'import sys,urllib.parse;print(urllib.parse.unquote(sys.argv[1]))' "$1"; }`
- JWT header says `HS256` = signed with a shared secret. A leaked secret elsewhere on the box (config, hex blob) means you can sign your own claims.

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

# dump with several private keys -> one file per key (sed can't count; awk can)
awk '/^-----BEGIN .*PRIVATE KEY-----$/{n++; f="key"n}
     f {print > f}
     /^-----END .*PRIVATE KEY-----$/{close(f); f=""}' dump.txt     # -> key1, key2, ... then chmod 600 key*
#   BEGIN sets the filename, f (non-empty = true) writes lines, END closes + clears so junk is skipped
#   regex does nothing? test it alone first: grep -c 'PATTERN' file  (0 = typo — e.g. PRIVATEKEY)

# ini config -> spray-ready user:pass lines (one sed, several -e, then pair the lines)
sed -nE -e 's/^user = (.*)/\1/p' -e 's/^pass = (.*)/\1/p' \
        -e 's/^bind_dn = CN=([^,]+),.*/\1/p' -e 's/^bind_pw = "([^"]*)"/\1/p' app.conf | paste -d: - -
#   -> webapp:W3bApp_DB!2026 / svc_ldap:Ld@pB1nd#99   (relies on file order: user before pass, dn before pw)

# credential leaked in a web log: query param -> URL-decode -> base64
grep -oP '(?<=data=)[^& ]+' web.log \
  | python3 -c 'import sys,urllib.parse;print(urllib.parse.unquote(sys.stdin.read().strip()))' | base64 -d

# nmap greppable: pull just the open-port numbers
grep -oP '\d+/open' scan.gnmap | cut -d/ -f1 | sort -un | paste -sd,   # -> 22,80,445,...

# extract emails / usernames from a page or file
grep -oE '[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+' page.html | sort -u

# CSV: 3rd column, skip the header row
tail -n +2 data.csv | cut -d',' -f3

# build a numeric wordlist (port fuzzing etc.)
seq 0 65535 > ports.txt        # or inline: -w <(seq 0 65535)
```

