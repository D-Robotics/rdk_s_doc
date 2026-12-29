---
sidebar_position: 5
title: "find"
description: "Usage of the Linux command find"
---

# find

The find command is used to search for files and directories in a specified directory.

It can use different options to filter and limit search results. Any string before the parameters is treated as the directory name to search. If no parameters are specified, the find command searches for subdirectories and files in the current directory and displays all found subdirectories and files.

## Syntax

```text
  find [-H] [-L] [-P] [-Olevel] [-D debugopts] [path...] [expression]
```

## Options

**path** is the directory path to search. It can be a directory or file name, or multiple paths separated by spaces. If no path is specified, it defaults to the current directory.

**expression** is an optional parameter that specifies search conditions, such as file names, file types, file sizes, and so on.

There are dozens of options available in expression. The most commonly used ones are listed below:

- `-name pattern`: Search by file name; supports the wildcards `*` and `?`.
- `-iname pattern`: Similar to `-name`, but ignores case differences.
- `-type type`: Search by file type; can be `f` (regular file), `d` (directory), `l` (symbolic link), etc.
- `-size [+-]size[cwbkMG]`: Search by file size; `+` or `-` indicates greater than or less than the specified size. Units can be `c` (bytes), `w` (words), `b` (blocks), `k` (KB), `M` (MB), or `G` (GB).
- `-mtime days`: Search by modification time; `+` or `-` indicates before or after the specified number of days. days is an integer representing the number of days.
- `-user username`: Search by file owner.
- `-group groupname`: Search by file group.

The time parameters used in the find command are as follows:

- `-amin n`: Find files accessed within n minutes.
- `-atime n`: Find files accessed within n*24 hours.
- `-cmin n`: Find files whose status (for example, permissions) changed within n minutes.
- `-ctime n`: Find files whose status (for example, permissions) changed within n*24 hours.
- `-mmin n`: Find files modified within n minutes.
- `-mtime n`: Find files modified within n*24 hours.

For these parameters, n can be a positive number, negative number, or zero. A positive number means files modified or accessed within the specified time, a negative number means files modified or accessed before the specified time, and zero means files modified or accessed at the current time.

For example, **-mtime 0** means finding files modified today, and **-mtime -7** means finding files modified more than a week ago.

Notes on the time parameter n:

- **+n**: Find files or directories older than n days ago.
- **-n**: Find files or directories whose attributes changed within n days.
- **n**: Find files or directories whose attributes changed on the specified day n days ago.

## Common Commands

List all files and folders in the current directory and its subdirectories

```shell
find .
```

Expected output (excerpt):

```text
.
./c.c
./b.txt
./a.txt
```

Find the file named file.txt in the current directory

```text
find . -name file.txt
```

List all files ending in **.c** in the current directory and its subdirectories

```text
find . -name "*.c"
```

Same as above, but ignore case

```shell
find . -iname "*.c"
```

List all files in the current directory and its subdirectories

```text
find . -type f
```

Find files larger than 1MB in the /home directory

```text
find . -size +1M
```

Search for files smaller than 10KB

```shell
find . -type f -size -10k
```

Search for files equal to 10KB

```shell
find . -type f -size 10k
```

- File size units:

  - **b** — blocks (512 bytes)

  - **c** — bytes

  - **w** — words (2 bytes)

  - **k** — kilobytes

  - **M** — megabytes

  - **G** — gigabytes

Find files in the /var/log directory modified 7 days ago

```text
find /var/log -mtime +7
```

List all files in the current directory and its subdirectories updated exactly 20 days ago

```text
find . -ctime  20
```

List all files in the current directory and its subdirectories updated 20 days ago or earlier

```text
find . -ctime  +20
```

List all files in the current directory and its subdirectories updated within the last 20 days

```text
find . -ctime  20
```

Find regular files in the /var/log directory whose change time is more than 7 days ago, and prompt before deleting them

