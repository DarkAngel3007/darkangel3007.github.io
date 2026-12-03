+++
title = "Fuzzing (ffuf)"
date = 2026-11-26T12:00:00+00:00
draft = false
weight = 40
tags = ["cheatsheet", "reference"]
categories = ["HTB"]
summary = "Fuzzing a value inside a captured request with ffuf, and filtering the noise."
ShowToc = true
+++

## ffuf — fuzzing a value inside a captured request

Save the request from Burp to a file, put `FUZZ` where the value goes, then:
```bash
ffuf -request req.txt -request-proto http -w <(seq 0 65535) -fs <baseline_size>
```
- **Don't** also pass `-u` with `-request` — the URL/Host come from the file; `-u` conflicts.
- `-request-proto http` — default is **https**; set it for plain http.
- `FUZZ` must literally appear in the request file or nothing gets fuzzed.
- Always filter: baseline one "miss" response first, then `-fs <size>` (or `-fw`/`-fc`).
  If `-fw 1` nukes everything, the filter's wrong — measure the real miss size and use `-fs`.

**Triage `-o out.json -of json` with jq** — find the junk size, then show only what differs:
```bash
jq -r '.results[].length' out.json | sort | uniq -c | sort -rn | head
jq -r '.results[] | select(.length != 4521) | "\(.status) \(.length) \(.input.FUZZ)"' out.json
```
(More jq on the text-processing page.)
