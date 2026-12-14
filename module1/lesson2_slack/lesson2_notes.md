# Lesson 2 — Notes

> DRAFT built from my session — rewrite the answers in my own words before submitting.

## Answers to the "In your notes" questions

**hw2 — Which severities arrived, and WHY those?**
All four arrived: INFO, WARNING, ERROR, and CRITICAL. I set `SLACK_ALERT_SEVERITY=INFO` in `.env`, and INFO is the lowest level, so nothing was filtered out. With the class default of `ERROR`, only ERROR and CRITICAL would have arrived. The code didn't change, only the configuration did.

**hw3 — How many hours apart are server time and my wall clock?**
5 hours. The server reported 21:42:46 UTC, and my clock in Georgia said 4:42 PM EST. Eastern Standard Time is UTC−5. Servers use UTC so logs from machines in different places line up without time-zone confusion.

**hw4 — Why is a quiet INFO here GOOD design, not a failure?**
The disk was only 25.5% used, so there was nothing wrong and the monitor chose INFO. A good monitor only escalates when it should: WARNING at 75% and ERROR at 90%. If every check were loud, people would start ignoring alerts (alert fatigue), and they'd miss the one that matters.

**hw5 — What would make this number spike on the Balerica bank?**
Load average counts processes running or waiting for CPU. On the bank it could spike during heavy SWIFT traffic, a big end-of-day batch run, many API requests at once, or a runaway process stuck in a loop. On a 2-vCPU t3.micro, a load above 2 means work is queuing.

**hw6 — Which of these fake incidents deserves to wake a human at 3 AM?**
DRILL-2277 (nightly ledger backup completed successfully) does not, because it's good news and can wait until morning. DRILL-6438 (SWIFT queue depth climbing, 42 messages waiting) is a WARNING. I would want someone woken up if it keeps climbing, because payments stuck in a queue mean customers' money isn't moving. Paging should be saved for things that are broken and need a person now.

## Experiment 1 — predict, then test

Change: `SLACK_ALERT_SEVERITY=CRITICAL`, then rerun `hw2_severity_tour.py`.
**My prediction:** only 1 of the 4 messages (CRITICAL) will arrive. `send_alert` drops any severity below the minimum in `.env`, so INFO, WARNING, and ERROR will be filtered out.
**Result:** NOT RUN YET — I terminated the instance before trying it. TODO: run on my next EC2 session and record what happened.

## What I learned

- A webhook URL is a password. GitHub push protection caught it when I accidentally had it in my repo folder.
- Every new EC2 Instance Connect session starts in `~` with no venv, so `python` is "command not found" until I run `cd /opt/balerica-bank && source venv/bin/activate`.
- Slack's app creation screen has changed since the runbook was written. "From scratch" is now "Pick features", and I had to add the `incoming-webhook` bot scope.
