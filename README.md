![Workspace Manager — Windows 11, planning stage](assets/header.svg)

A Windows 11 tray app for running scheduled scripts without interrupting the app you're using.

**Status · Planning**  
This repository documents the initial design. There is no executable or installer yet.

## The problem

A backup script runs every 15 minutes. Even with a hidden-window flag, a console can flash on screen and take focus from a full-screen presentation. The backup succeeds, but the interruption keeps happening.

Workspace Manager will give you one place to schedule that backup, check its last result and investigate a failure without keeping a terminal open.

## Planned workflow

| From the tray | What you can do |
| --- | --- |
| **Schedule** | Pick a script, set its working directory and choose when it runs. |
| **Run** | Start it on demand or let Windows run it on schedule. |
| **Inspect** | See the last exit code, elapsed time and next scheduled run. |
| **Adjust** | Pause a task, change its schedule or prevent overlapping runs. |

## Design

Windows Task Scheduler will own the schedule. Closing the tray app should leave scheduled jobs running.

- **Tray app** — a C# and Windows Forms interface for tasks you explicitly add.
- **Runner** — a separate process that starts scripts without creating a console, waits for completion and reports the exit code.
- **Shared library** — common settings and a local run history for both components.

## First milestone

Run a scheduled PowerShell script while another app is in full screen. Verify that focus stays put, the task still runs with the tray app closed and a failed script returns the correct exit code.
