# Linux: Packages & System

apt, system info, and a starter shell script.

← [Linux](README.md)

- [Package Management](#package-management)
- [System Information](#system-information)
- [Shell Script](#shell-script)

## Package Management

``` bash
sudo apt update
sudo apt upgrade
apt search <string>
apt show <package>
sudo apt install <pkg>
sudo apt remove <pkg>
dpkg --list
snap list
```
---

## System Information

``` bash
cat /etc/os-release
uname -a
uptime
hostnamectl set-hostname ubuntu-server-1
cat /proc/cpuinfo
cat /proc/cpuinfo | grep "model name" | head -1
cat /proc/meminfo

lscpu
lscpu | grep "Model name"

sudo dmidecode -t bios
sudo dmidecode -t memory
sudo dmidecode -t processor | grep Version

# hardware/laptop model
cat /sys/devices/virtual/dmi/id/product_name
```
---

## Shell Script

```bash
#!/bin/bash
# Script: system_info.sh
# Description: Basic system information script
set -e
# Exit on error
# Variables
HOSTNAME=$(hostname)
DATE=$(date +%Y-%m-%d)
LOG_FILE="/var/log/system_info.log"
# Functions
check_disk_usage() {
echo "=== Disk Usage ==="
df -h | grep -v tmpfs
}
check_memory() {
echo "=== Memory Usage ==="
free -h
}
# Main script
main() {
echo "System Report for $HOSTNAME - $DATE"
check_disk_usage
check_memory
}
# Execute main function
main "$@"
```
