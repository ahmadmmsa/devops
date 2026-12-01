# Linux: My Stuff

My own Ubuntu desktop setup: defaults, tools, shell aliases, and systemd user services that auto-download torrents and sort `~/Downloads`. The general toolbox is in [Linux](README.md).

- [Desktop setup](#desktop-setup)
- [Tools](#tools)
- [Aliases](#aliases)
- [Automation (inotify)](#automation-inotify)
  - [Install](#install)
  - [Auto-download torrents (aria2)](#auto-download-torrents-aria2)
  - [Auto-sort Downloads](#auto-sort-downloads)
- [Reboot to UEFI firmware](#reboot-to-uefi-firmware)

## Desktop setup

```bash
# make Terminator the default terminal
echo "terminator.desktop" > ~/.config/ubuntu-xdg-terminals.list

# open chrome on start
cp /usr/share/applications/google-chrome.desktop ~/.config/autostart/
```

## Tools

```bash
# install grep on steroids
apt install ripgrep

# install youtube downloader
apt install yt-dlp ffmpeg atomicparsley
curl -fsSL https://deno.land/install.sh | sh

```

## Aliases

```bash
# skips the bundled Node-wrapper rg
export USE_BUILTIN_RIPGREP=0

alias open='xdg-open'
alias update='sudo apt update'
alias upgrade='sudo apt upgrade'
alias app='sudo apt install -y'
alias run='sudo systemctl'

alias pycache='find . -type d -name "__pycache__" -exec rm -rf {} +'

#alias dltor='aria2c -x 16 -s 16 --seed-time=0 --dir=$HOME/Downloads $HOME/Downloads/downloadlist.txt && rm $HOME/Downloads/downloadlist.txt'
alias dltor='aria2c -x 16 -s 16 --seed-time=0 --dir=$HOME/Downloads/movies $HOME/Downloads/torrents/*.torrent && rm $HOME/Downloads/torrents/*.torrent'
alias dldir='cd $HOME/Downloads'
# playlist flag   
# -o "%(playlist_index)02d - %(title)s.%(ext)s"
# uploader name  Artist Name - Song Title.mp3
# -o "%(uploader)s - %(title)s.%(ext)s"
# create dirs
# yt-dlp -P ~/Music -o "%(uploader)s/%(title)s.%(ext)s"
# timestamps download
# yt-dlp --download-sections "*00:05:30-00:10:00" "VIDEO_URL"
# yt-dlp --download-sections "*01:23:45-" "VIDEO_URL"
alias yta='yt-dlp -x --audio-format mp3 --audio-quality 0 -P ~/youtube -o "%(title)s.%(ext)s"'
alias ytd='yt-dlp -f "bv*+ba/b" --merge-output-format mp4 --convert-thumbnails jpg --embed-metadata --embed-thumbnail -P ~/youtube -o "%(title)s.%(ext)s"'

```

## Automation (inotify)

### Install

```bash
sudo apt update && sudo apt install aria2 inotify-tools
```

```bash
which inotifywait
# outputs /usr/bin/inotifywait
```

### Auto-download torrents (aria2)
```bash
mkdir -p ~/.local/bin && cat <<'CREATE_AUTO_SCRIPT' > ~/.local/bin/dl-torrent.sh
#!/bin/bash
set -euo pipefail
DOWNLOADS="$HOME/Downloads"
log() { logger -t "dl-torrent" "$*"; }
inotifywait -m -e moved_to --format '%w%f' "$DOWNLOADS" 2>/dev/null |
while IFS= read -r file; do
    [[ -f "$file" ]] || continue
    name="${file##*/}"
    ext="${name##*.}"
    [[ "${ext,,}" == "torrent" ]] || continue
    x-terminal-emulator -e bash -c '
        aria2c -x 16 -s 16 --seed-time=0 --dir="$1/movies" "$2" &&
        rm -f "$2" &&
        logger -t dl-torrent "aria2c finished and cleaned $3" ||
        logger -t dl-torrent "WARN: aria2c failed for $3"
        exec bash
    ' _ "$DOWNLOADS" "$file" "$name" &
done
CREATE_AUTO_SCRIPT
chmod +x ~/.local/bin/dl-torrent.sh
```

```bash
mkdir -p ~/.config/systemd/user && tee ~/.config/systemd/user/dl-torrent.service > /dev/null <<'EOF'
[Unit]
Description=Downloads Torrents using aria2
After=default.target

[Service]
ExecStart=%h/.local/bin/dl-torrent.sh
Restart=on-failure
RestartSec=5

[Install]
WantedBy=default.target
EOF
systemctl --user daemon-reload && systemctl --user enable --now dl-torrent.service
```

### Auto-sort Downloads
```bash
mkdir -p ~/.local/bin && cat <<'CREATE_AUTO_SCRIPT' > ~/.local/bin/dl-sort.sh
#!/usr/bin/env bash
set -euo pipefail
DOWNLOADS="$HOME/Downloads"
RULES=(
  "pdf txt yaml yml json md doc docx xls xlsx ppt pptx odt ods odp csv log conf ini|$DOWNLOADS/docs"
  "jpg jpeg png gif bmp webp tif tiff svg heic avif ico|$DOWNLOADS/images"
  "mp4 mkv avi mov webm flv mpg mpeg m4v|$DOWNLOADS/movies"
  "aac wav flac m4a wma mp3 ogg opus alac|$DOWNLOADS/audio"
)
log() {
  logger -t dl-sort "$*"
}
move_file() {
  local src="$1"
  [[ -f "$src" ]] || return 0
  [[ -s "$src" ]] || return 0
  local name="${src##*/}"
  [[ "$name" == .* ]] && return 0
  [[ "$name" != *.* ]] && return 0
  local ext="${name##*.}"
  local ext_lc="${ext,,}"
  case "$ext_lc" in
    part|crdownload|tmp|download|partial)
      return 0
      ;;
  esac
  local rule exts dest e target
  for rule in "${RULES[@]}"; do
    IFS='|' read -r exts dest <<< "$rule"
    for e in $exts; do
      if [[ "$ext_lc" == "${e,,}" ]]; then
        mkdir -p "$dest"
        target="$dest/$name"
        if [[ -e "$target" ]]; then
          local base="${name%.*}"
          local suffix=".$ext"
          local n=1
          while [[ -e "$dest/${base}_$n$suffix" ]]; do
            ((n++))
          done
          target="$dest/${base}_$n$suffix"
        fi
        if mv -- "$src" "$target"; then
          log "Moved '$name' -> '$target'"
        else
          log "WARN: Failed to move '$name'"
        fi
        return 0
      fi
    done
  done
}
mkdir -p "$DOWNLOADS"
find "$DOWNLOADS" -maxdepth 1 -type f -print0 |
while IFS= read -r -d '' file; do
  move_file "$file"
done
inotifywait -m \
  -e close_write \
  -e moved_to \
  --format '%w%f' \
  "$DOWNLOADS" 2>/dev/null |
while IFS= read -r file; do
  move_file "$file"
done
CREATE_AUTO_SCRIPT
chmod +x ~/.local/bin/dl-sort.sh
```

```bash
mkdir -p ~/.config/systemd/user && tee ~/.config/systemd/user/dl-sort.service > /dev/null <<'EOF'
[Unit]
Description=Downloads folder sorter
After=default.target

[Service]
ExecStart=%h/.local/bin/dl-sort.sh
Restart=on-failure
RestartSec=5

[Install]
WantedBy=default.target
EOF
systemctl --user daemon-reload && systemctl --user enable --now dl-sort.service
```

## Reboot to UEFI firmware
```bash
# on login screen > ctrl+f3
systemctl reboot --firmware-setup
```
