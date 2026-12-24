# OverTheWire Bandit: Levels 0 to 10

Write-up of my progress through the [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) wargame, which teaches Linux command-line basics over SSH.

> Passwords are intentionally **not** published here. Placeholders like `<path-found>` replace values specific to the game. Screenshots have passwords hidden or blurred.

## Skills practised

- SSH access on a custom port
- File navigation and hidden files
- Searching with `find` and `grep`
- Text processing with `sort`, `uniq`, `strings`
- Decoding Base64
- Redirecting errors with `2>/dev/null`

## Connection

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

## Level 0 to Level 1

**Goal:** Log in to the game server over SSH and read the `readme` file in the home directory.

**Commands:**

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
ls
cat readme
```

**What I learned:** `ls` shows the file and `cat` prints it. Learned how SSH on a non-default port works (`-p 2220`).

![Bandit Level 0](screenshots/level-00-ssh-login.png.png)

## Level 1 to Level 2

**Goal:** The password is in a file named `-` in the home directory.

**Commands:**

```bash
ls
cat ./-
```

**What I learned:** A bare `-` is read as stdin by many commands, so the path `./-` makes the shell treat it as a file.

![Bandit Level 1](screenshots/level-01-dash-file.png.png)

## Level 2 to Level 3

**Goal:** The password is in a file whose name contains spaces.

**Commands:**

```bash
ls
cat "spaces in this filename"
```

**What I learned:** Quote the name (or escape each space with `\`) so the shell passes it as one argument.

![Bandit Level 2](screenshots/level-02-spaces-filename.png.png)

## Level 3 to Level 4

**Goal:** The password is in a hidden file inside the `inhere` directory.

**Commands:**

```bash
cd inhere
ls -a
cat ./.<hidden-file-name>
```

**What I learned:** Files starting with `.` are hidden. `ls -a` lists them.

![Bandit Level 3](screenshots/level-03-hidden-file.png.png)

## Level 4 to Level 5

**Goal:** The password is in the only human-readable file in `inhere`.

**Commands:**

```bash
cd inhere
file ./*
cat ./<file-marked-ASCII-text>
```

**What I learned:** `file` identifies the type of each file. Only one is `ASCII text`, the rest are data.

![Bandit Level 4](screenshots/level-04-file-types.png.png)

## Level 5 to Level 6

**Goal:** The password is in a file that is human-readable, 1033 bytes, and not executable.

**Commands:**

```bash
cd inhere
find . -type f -size 1033c ! -executable
cat <path-found>
```

**What I learned:** `find` filters by type, size (`c` means bytes) and permissions. `!` negates a test.

![Bandit Level 5](screenshots/level-05-find-size.png.png)

## Level 6 to Level 7

**Goal:** The password is somewhere on the server, owned by user `bandit7`, group `bandit6`, and 33 bytes in size.

**Commands:**

```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
cat <path-found>
```

**What I learned:** Searching from `/` produces many permission errors. `2>/dev/null` hides them.

![Bandit Level 6](screenshots/level-06-find-user-group.png.png)

## Level 7 to Level 8

**Goal:** The password is in `data.txt` next to the word `millionth`.

**Commands:**

```bash
grep millionth data.txt
```

**What I learned:** `grep` searches a large file for a keyword and prints the matching line.

![Bandit Level 7](screenshots/level-07-grep.png.png)

## Level 8 to Level 9

**Goal:** The password is the only line in `data.txt` that appears once.

**Commands:**

```bash
sort data.txt | uniq -u
```

**What I learned:** `uniq` only compares adjacent lines, so the data must be sorted first. `-u` prints unique lines.

![Bandit Level 8](screenshots/level-08-sort-uniq.png.png)

## Level 9 to Level 10

**Goal:** The password is in one of the few human-readable strings in `data.txt`, preceded by several `=` characters.

**Commands:**

```bash
strings data.txt | grep "=="
```

**What I learned:** `strings` pulls readable text out of binary data and `grep` narrows it down.

![Bandit Level 9](screenshots/level-09-strings.png.png)

## Level 10 to Level 11

**Goal:** The password is in `data.txt` and is Base64 encoded.

**Commands:**

```bash
base64 -d data.txt
```

**What I learned:** `base64 -d` decodes the text back to the original.

![Bandit Level 10](screenshots/level-10-base64.png.png)
