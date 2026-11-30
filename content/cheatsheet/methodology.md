+++
title = "Methodology"
date = 2026-11-26T12:00:00+00:00
draft = false
weight = 90
tags = ["cheatsheet", "reference"]
categories = ["HTB"]
summary = "How to debug a failed step — method, not commands."
ShowToc = true
+++

## Debugging a failed step (method, not a command)

When a step fails, **isolate one variable and prove the mechanism with known-good input first.**
e.g. file-read/SSRF giving 404? Point it at something you *know* exists (serve your own file, read it back) to confirm the primitive works, *then* attack the real target. Saves hours of guessing which part is broken.
