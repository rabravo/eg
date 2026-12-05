# eg — personal cheatsheets

Custom example files for [eg](https://github.com/srsudar/eg), a tool that shows practical, annotated usage examples for command-line programs.

## Usage

```bash
eg <program>       # show examples for a program
eg -l              # list all programs with entries
eg -e <program>    # open (or create) a custom example file in $EDITOR
```

## Setup

Install `eg` and point it at this directory:

```bash
pip install eg
```

Add to `~/.egrc`:

```ini
[eg]
custom-dir = ~/.eg
```

## Cheatsheets

| | | | | |
|---|---|---|---|---|
| ab_audio_trans-cribe-late | adb | awk | basename | bc |
| bg | blkid | brctl | brew | bzip2 |
| chafa | chflags | chmod | claude | conda |
| course-containers | crontab | cups | curl | cut |
| df | diff | dig | dirname | dmesg |
| docker | dot | du | dup2 | eg |
| env | execvp | ffmpeg | fg | file |
| find | fork | fzf | getfacl | gh |
| ghostty | gifsicle | git | gosu | head |
| herdr | hstore | ip | java | jobs |
| jq | kill | ldd | lftp | ln |
| lsblk | lsof | magick | mamba | manpath |
| mc | mmv | mongodb | mongosh | mount |
| mtr | mysql | nc | neo4j | netstat |
| nmap | nslookup | open | openssh | orientdb |
| pdftk | ping | pipe | plr | postgis |
| printf | ps | psql | pv | read |
| readlink | redis-cli | rename | rsync | scp |
| screen | script | sed | set | sfdisk |
| sftp | signal | slowcat | sort | split |
| sqlite3 | srun | ss | ssh | ssh-keygen |
| strace | su | sudo | tail | tar |
| taskset | tee | tmux | tr | traceroute |
| trap | tree | typedb | ulimit | umount |
| uniq | usermod | vim | wait | watchman |
| wc | wget | whois | xargs | xcode |
| xl-formulas | xl-shortcuts | xset | xxd | yazi |
| youtube-dl | zip | zoxide | | |

## File format

Each file is named `<program>.md`. Short description, then a 4-space-indented code block, with `#` comments explaining non-obvious flags:

```
copy a file to a remote host

    scp file.txt user@host:/remote/path/

    # scp    secure copy over SSH
    # -r     copy a directory recursively
```

Sections group related commands under a `# Section Name` heading.
