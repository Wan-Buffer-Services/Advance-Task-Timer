# Advanced Task Timer

> Start, pause, and finish project task timers from a non-blocking popup — with live visibility on Kanban cards and automatic timesheet entries when the timer ends.

Repository: https://github.com/Wan-Buffer-Services/Advance-Task-Timer.git
Odoo module: `wb_advance_task_timer`

## Overview

**Advanced Task Timer** brings a lightweight, always-available time-tracking timer to Odoo Project. Instead of opening a task to log time, users start a timer from a popup, keep working in any module, and the timer keeps running. When they stop it, a wizard lets them confirm the description and the time is posted to `hr_timesheet` automatically — keeping timesheets accurate without manual entry.

Running timers are surfaced on the Project Kanban view so a manager can see who's working on what at a glance.

## Key Features

- **Popup timer button** in the backend top bar — start a timer from anywhere without leaving the current view.
- **Start Timer wizard** to pick the Project + Task and begin tracking.
- **Per-user enforcement**: starting a new timer automatically stops the user's previously running one (no double-tracking).
- **Live timer chip on Kanban**: tasks with a running timer show the running state on their Kanban card.
- **End-Timer wizard** to confirm duration and a description before the entry is saved.
- **Auto-posts to hr_timesheet** so existing analytic / billing flows just work.
- **Permissions** for who can use the timer (`security/groups.xml`, `security/ir.model.access.csv`).

## Module Info

| | |
|---|---|
| Module | `wb_advance_task_timer` |
| Display name | Advanced Task Timer |
| Category | Project |
| Version | 18.0.1.0.0 |
| License | LGPL-3 |
| Depends on | `web`, `project`, `hr_timesheet` |
| Author / Support | Wan Buffer Services — info@wanbuffer.com |

## Installation

1. Clone into your Odoo addons path:
   ```bash
   git clone https://github.com/Wan-Buffer-Services/Advance-Task-Timer.git
   ```
2. Update apps list and install **Advanced Task Timer**, or via CLI:
   ```bash
   odoo-bin -c <conf> -d <db> -i wb_advance_task_timer
   ```

## Configuration

No mandatory configuration. Grant the timer group to users from **Settings → Users & Companies → Users** if you want to restrict who can use the timer.

## Usage

1. Click the **timer button** in the top bar — the Start Timer popup opens.
2. Pick the **Project** then the **Task** (Task list is filtered by Project), and confirm.
3. The timer runs in the background. Switch screens freely — the task card on the Project Kanban shows the running indicator.
4. Click the timer button again and choose **End Timer** to stop. The End-Timer wizard opens; review the description and confirm.
5. A timesheet line is created on the task with the elapsed duration.

## Support

Wan Buffer Services — https://wanbuffer.com · info@wanbuffer.com · +91 9638442270
