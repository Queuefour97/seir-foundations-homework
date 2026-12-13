# Lab 1 — Personal notes

> DRAFT built from my session log — edit into my own words before submitting.

## Run 1 — `i-05836d1457acca73d` (Fri Dec 11)
This was my first time following the runbook end to end, so I went one command at a time and read every line of output. The installer took a few minutes and printed a yellow pip version warning, which I learned is harmless. I now understand that the COBOL programs are compiled during install (`[8/9] Compiling COBOL programs...`) and that FastAPI just sits in front of them as a web layer.
Exact output: `INFO:     Started server process [37224]`

## Run 2 — `i-075b2c1d0d046207a` (Fri Dec 11)
This time I reused the launch template from the Actions menu instead of looking for a button, which made launching much faster. The status check said "Initializing" at first and I learned to wait for the checks to pass before connecting. I understood the return codes better: `echo $?` printed `0` for Alice and `4` for the missing account.
Exact output: `INFO:     Started server process [37062]`

## Run 3 — `i-0ee62fdb26d67cc66` (Fri Dec 11)
Run 3 went smoothly and I could predict each step's output before it appeared. My mistake was forgetting to save the dashboard screenshot right after connecting, and pasting screenshots into Word instead of saving image files. I understood that `uptime -s` prints the boot time in UTC, which is why it is five hours ahead of my Eastern time.
Exact output: `INFO:     Started server process [38963]`

## Run 4 — `i-09aed4a607495c002` (Sat Dec 12)
I launched runs 4, 5 and 6 at the same time by setting "Number of instances" to 3, to save time before midnight. I accidentally opened three browser tabs on run 4, so my second paste failed with `fatal: destination path 'SEIR-Foundations' already exists and is not an empty directory.` I learned to check the instance name in the bottom strip of every tab before pasting.
Exact output: `INFO:     Started server process [36296]`

## Run 5 — `i-01ea8456e4a4930f7` (Sat Dec 12)
I connected to run 5 from the Instances page with only that instance ticked, then pasted the install as one chained command. Using `&&` meant each step only ran if the step before it succeeded. I noticed the boot time was `2026-12-13 03:29:21` even though it was still Dec 12 for me, because UTC had already passed midnight.
Exact output: `INFO:     Started server process [36352]`

## Run 6 — `i-0086e4509dfdee95c` (Sat Dec 12)
Run 6 installed cleanly while I finished run 5 in another tab, so running instances in parallel worked well once I kept the tabs straight. I took the screenshot at 11:14 PM to make sure it was dated Dec 12. I understood why the course limits screenshots per day: it forces real repetition across separate sessions.
Exact output: `INFO:     Started server process [37100]`

## Run 7 — `i-06e087b19efa6c1d9` (Sun Dec 13)
I defined a small shell function, `idline`, so every screenshot could include the ID line with one word. I used this run for all of the COBOL practice and the git clone screenshot. I understood that the same COBOL program returns different codes depending on input and environment, which is how a batch system signals success or failure to whatever calls it.
Exact output: `INFO:     Started server process [35873]`

## COBOL practice (Run 7, `i-06e087b19efa6c1d9`)

**rc 0 — success**
`./cobol/bin/account_lookup 100001`
```
ACCOUNT=100001
NAME=Alice Johnson
STATUS=ACTIVE
BALANCE=5000.00
CURRENCY=USD
rc=0
```
Return code 0 means the lookup succeeded.

**rc 4 — account not found**
`./cobol/bin/account_lookup 999999`
```
ERROR=ACCOUNT NOT FOUND
ACCOUNT=999999
rc=4
```
Return code 4 is a warning-level result: the program ran correctly, but the account does not exist.

**rc 8 — business rejection**
`./cobol/bin/payment_post TXN-JS-0001 100001 0.00 USD TEST-ZERO`
```
STATUS=REJECTED
REASON=AMOUNT MUST BE GREATER THAN ZERO
rc=8
```
`./cobol/bin/payment_post TXN-JS-0002 100001 999999.00 USD TEST-BIG`
```
STATUS=REJECTED
REASON=INSUFFICIENT FUNDS
rc=8
```
Return code 8 means the program worked but a business rule rejected the payment.

**rc 12 — environment failure**
`cd ~` then `/opt/balerica-bank/cobol/bin/account_lookup 100001`
```
ERROR=CANNOT OPEN data/accounts.dat
FILE-STATUS=35
rc=12
```
Return code 12 means the environment is wrong: the program opens `data/accounts.dat` with a relative path, so it fails when run from the wrong folder. FILE-STATUS 35 is COBOL's "file not found" status.

**Decoding the ledger by hand**
Alice's raw balance field (columns 45–56) is `000000500000`. The last two digits are an implied decimal, so it means **$5,000.00**. There is no decimal point in the file because fixed-width COBOL records store numbers as digits with an implied decimal position defined in the program, which keeps every record the same length. The other balances decode to $2,750.00 (`000000275000`, Robert Smith) and $8,100.00 (`000000810000`, Maria Garcia).

**My journal lines** (`cat data/payments.dat`):
```
TXN-JS-0001         1000010000000000000USDREJECTEDTEST-ZERO
TXN-JS-0002         1000010000999999900USDREJECTEDTEST-BIG
```
Both of my payments were rejected, so Alice's balance stayed at 5000.00. My guess is that rejected payments are written to the journal for audit, but only posted payments would change the balance.

## Mistakes I made
1. Pasted screenshots into Word and saved them as `.docx` files with `.png`/`.jpg` names instead of saving real image files.
2. Forgot the Lab 0 dashboard screenshot on run 3 at first (it turned out I had captured it).
3. Opened several browser tabs on the same instance (run 4) and pasted the install twice.
4. Ran `git commit` without `git add`, so nothing was committed the first time.
5. Saved Snipping Tool files to the repo root and then looked for them in Downloads.

## Commands I now know by heart
- `whoami && TZ='America/New_York' date && ec2-metadata -i && uptime -s`
- `cd /opt/balerica-bank`
- `source venv/bin/activate`
- `uvicorn app.main:app --host 0.0.0.0 --port 8000`
- `./cobol/bin/account_lookup 100001` and `echo $?`
- `cat data/payments.dat`
- `git add`, `git commit -m "..."`, `git push`
