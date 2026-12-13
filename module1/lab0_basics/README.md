# Lesson 1 — Balerica Legacy Bank on EC2 (Week 3)

**Student:** Joe Simpkins · **Region:** us-east-1 · **Time zone:** America/New_York · **Launch template:** `ser-foundations-lab0` (Amazon Linux 2023, t3.micro)

## Lab runs — evidence table

| Run | Local date | Time zone | Instance ID | Boot time (UTC, `uptime -s`) | Public DNS | Screenshot | Terminated? |
|---|---|---|---|---|---|---|---|
| 1 | 2026-12-11 | America/New_York | i-05836d1457acca73d | 2026-12-11 18:40:41 | ec2-100-53-118-78.compute-1.amazonaws.com | `screenshots/lab1_run1.jpg` | Yes |
| 2 | 2026-12-11 | America/New_York | i-075b2c1d0d046207a | 2026-12-11 19:54:22 | ec2-54-146-248-189.compute-1.amazonaws.com | `screenshots/lab1_run2.jpg` | Yes |
| 3 | 2026-12-11 | America/New_York | i-0ee62fdb26d67cc66 | 2026-12-11 20:56:28 | ec2-54-92-203-238.compute-1.amazonaws.com | `screenshots/lab1_run3.jpg` | Yes |
| 4 | 2026-12-12 | America/New_York | i-09aed4a607495c002 | 2026-12-13 03:29:21 | ec2-18-212-94-61.compute-1.amazonaws.com | `screenshots/lab1_run4.jpg` | Yes |
| 5 | 2026-12-12 | America/New_York | i-01ea8456e4a4930f7 | 2026-12-13 03:29:21 | ec2-34-230-82-74.compute-1.amazonaws.com | `screenshots/lab1_run5.jpg` | Yes |
| 6 | 2026-12-12 | America/New_York | i-0086e4509dfdee95c | 2026-12-13 03:29:21 | ec2-54-209-67-111.compute-1.amazonaws.com | `screenshots/lab1_run6.jpg` | Yes |
| 7 | 2026-12-13 | America/New_York | i-06e087b19efa6c1d9 | 2026-12-13 14:34:48 | ec2-52-73-173-208.compute-1.amazonaws.com | `screenshots/lab1_run7.jpg` | Yes |

Screenshot dates: 3 on Dec 11, 3 on Dec 12, 1 on Dec 13 (no date has more than 3).
Runs 4–6 were launched together, so they share the same boot time; runs 4–6 booted at 10:29 PM Eastern on Dec 12, which is already Dec 13 in UTC.

## COBOL practice (Run 7, `i-06e087b19efa6c1d9`)

| Screenshot | Return code | Command |
|---|---|---|
| `screenshots/cobol_rc0.jpg` | 0 | `./cobol/bin/account_lookup 100001` |
| `screenshots/cobol_rc4.jpg` | 4 | `./cobol/bin/account_lookup 999999` |
| `screenshots/cobol_rc8.jpg` | 8 | `./cobol/bin/payment_post TXN-JS-0001 100001 0.00 USD TEST-ZERO` and `TXN-JS-0002 100001 999999.00 USD TEST-BIG` |
| `screenshots/cobol_rc12.jpg` | 12 | `cd ~` then `/opt/balerica-bank/cobol/bin/account_lookup 100001` |
| `screenshots/cobol_ledger_decode.jpg` | — | `cut -c…` on `data/accounts.dat`, `cat data/payments.dat` |
| `screenshots/git_clone.jpg` | — | `git clone https://github.com/Queuefour97/seir-foundations-homework.git` |

Details are in `lab1_notes.md`.

## Other required files

- `lab1_notes.md` — personal notes, COBOL practice, mistakes, commands
- `AI_enabled_study_lab1.0.txt`
- `ai_review_JoeSimpkins.txt`
- `spotter_JoeSimpkins.txt`
- `screenshots/Maarek_Section21_quiz.jpg`, `Maarek_Section23_quiz.jpg`, `Maarek_Section25_quiz.jpg`
