# Linux: Processes & Services

Processes, systemd units, logs and cron.

← [Linux](README.md)

- [Processes](#processes)
- [Systemctl](#systemctl)
- [Logs](#logs)
- [Cron Jobs](#cron-jobs)

## Processes

```bash
ps -He      # minimalist view
ps -axjf    # view a detailed "tree" of all running processes
ps -aux     # Show all running processes (detailed, user-friendly)

ps aux | grep nginx           # Find process by name
ps aux --sort=-%mem | head    # Show top memory consumers

ps -u root    # Show processes for a specific user
ps -p 1234    # Show a specific process by PID
ps -efLh -p 1234   # Show all threads for a specific PID (h hides the extra header row)

ps -e         # Show all processes (full structured format)
ps -f         # Show full-format details
ps -l         # Show long/low-level format

ps -ef
ps -ef --forest   # Show process tree hierarchy

ps -eo pid,ppid,cmd,%cpu --sort=-%cpu | head    # Show top CPU consumers
ps -eo pid,ppid,cmd,%mem,%cpu                   # Custom output columns

pstree -p   # Show process tree

# Real-Time Tracking
watch -n 1 "ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%cpu | head -n 20"
watch -n 1 'df -h; echo; free -h'

# CPU usage
mpstat 1
```
```bash
top   #Interactive process viewer top -u www-data
htop  #Enhanced top needs to be installed
```
```bash
pkill -f nginx
pkill -f "python3 app.py"
pkill -9 nginx # -9 force

kill -9 1234
```
Lists all packages installed via Debian package manager (APT/dpkg)
```bash
# ii → installed OK
# rc → removed but config remains
dpkg --list
# Auditing the entire installation
dpkg -L nginx
```

Lists all installed Snap packages
```bash
snap list
```

---

## Systemctl

Shows only active (running) units
``` bash
systemctl list-units --state running
```

``` bash
systemctl list-units --all --type=service --no-pager
# --type=service only services
# --all include inactive + failed
# --no-pager print everything directly
```

Lists all installed unit files on disk

``` bash
systemctl list-unit-files --no-pager
# includes services that: are not currently loaded, have never been started
```

``` bash
# Check what’s running
systemctl list-units --state=running
# Check if something failed
systemctl list-units --failed
# Check if a service is enabled at boot
systemctl is-enabled nginx
```

---

## Logs

```bash
sudo journalctl -u nginx -f
journalctl -f
tail -f /var/log/nginx/access.log
grep "ERROR" /var/log/syslog
logrotate -f /etc/logrotate.conf

# Monitor multiple log files simultaneously
tail -f /var/log/nginx/*.log /var/log/mysql/*.log

# Find and delete old log files
find /var/log -name "*.log" -mtime +30 -delete
# Find and move
find . -type f -name "*.txt" -exec mv -t /path/to/destination/ {} +
```

---

## Cron Jobs

``` bash
# Edit
crontab -e
# List
crontab -l
# Remove
crontab -r
# List user crontab file
crontab -u username -l
# Edit user crontab file
crontab -u username
```

Format:

```
* * * * * command(s)
| | | | |
| | | | ----- Day of week (0 - 7) (Sunday=0 or 7)
| | | ------- Month (1 - 12)
| | --------- Day of month (1 - 31)
| ----------- Hour (0 - 23)
------------- Minute (0 - 59)
```

Examples:

``` bash
# Reboot Server Monthly
0 4 1 * * /sbin/reboot
# database backup every single night runs every day at 2:30 AM.
30 2 * * * /usr/bin/mysqldump -u root -pYourPass db_name > /backups/db_$(date +\%F).sql
30 2 * * * PGPASSWORD='YourPass' /usr/bin/pg_dump -U root -d db_name > /backups/db_$(date +\%F).sql
# Clear Temporary Files Every Hour
0 * * * * /usr/bin/find /tmp -type f -mtime +1 -delete
# Restart nginx Every Night
0 3 * * * /usr/bin/systemctl restart nginx
# Run a Python Script Every 10 Minutes 
# Polling APIs, scraping data, IoT ingestion.
*/10 * * * * /usr/bin/python3 /home/user/scripts/data_collector.py
# Weekly Log Rotation (Sunday at Midnight)
0 0 * * 0 /usr/sbin/logrotate /etc/logrotate.conf
# Send a Health Check Ping Every 5 Minutes
*/5 * * * * curl -fsS https://example.com/health || echo "FAIL" >> /var/log/health.log
# Delete Old Backups (Older Than 7 Days)
0 5 * * * /usr/bin/find /backups -type f -mtime +7 -delete
# Sync Files to Remote Server (Every Night)
0 1 * * * /usr/bin/rsync -avz /local/dir user@remote:/backup/
# Run Script Only on Weekdays (9 AM) 
# script should have chmod +x
0 9 * * 1-5 /home/user/work/report.sh
# Run Every 2 Hours Between 8 AM–8 PM
0 8-20/2 * * * /home/user/scripts/task.sh
```
Cron Keywords
```bash
# Run Script on Server Boot
@reboot /home/user/startup.sh
# Hourly Log Cleanup
@hourly /usr/bin/find /var/log/myapp -type f -size +100M -delete
# Daily Backup at Midnight
@daily /usr/local/bin/backup.sh
# Restart Service Daily
@daily /usr/bin/systemctl restart nginx
# Ensure containers recover after system restart
@reboot /usr/bin/docker start my_container
# Automated backups to remote server
@daily /usr/bin/rsync -av /data user@backup:/data

# @reboot                           Run once at startup
# @yearly               0 0 1 1 *   Once a year (Jan 1)
# @annually             0 0 1 1 *   Same as yearly
# @monthly              0 0 1 * *   First day of month
# @weekly               0 0 * * 0   Every Sunday
# @daily                0 0 * * *   Every day at midnight
# @midnight             0 0 * * *   Same as daily
# @hourly               0 * * * *   Every hour

# Every minute          * * * * *
# Every 5 minutes       */5 * * * *
# Every 15 minutes      */15 * * * *
# Every day at 9 AM     0 9 * * *
# Weekdays at 9 AM      0 9 * * 1-5
```

Create password for postgresql 
```bash
nano ~/.pgpass
```

```bash
localhost:5432:db_name:postgres:YourActualPassword
# or
*:*:*:postgres:YourActualPassword
```

```bash
chmod 0600 ~/.pgpass
```

```bash
30 2 * * * /usr/bin/pg_dump -U postgres -d db_name > /backups/db_$(date +\%F).sql
```
---
