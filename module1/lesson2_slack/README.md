# Lesson 2 — Slack Alerts: Seven Alerts, Seven Wins

**Student:** Joe Simpkins · **Region:** us-east-1 · **Time zone:** America/New_York

## Setup

| Setting | Value |
|---|---|
| Slack workspace | `simpkins-seir-lab` (my own workspace) |
| Workspace URL | `https://simpkins-seir-lab.slack.com` |
| Alert channel | `#balerica-alerts` |
| Slack app | `Balerica AI` (Incoming Webhooks, bot scope `incoming-webhook`) |
| EC2 instance | `seir-slack` · `i-088ea2d88ccd53fff` · Amazon Linux 2023, t3.micro (terminated after the lab) |
| Webhook | Stored only in `.env` on the instance (`chmod 600`) and in a private note. **Not in this repo.** |
| Alert threshold for homework | `SLACK_ALERT_SEVERITY=INFO` |

Connection test: `python slack.py --test` → `SUCCESS: Chewbacca approves!` and alert `TEST-001` in `#balerica-alerts`.

## Evidence

| Screenshot | What it shows |
|---|---|
| `screenshots/slack_alerts.jpg` | `#balerica-alerts` with 6 different homework alerts: hw2 WARNING / ERROR / CRITICAL, hw3 server time, hw4 disk, hw5 load |
| `screenshots/slack_alerts_part1.jpg` | TEST-001, hw1 hello alert, start of hw2 severity tour |
| `screenshots/slack_alerts_part3.jpg` | hw5 load, hw6 drills (DRILL-2277, DRILL-6438), hw7 morning report |
| `screenshots/hw7_morning_report.jpg` | Terminal: ID line (`ec2-user`, `Sun Dec 13 18:02:44 EST 2026`, `i-088ea2d88ccd53fff`) + `hw7_morning_report.py` output |

## Scripts run

| # | Script | Result |
|---|---|---|
| 1 | `hw1_hello_slack.py` | Delivered — "Hello from Joe Simpkins! I sent this alert myself, from my own EC2 instance." (HW-001) |
| 2 | `hw2_severity_tour.py` | INFO, WARNING, ERROR, CRITICAL → all DELIVERED (HW-002) |
| 3 | `hw3_server_time.py` | Server time `Sunday December 13, 2026 at 21:42:46 UTC` (HW-003) |
| 4 | `hw4_disk_watch.py` | Disk 25.5% used, 5.9 GB free → INFO (HW-004) |
| 5 | `hw5_load_check.py` | Load 0.00 / 0.00 / 0.00 on 2 CPUs → INFO (HW-005) |
| 6 | `hw6_incident_drill.py` (×2) | DRILL-2277 [INFO] nightly ledger backup completed · DRILL-6438 [WARNING] SWIFT queue depth 42 |
| 7 | `hw7_morning_report.py` | Morning report delivered (HW-007): 23:02:44 UTC, Python 3.9.25, disk 25.5%, load 0.03 |

Answers to each script's "In your notes" question are in `lesson2_notes.md`.

## Security

- GitHub push protection blocked one of my pushes because a file containing the Slack webhook URL was in the repo folder. Nothing was published. I removed the commit, moved private files out of the repo, and added a `.gitignore` for `.env`, `*.docx`, `~$*`, and anything matching `hooks.slack.com`.
