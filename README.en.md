# Problem 13: System Monitoring Automation Script

A submission that automates SSH security, firewall, accounts/groups/ACLs, runtime environment variables, a
monitoring script, and cron registration, based on Ubuntu 22.04 LTS.

## Structure

```text
.
├── docs/requirements_report.md
├── docs/evidence_checklist.md
├── resources/agent-app
└── scripts
    ├── monitor.sh
    ├── report.sh
    └── setup_agent_env.sh
```

## Installation

```bash
sudo bash scripts/setup_agent_env.sh --strict-firewall
```

The `--strict-firewall` option resets the existing UFW rules and allows only TCP 20022 and 15034. When running on an
existing server, make sure you have console access or another access path secured first, so you don't get locked out
of SSH.

## Running the App

```bash
sudo -u agent-dev -E /opt/agent-app/agent_app.py
```

The provided `resources/agent-app` Linux executable is placed at `/opt/agent-app/agent_app.py` during installation.
This install path matches the process name and the `agent_app.py` check condition required by the assignment.

## Running the Monitor

```bash
sudo -u agent-admin -E /opt/agent-app/bin/monitor.sh
tail -f /var/log/agent-app/monitor.log
```

cron is automatically registered to run every minute under the `agent-admin` user.

```bash
sudo crontab -u agent-admin -l
```

## Generating Local Evidence Logs

On environments that aren't an actual Ubuntu server, such as macOS or a dev PC, you may not be able to create
`/var/log/agent-app/monitor.log`, or the Health Check may fail because `ss`, UFW, or `/proc/stat` are unavailable.
Generate logs for repository review purposes with the command below.

```bash
bash scripts/generate_sample_log.sh
cat logs/var/log/agent-app/monitor.log
```

This sample mode bypasses the app process/port checks only when `MONITOR_SAMPLE_MODE=1`. When run normally in the
Ubuntu submission environment, it still checks that `agent_app.py` is running and that `15034` is `LISTEN`ing.

## Bonus Report

```bash
/opt/agent-app/bin/report.sh
/opt/agent-app/bin/report.sh -s "2026-05-24 09:00:00" -e "2026-05-24 18:00:00"
```
