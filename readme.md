# Command Line Tricks

A collection of useful command line tricks

## Create File with Content

To create a file including content (overwriting the file if it exists), use `echo` with the `-e` flag (to allow for escape sequences like the `\n` newline) and redirect to a file with `>`:

```bash
echo -e 'abc\ndef' > 1.txt
```

Now `1.txt` will include the following content:

```
abc
def
```

To make multi-line content more readable, use `cat` with a heredoc tag like `EOF`:

```bash
cat << EOF > main.ts
import { add } from './add.js';

console.log(add(2,3));
EOF
```

## FFmpeg: Combine two video files

Combine two video files using [FFmpeg](https://ffmpeg.org/)

```bash
ls video1.mp4 video2.mp4 | while read line; do echo file \'$line\'; done | ffmpeg -protocol_whitelist file,pipe -f concat -i - -c copy output.mp4
```

Source: [How to concatenate two MP4 files using FFmpeg? (Answer) | Stack Overflow](https://stackoverflow.com/a/61151377/1268612)

## Find and Replace in Git Remote

Sometimes you may want to search and replace within your Git remote - for example, if you change your username on GitHub. This is a command to do it (replaces `OldUsername` with `NewUsername`):

```sh
git remote set-url origin $(current_origin=$(git remote get-url origin --push) && echo ${current_origin/OldUsername/NewUsername})
```

## gzip web assets

Loop over CSS, JS, EOT, SVG and TTF files and gzip them into a folder named `gzipped`.

`gzip-web-assets.sh`

```bash
#!/usr/bin/env bash

# Usage:
# $ ./gzip-web-assets.sh

mkdir gzipped
for file in $(find . -type f -depth 1 | egrep "\.(css|js|eot|svg|ttf)$") ; do
  gzip -c --best $file > gzipped/$file
done
```

## Easily get a PID with `pgrep`

Programs crash and can become unresponsive, but they can be terminated with `kill -9 <PID>`. But how do you get the process ID (or PID)?

The easiest option would be to use `pgrep` (in this case to get the PID of the running wezterm terminal): 

One way would be to run the following (which I ran to get the PID of the running wezterm terminal):

```sh
pgrep wezterm
# 1586
```

There is also another option: combining `ps` with `grep`. `ps` offers a snapshot of currently running processes, but it's showing all running processes. Therefore we have to filter the list by piping the output to `grep`: 

```sh
ps ax | grep wezterm
# 1586   ??  S      0:06.03 /Applications/WezTerm.app/Contents/MacOS/wezterm-gui
# 6367 s006  S+     0:00.00 grep wezterm
```

While this does show the PID, it also shows more information than needed and also the PID of the `grep` command we are using. So a common pattern you see a lot is the following, to remove the `grep` process:

```sh
ps ax | grep wezterm | grep -E grep
# 1586   ??  S      0:06.03 /Applications/WezTerm.app/Contents/MacOS/wezterm-gui
```


## Kill a process by name

Similar to `pgrep` you can use the process name as an argument for `pkill` and kill all processes of that name.

```sh
pkill wezterm
```

But be careful, you might kill more processes than you initially intended!
