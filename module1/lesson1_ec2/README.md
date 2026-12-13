# Lab 0 — First EC2 Deployments

**Student:** Joe Simpkins · **Region:** us-east-1 (N. Virginia) · **Launch template:** `ser-foundations-lab0` (Amazon Linux 2023, t3.micro)

## Evidence table

| Deployment | Public IPv4 address | Connection method | Screenshot | Instance terminated? |
|---|---|---|---|---|
| 1 | `100.53.118.78` | EC2 Instance Connect | `screenshots/deployment-1.png` | Yes |
| 2 | `54.146.248.189` | EC2 Instance Connect | `screenshots/deployment-2.png` | Yes |
| 3 | `54.92.203.238` | EC2 Instance Connect | `screenshots/deployment-3.png` | Yes |

All three public IPv4 addresses are different. The public IP is visible in the EC2 Instance Connect strip at the bottom of each screenshot.

## Deployments

**Deployment 1 (Fri Dec 11, `i-05836d1457acca73d`).** I launched the instance from my launch template, waited for Running and the status checks to pass, and connected with EC2 Instance Connect as `ec2-user`. The SEIR Foundations / Chewbacca Operations Center dashboard appeared at login, which proved my user data script ran at boot. The dashboard showed a t3.micro in us-east-1c with 2 vCPUs, 181Mi of 913Mi memory used, and 1.7G of 8.0G disk used (21%).

**Deployment 2 (Fri Dec 11, `i-075b2c1d0d046207a`).** I reused the same launch template through Actions → Launch instance from template, so I did not have to rebuild any settings. The dashboard came up again on login with a new hostname (`ip-172-31-27-127`) and a new public IP. Memory was 179Mi of 913Mi and the load average was 0.14 0.04 0.02, slightly higher because I logged in while boot activity was still settling.

**Deployment 3 (Fri Dec 11, `i-0ee62fdb26d67cc66`).** Same template, same process, third distinct public IP. The dashboard showed 172Mi of 913Mi memory used, disk at 21%, and a load average of 0.00.

## What CPU, memory, disk, and uptime tell me

CPU at 0% and a load average near 0.00 mean the instance is idle — nothing is running yet except the OS. About 180Mi of 913Mi memory used means a t3.micro has plenty of headroom for small labs but is not a big machine. Disk at 1.7G of 8.0G (21%) is the base Amazon Linux 2023 install on the default 8 GiB volume. Uptime (17–23 minutes when I logged in) tells me how long ago the instance booted, which also helps confirm I am on a fresh instance and not an old one. The dashboard's cost reminder is right: low CPU does not mean free — running time and EBS storage still cost money.

## What got easier after repeating it

After the first run, launching from the template took under a minute: tick the template, Actions → Launch instance from template, Launch. I also learned to record the Instance ID, public IP, and DNS in a notes file right away, before connecting.

## Errors and how I fixed them

- **Line endings:** VS Code showed the user data script as `CRLF` (Windows). Linux can fail with `/bin/bash^M: bad interpreter`, so I switched it to `LF` before copying it into the template.
- **EC2 Instance Connect:** with SSH allowed only from "My IP", the browser connect would fail, because EC2 Instance Connect connects from AWS's network. I added an inbound SSH rule for the `com.amazonaws.us-east-1.ec2-instance-connect` prefix list.
- **Screenshots:** my first screenshots were pasted into Word and saved as `.docx` files with `.png` names. I extracted the real images and now save directly from Snipping Tool as image files.

## Cleanup

All three practice instances were terminated. I kept the launch template (`ser-foundations-lab0`) for later labs. No Elastic IPs were purchased.
