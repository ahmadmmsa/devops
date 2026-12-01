# Linux: Files & Search

Finding and grepping, listing files, archives, disk and memory.

← [Linux](README.md)

- [Find & Grep](#find--grep)
- [File Listing](#file-listing)
- [Compression](#compression)
- [Disk & Memory](#disk--memory)

## Find & Grep

```bash
# "/"  Every file on the hard drive.
# "."  Everything inside current folder.
# "~"  Files belonging to your specific user.
# ".." One level up from where you are.
```
``` bash
# Find by file size
find . -type f -size +1G -exec ls -lh {} +
# sort by largest
find . -type f -size +1G -exec du -h {} + | sort -h
# delete large file
find . -type f -size +1G -delete

# Modification time
find . -type f -size +1G -mtime -7
#  7 → exactly 7 days ago
# -7 → the last 7 days
# +7 → more than 7 days ago

find . -type f -size +1G -mtime -7 -mtime +1
# Between 1 and 7 days old

find . -type f -size +500M -mmin -60
# Modified within the last 60 minutes

find . -type f -size +1G -atime +30
# not accessed in 30+ days

find . -type f -size +1G -ctime -1
# last metadata change (permissions, ownership, etc.)
# -1 last 24 hours

# -size  1G exaclty
# -size -1G less then
# -size +1G greater than

# units 
# c	bytes
# k	kilobytes (1024 bytes)
# M	megabytes
# G	gigabytes
```

```bash
find /path -type f -iname "*.txt" -exec grep -liF "Keyword" {} +
# recursively searches under /path
# -type f avoids directories
# -name  case-sensitive.
# -iname case-insensitive.
# -exec execute a command on the matched files.
# grep -l print filename.
# grep -li Case-insensitive search.
# grep -liF literal match, fixed-string search

# Multiple search terms
find /path -type f -name "*.txt" -exec grep -lE "error|warning|failed" {} +
# -E enables extended regex
# "error|warning|failed" files containing at least one of those terms

# Exclude a single directory
find /path -type d -name ".git" -prune -o -type f -name "*.txt" -exec grep -l "text" {} +
# -type d  find only directories
# -prune   excludes directories
# -o       (OR) Right side runs on everything else

# Exclude multiple directories
find /path \
  \( -type d \( -name ".git" -o -name "node_modules" -o -name "proc" \) -prune \) -o \
  \( -type f -name "*.txt" -exec grep -l "text" {} + \)
# First group → directories to skip
# Second group → files to process  

# Search for multiple terms, exclude dirs, match .txt
find /var \
  \( -type d \( -name "log" -o -name "cache" \) -prune \) -o \
  \( -type f -name "*.txt" -exec grep -lE "error|failed" {} + \)

# Instead of -prune, you can filter paths:
find /path -type f -name "*.txt" \
  ! -path "*/.git/*" \
  ! -path "*/node_modules/*" \
  -exec grep -l "text" {} +

# match multiple file extensions
find /path -type f \( -iname "*.txt" -o -iname "*.log" -o -iname "*.cfg" \) -exec grep -liF "error" {} +
#or
find /path -type f -iregex '.*\.\(txt\|log\|cfg\)$' -exec grep -liF "error" {} +
# -regex  case-sensitive
# -iregex case-insensitive

#  .*\.\(txt\|log\|cfg\)$
# ---------------------------
#  .*         → any prefix
#  \.         → literal dot
#  \( ... \)  → group
#  \|         → OR
#  $          → end of string

# {} is a placeholder that gets replaced with file paths.
# + (batch mode)
find . -name "*.txt" -exec grep -l "text" {} +
# becomes
grep -l "text" ./a.txt ./b.txt ./sub/c.txt

# \; (per-file mode)
find . -name "*.txt" -exec grep -l "text" {} \;
# becomes
grep -l "text" ./a.txt
grep -l "text" ./b.txt
grep -l "text" ./sub/c.txt

# example find txt files and copy them
find . -name "*.txt" -exec cp {} {}.bak \;
# this becomes
cp ./a.txt ./a.txt.bak

# redirection of standard error (stderr)
# Suppresses error messages such as:
#   Permission denied
#   No such file or directory
find / -iname php.ini 2>/dev/null
# 2           → file descriptor for stderr
# >           → redirect operator
# /dev/null   → special device that discards all input
```

```bash
# Search everything except keyword
grep -v "keyword" file
# Count the keyword
grep -c "keyword" file
# Line number
grep -n "keyword" file
# restrict Binary files.
grep -I "keyword" file
```
```bash
# text extraction → normalization → formatting
grep keyword file | cut -d: -f1,5 | sort | tr “:” “ “ | column -t
# grep searches for "keyword" inside file. 
# cut -d: -f1,5
# cut grabs specific "columns" of data,  -d: columns are separated by a colon, 
# -f1,5  extract only the 1st and 5th fields
# sort puts the lines in alphabetical order based on the first character.
# tr ":" " " translate. It looks for every colon : and replaces it with a space.
# column -t This formats the input into a table 

#example
# Avoid tr by letting column handle delimiter
grep error log.txt | cut -d: -f1,5 | sort | column -t -s:

# awk instead (more flexible)
awk -F: '/keyword/ {print $1, $5}' file | sort | column -t
```

---

## File Listing

``` bash
ls -a
# -a  All inc hidden
# -l  one File per line
# -h  Human readable
# -m  list all separated by a comma
# -S  Sort by file size,Largest first
# -X  Sort Asc by extension
# -Q  enclose with double quotes
# -R  list subdirectories recursively
# -i  print index number
# -lt sort by ctime
```

---

## Compression

``` bash
# Compress
tar -zcvf archive.tar.gz /dir
# Extract
tar -xzf archive.tar.gz

# -c Create archive
# -x Extract

# -z gzip compression .tar.gz
# -j bzip2 compression .tar.bz2 *Better compression, slower*
# -J xz compression .tar.xz *Best compression, slowest*

# -v verbosely
# -f File/filename

# -t List files in archive
# -r Add to Archive without recreating
# -u Create & Add to existing archive
# -A multiple archives into single archive
# -W Verifies archive integrity

# -p Preserve permissions Important for system backups
# -k Don’t overwrite on extract
```

--exclude

```bash
tar --exclude='/dir/folder_to_skip' -zcvf archive.tar.gz /dir
```

```bash
tar --exclude='node_modules' --exclude='.git' -zcvf project.tar.gz ./project
```

Exclude Using a List File
```bash
nano exclude_list.txt
```

```bash
# Exclude specific folders
node_modules/
temp_data/
.git
cache
# Exclude specific file types
*.mp4
*.zip
*.log
# Exclude a specific file
secret_key.pem
```

```bash
tar -zcvf archive.tar.gz -X exclude_list.txt /dir
```

--strip-components
```bash
tar -xzvf archive.tar.gz --strip-components=1
# remove a specific number of leading directories when extracting a tar archive
```

**Examples:**
```bash
# z: Decompresses a gzip archive while protecting local files.
tar -xzkf archive.tar.gz
# j: Decompresses a bzip2 archive while protecting local files.
tar -xjkf archive.tar.bz2
# Extract to specific directory
tar -xzf backup.tar.gz -C /tmp/
# List contents without extracting
tar -tzf backup.tar.gz
# Compress and Preserve permissions
tar -czpf backup.tar.gz /etc/
# backup with timestamp
tar -czf "backup-$(date +%Y%m%d-%H%M%S).tar.gz" /important/data
```

---

## Disk & Memory

``` bash
# DiskFree
df -ahT --total
# -a All
# -h Human readable
# -T List mounted and types
# --total sums up the "Used" and "Available"
```

```bash
# DiskUsage
du -sh /var/log/*
# -a count all file and directories
# -s summarize
# -h human readable
# -c grand total
```

```bash
# ListBlockDevices
lsblk
# list view of all connected storage devices

# view & manage paratitions
sudo fdisk -l
sudo fdisk /dev/sda
# n: Create a new partition.
# d: Delete a partition.
# t: Change a partition type (e.g., to an EFI System or Linux swap).
# w: Write the changes to the disk and exit.
# q: Quit without saving any changes
```

```bash
# Show memory and swap usage
free
# finds Executable, config, and docs.
whereis app
```


```bash
# file system table
cat /etc/fstab
# what to mount and rules to apply during system startup
```

```bash
# file system consistency check
sudo umount /dev/sdb1
sudo fsck -n /dev/sdb1
# -n Read-Only Check
# -p safe, automatic repairs do not require user intervention
```

```bash
# Tip: adding an alias in ~/.bashrc
alias dft='df -ahT --total'
```

---