```text
find /var/log -type f -mtime +7 -ok rm {} \;
```

Find files in the current directory whose owner has read and write permissions, and whose group and other users have read permissions

```text
find . -type f -perm 644 -exec ls -l {} \;
```

Find all regular files in the system with a length of 0 and list their full paths

```text
find / -type f -size 0 -exec ls -l {} \;
```

Find all files ending in .txt and .pdf in the current directory and its subdirectories

```shell
find . \( -name "*.txt" -o -name "*.pdf" \)
or
find . -name "*.txt" -o -name "*.pdf"
```

Match file paths or files

```shell
find /usr/ -path "*local*"
```

Match file paths based on regular expressions

```shell
find . -regex ".*\(\.txt\|\.pdf\)$"
```

Same as above, but ignore case

```shell
find . -iregex ".*\(\.txt\|\.pdf\)$"
```

Negate the parameter to find files under /home that do not end in .txt

```shell
find /home ! -name "*.txt"
```

Search by file type

```shell
find . -type <type>
```

- Type parameter list:
  - **f** regular file
  - **l** symbolic link
  - **d** directory
  - **c** character device
  - **b** block device
  - **s** socket
  - **p** FIFO

Search by directory depth, with a maximum depth limit of 3

```shell
find . -maxdepth 3 -type f
```

Find all files at least 2 subdirectories deep from the current directory

```shell
find . -mindepth 2 -type f
```

Delete all `.log` files in the current directory

```shell
find . -type f -name "*.log" -delete
```

Find files with permission 777 in the current directory

```shell
find . -type f -perm 777
```

Find `.conf` files in the current directory whose permissions are not 644

```shell
find . -type f -name "*.conf" ! -perm 644
```

Find all files owned by user `sunrise` in the current directory

```shell
find . -type f -user sunrise
```

Find all files owned by group `sunrise` in the current directory

```shell
find . -type f -group sunrise
```

Find all files owned by `root` in the current directory and change their ownership to user `sunrise`

```shell
find . -type f -user root -exec chown sunrise {} \;
```

In the above example, **{}** is used together with the **-exec** option to match all files, and is then replaced by the corresponding file name.

Find all `.txt` files in the `home` directory and delete them

```shell
find $HOME/. -name "*.txt" -ok rm {} \;
```

In the above example, **-ok** behaves the same as **-exec**, but prompts whether to perform the corresponding operation.

Find all `.txt` files in the current directory and concatenate them into the `all.txt` file

```shell
find . -type f -name "*.txt" -exec cat {} \;> /all.txt
```

Find all .txt files in the current directory or its subdirectories, but skip the subdirectory sk

```shell
find . -path "./sk" -prune -o -name "*.txt" -print
```

> **Note**: ./sk must not be written as ./sk/, otherwise it has no effect.

Ignore two directories

```shell
find . \( -path ./sk -o  -path ./st \) -prune -o -name "*.txt" -print
```

> **Note**: If a relative path is used, `./` must be added.

To list all zero-length files

```shell
find . -empty
```

Count lines of code

```shell
find . -name "*.c"|xargs cat|grep -v ^$|wc -l # Count lines of code, excluding blank lines
```

Other examples

```shell
find ~ -name '*jpg' # Find all jpg files in the home directory. The -name option restricts results to files matching the given pattern.
find ~ -iname '*jpg' # -iname is like -name, but case-insensitive
find ~ ( -iname 'jpeg' -o -iname 'jpg' ) # Some images may have the .jpeg extension. Fortunately, we can combine patterns with "or" (represented by -o).
find ~ \( -iname '*jpeg' -o -iname '*jpg' \) -type f # What if you have directories ending in jpg? (Why you would name a directory bucketofjpg instead of pictures is beyond the scope of this article.) We use the -type option to modify our command to find files.
find ~ \( -iname '*jpeg' -o -iname '*jpg' \) -type d # Maybe you want to find those oddly named directories so you can rename them later
```
