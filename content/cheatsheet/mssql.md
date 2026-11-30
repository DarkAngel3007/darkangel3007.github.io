+++
title = "MSSQL"
date = 2026-11-26T12:00:00+00:00
draft = false
weight = 60
tags = ["cheatsheet", "reference"]
categories = ["HTB"]
summary = "mssqlclient, xp_cmdshell vs xp_dirtree, and running DB clients non-interactively."
ShowToc = true
+++

## MSSQL (impacket mssqlclient)

Connect with Windows auth:
```bash
mssqlclient.py $DOMAIN/user:pass@$IP -windows-auth
```
Non-TTY shells break the interactive `SQL>` prompt — if output is blank, run queries one-shot elsewhere, or:
- `enable_xp_cmdshell` then `xp_cmdshell whoami` (needs privilege; often denied)
- **No cmdshell? Read the filesystem instead:** `xp_dirtree C:\inetpub\wwwroot` (lists dirs, no special priv). Files in the IIS web root are then downloadable over HTTP.

If a reverse shell is non-interactive and `mysql>`/`SQL>` gives nothing, run the client non-interactively:
```bash
mysql -u user -p'pass' -e "show databases;"          # MySQL/MariaDB
mysql -u user -p'pass' -e "use db; select * from t;"
```
