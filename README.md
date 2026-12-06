# SigmaOS-task-automation

Task automation — systemd .path units: run commands on file/dir change.

- **Category:** System
- **Kind:** system_tool
- **Language:** Bash

## Usage

```sh
sigmaos-automate create mytask ~/Downloads '/usr/local/bin/on-download.sh'
sigmaos-automate list
```

## See Also

- `sigmaos-timer` — scheduled (time-based) tasks
- `sigmaos-cron` — crontab scheduling
