<div align="center">

# 🐧 Linux Fundamentals

### Linux commands from scratch: a visual guide for testers

![Lessons](https://img.shields.io/badge/lessons-17-2563EB?style=for-the-badge)
![Level](https://img.shields.io/badge/level-beginner-047857?style=for-the-badge)
![Commands](https://img.shields.io/badge/commands-60%2B-C2410C?style=for-the-badge)

One day you will land on a server with no mouse and no UI.<br>
This guide takes you from your first `pwd` to SSH, cron and background processes,<br>
with diagrams, the exact command to type, and a small task to try on every lesson.

</div>

---

## 🗺️ Your route through this guide

```mermaid
flowchart LR
    A[">_ Terminal<br/>Lessons 1-5"] --> B["📂 Files and text<br/>Lessons 6-12"]
    B --> C["☁️ Servers<br/>Lessons 13-15"]
    C --> D["⏰ Automate<br/>Lessons 16-17"]
    D --> E["📋 Cheat sheet"]
    style A fill:#EFF6FF,stroke:#1D4ED8,color:#1D4ED8
    style B fill:#ECFDF5,stroke:#047857,color:#047857
    style C fill:#FEF2F2,stroke:#B91C1C,color:#B91C1C
    style D fill:#F5F3FF,stroke:#6D28D9,color:#6D28D9
    style E fill:#FEF9C3,stroke:#854D0E,color:#854D0E
```

> [!NOTE]
> Every lesson has the same shape: **what it is** → **diagram** → **commands** → **example** → **Try it** → **Remember**.

---

## Part 1 · The terminal

### 01. Your first look at the terminal

When you open a terminal you see a line like `tester@laptop:~$`. Here is what each part means.

```mermaid
flowchart LR
    U["tester<br/><i>username</i>"] --- D["@laptop<br/><i>device name</i>"] --- L[":~<br/><i>home folder</i>"] --- P["$<br/><i>ready to type</i>"]
    style U fill:#ECFDF5,stroke:#047857
    style D fill:#EFF6FF,stroke:#1D4ED8
    style L fill:#FFF7ED,stroke:#C2410C
    style P fill:#F5F3FF,stroke:#6D28D9
```

| Command | What it does |
| :--- | :--- |
| `pwd` | Present Working Directory: where am I right now? |
| `whoami` | Which user am I logged in as? |
| `ls` | List what is inside this folder |
| `clear` | Clean the screen |

**Reading `ls -F` output:**

| You see | It is |
| :--- | :--- |
| `notes.txt` | a file |
| `reports/` | a folder |
| `link@` | a shortcut (symlink) |
| *(nothing)* | the folder is empty |

```console
tester@linux:~$ whoami
tester
tester@linux:~$ pwd
/home/tester
```

**Try it**
- [ ] Type `pwd`, then `whoami`. Do they match your prompt?

> [!TIP]
> **Remember:** `pwd` = where you are. `ls` = what is here.

<div align="right"><a href="#02-folders-create-and-move-around">Next: Folders →</a></div>

---

### 02. Folders: create and move around

```mermaid
flowchart LR
    H["/home/tester"] -- "cd reports" --> R["/home/tester/reports"]
    R -- "cd .." --> H
    style H fill:#F8FAFC,stroke:#334155
    style R fill:#ECFDF5,stroke:#047857
```

| Command | What it does |
| :--- | :--- |
| `mkdir reports` | Create a folder |
| `mkdir f1 f2 f3` | Create several at once. A space separates names |
| `mkdir "test data"` | Folder name with a space? Wrap it in quotes |
| `cd reports` | Go into a folder. Press <kbd>Tab</kbd> to autocomplete |
| `cd ..` | Go back up one level |

```console
tester@linux:~$ mkdir reports
tester@linux:~$ cd reports
tester@linux:~/reports$ pwd
/home/tester/reports
```

**Try it**
- [ ] Make a folder called `practice`, go in, then come back out.

> [!TIP]
> **Remember:** <kbd>Tab</kbd> completes names. Spaces split names, so quote them.

<div align="right"><a href="#03-files-create-and-write">Next: Files →</a></div>

---

### 03. Files: create and write

| Command | What it does |
| :--- | :--- |
| `touch notes.txt` | Create an empty file. Always add the extension (`.txt`, `.java`) |
| `echo "hi" > notes.txt` | Write text into the file. **Replaces** what was there |
| `echo "bye" >> notes.txt` | Add text to the **end** of the file |

These two arrows are called **output redirection operators**. Same file, very different result:

```mermaid
flowchart LR
    subgraph AP[">> appends"]
        direction LR
        B1["hi"] -- "echo bye >> notes.txt" --> B2["hi<br/>bye"]
    end
    subgraph OW["> overwrites"]
        direction LR
        A1["old line 1<br/>old line 2"] -- "echo hi > notes.txt" --> A2["hi"]
    end
    style OW fill:#FEF2F2,stroke:#B91C1C
    style AP fill:#ECFDF5,stroke:#047857
```

**Try it**
- [ ] Write two lines into `todo.txt` with `>>`, then `cat` it.

> [!TIP]
> **Remember:** `>` replaces the file. `>>` adds to the end.

<div align="right"><a href="#04-text-editors-nano-vs-vi">Next: Editors →</a></div>

---

### 04. Text editors: nano vs vi

<table>
<tr>
<th width="50%">nano: simple, for quick edits</th>
<th width="50%">vi: faster and more powerful</th>
</tr>
<tr>
<td>

```bash
nano notes.txt
```

- Opens the file, or creates it if missing
- <kbd>Ctrl</kbd> + <kbd>O</kbd> then <kbd>Enter</kbd> to save
- <kbd>Ctrl</kbd> + <kbd>X</kbd> to exit

</td>
<td>

```bash
vi notes.txt
```

- Press <kbd>i</kbd> to start typing
- <kbd>Esc</kbd> then `:wq` to save and quit
- `:q!` to quit without saving

</td>
</tr>
</table>

**The vi loop (where everyone gets stuck):**

```mermaid
flowchart LR
    O["vi file.txt"] --> N1["Normal mode"]
    N1 -- "press i" --> I["Insert mode<br/><i>now you can type</i>"]
    I -- "press Esc" --> N2["Normal mode"]
    N2 -- "type :wq" --> S["Saved and closed"]
    style I fill:#ECFDF5,stroke:#047857
    style S fill:#F5F3FF,stroke:#6D28D9
```

| Key | Meaning |
| :---: | :--- |
| `:w` | write (save) |
| `:q` | quit |
| `!` | force it |

**Try it**
- [ ] Open a file in `vi`, press <kbd>i</kbd>, type your name, save with `:wq`.

> [!TIP]
> **Remember:** In vi you cannot type until you press <kbd>i</kbd>.

<div align="right"><a href="#05-deleting-files-and-folders">Next: Deleting →</a></div>

---

### 05. Deleting files and folders

> [!WARNING]
> There is **no recycle bin**. Once a file is deleted in Linux, you cannot get it back.

```mermaid
flowchart TD
    Q{"Is the folder empty?"}
    Q -- Yes --> R["rmdir old/<br/><i>safe: refuses if not empty</i>"]
    Q -- No --> F["rm -rf old/<br/><i>deletes everything inside</i>"]
    style R fill:#ECFDF5,stroke:#047857
    style F fill:#FEF2F2,stroke:#B91C1C
```

| Command | What it does |
| :--- | :--- |
| `rmdir old/` | Remove a folder. Only works if it is empty |
| `rmdir old/ tmp/` | Remove several empty folders (space between) |
| `rm notes.txt` | Delete a file |
| `rm -rf reports` | Delete a folder and everything inside it |
| `rm -rf test\ data` | Name with a space: escape it with a backslash |

| Flag | Meaning |
| :---: | :--- |
| `-r` | recursive: go into every subfolder |
| `-f` | force: do not ask |

**Try it**
- [ ] Try `rmdir` on an empty folder and a full one. What happens?

> [!CAUTION]
> **Remember:** Read the path twice before you press <kbd>Enter</kbd> on `rm -rf`.

<div align="right"><a href="#06-ls-flags-you-will-actually-use">Next: ls flags →</a></div>

---

## Part 2 · Files and text

### 06. ls flags you will actually use

Plain `ls` shows names only. Add a flag to see more.

| Command | What it does |
| :--- | :--- |
| `ls -l` | Long listing: permissions, owner, size, date |
| `ls -lr` | Long listing in reverse order |
| `ls -lt` | Sorted by time, newest first |
| `ls -la` | Show hidden files too (names starting with a dot) |
| `ls -lh` | Human readable sizes: KB, MB, GB instead of bytes |

**What `ls -l` is telling you:**

```text
-rw-r--r--   1   tester   qa   4.0K   Dec 14   app.log
└────┬────┘      └──┬──┘       └─┬─┘  └──┬──┘  └──┬──┘
 permissions      owner         size    date     name
```

```mermaid
flowchart LR
    G[".gitignore<br/><i>starts with a dot</i>"] --> L1["ls<br/><i>does not show it</i>"] --> L2["ls -la<br/><i>shows it</i>"]
    style G fill:#F5F3FF,stroke:#6D28D9
    style L2 fill:#ECFDF5,stroke:#047857
```

**Try it**
- [ ] Run `ls -la` in your home folder. Any hidden files?

> [!TIP]
> **Remember:** A dot in front = hidden. `-a` reveals it.

<div align="right"><a href="#07-read-files-cat-head-tail">Next: Read files →</a></div>

---

### 07. Read files: cat, head, tail

```mermaid
flowchart LR
    F["app.log<br/>line 1 ... line 100"]
    F -- "head" --> H["first 10 lines"]
    F -- "cat" --> C["everything"]
    F -- "tail" --> T["last 10 lines<br/><i>newest, in logs</i>"]
    style H fill:#ECFDF5,stroke:#047857
    style T fill:#FFF7ED,stroke:#C2410C
```

| Command | What it does |
| :--- | :--- |
| `cat notes.txt` | View the whole file |
| `cat > notes.txt` | Create a file: type, then <kbd>Ctrl</kbd> + <kbd>D</kbd> to save |
| `cat a.txt b.txt` | View several files one after another |
| `cat a.txt >> b.txt` | Append the content of `a.txt` to `b.txt` |
| `cat -n notes.txt` | Show line numbers |
| `tac notes.txt` | Print lines in reverse (last line first) |
| `head app.log` | First 10 lines |
| `tail app.log` | Last 10 lines |
| `tail -n 15 app.log` | Choose how many with `-n` |

**Try it**
- [ ] Print only the last 5 lines of a log with `tail -n 5`.

> [!TIP]
> **Remember:** `cat` prints everything. `head` and `tail` print a part.

<div align="right"><a href="#08-copy-move-rename-cp-and-mv">Next: cp and mv →</a></div>

---

### 08. Copy, move, rename: cp and mv

```mermaid
flowchart LR
    subgraph CP["cp = copy"]
        direction LR
        C1["docs/a.txt"] -- "cp" --> C2["docs/a.txt<br/>backup/a.txt"]
    end
    subgraph MV["mv = move"]
        direction LR
        M1["docs/a.txt"] -- "mv" --> M2["backup/a.txt"]
    end
    style CP fill:#EFF6FF,stroke:#1D4ED8
    style MV fill:#FFF7ED,stroke:#C2410C
```

| Command | What it does |
| :--- | :--- |
| `cp a.txt b.txt` | Copy a file into a new file |
| `cp -r src/ backup/` | Copy a folder. Folders need `-r` |
| `cp a.txt /home/tester/docs/` | Copy to another path |
| `mv logs/ /home/tester/old/` | Move a folder to another path |
| `mv a.txt ../` | Move up to the parent folder |
| `mv old.txt new.txt` | Rename a file |

> [!NOTE]
> Paths use forward slashes: `/home/tester/docs/`. A folder name with a space needs a backslash: `My\ Folder`.

**Try it**
- [ ] Copy `notes.txt` to `backup.txt`, then rename the copy.

> [!TIP]
> **Remember:** `cp` keeps the original. `mv` does not. Rename = `mv`.

<div align="right"><a href="#09-grep-find-text-inside-files">Next: grep →</a></div>

---

### 09. grep: find text inside files

`grep` = **G**lobal **R**egular **E**xpression **P**rint. It finds text *inside* files.

| Flag | Meaning | Flag | Meaning |
| :---: | :--- | :---: | :--- |
| `-i` | ignore upper / lower case | `-A 2` | 2 lines **A**fter each match |
| `-c` | count matching lines | `-B 5` | 5 lines **B**efore each match |
| `-v` | invert: lines that do NOT match | `-C 3` | 3 lines before and after |
| `-w` | whole word only | `-l` | list only the file names |

| Command | What it does |
| :--- | :--- |
| `grep -i "error" app.log` | Find error, Error, ERROR |
| `grep -ic "error" *.log` | Count matches in every `.log` file |
| `grep -il "timeout" *.txt` | Which files mention timeout? |

```console
tester@linux:~$ grep -in "error" app.log
12: ERROR Payment failed
48: Error timeout on /login
```

**Try it**
- [ ] Search a log for `error` with and without `-i`. Compare.

> [!TIP]
> **Remember:** `grep -i` is the one you will type most.

<div align="right"><a href="#10-sort-lines-and-find-files">Next: sort and find →</a></div>

---

### 10. Sort lines and find files

```mermaid
flowchart LR
    Q["What are you looking for?"]
    Q -- "text inside files" --> G["grep"]
    Q -- "files or folders by name" --> F["find"]
    style G fill:#F5F3FF,stroke:#6D28D9
    style F fill:#EFF6FF,stroke:#1D4ED8
```

**Sort the lines of a file**

| Command | What it does |
| :--- | :--- |
| `sort names.txt` | A to Z (ascending) |
| `sort -r names.txt` | Z to A (reverse, descending) |
| `sort -n scores.txt` | Numbers in numeric order (2 before 10) |

**Find files and folders**

| Command | What it does |
| :--- | :--- |
| `find . -name "*.java"` | Every `.java` file under this folder |
| `find . -name "src"` | A file or folder called `src` |
| `find . -type d` | Only directories |
| `find . -type f` | Only files |

**Try it**
- [ ] Find every `.txt` file under your home folder.

> [!TIP]
> **Remember:** `grep` searches text. `find` searches names.

<div align="right"><a href="#11-compare-files-reuse-commands">Next: Compare →</a></div>

---

### 11. Compare files, reuse commands

| | `cmp` | `diff` |
| :--- | :--- | :--- |
| **Compares** | byte by byte | line by line |
| **Made for** | binary files | text files |
| **Shows** | the first place they differ | exactly what changed |
| **Example** | `cmp a.bin b.bin` | `diff v1.txt v2.txt` |

```diff
  item=shoes
- price=10
+ price=12
  stock=4
```

**Reuse what you already typed**

| Command | What it does |
| :--- | :--- |
| `history` | List your previous commands |
| <kbd>↑</kbd> | Up arrow brings back the last command |

**Try it**
- [ ] Make two files that differ by one word, then `diff` them.

> [!TIP]
> **Remember:** Text files: `diff`. Binary files: `cmp`.

<div align="right"><a href="#12-awk-pull-out-columns">Next: awk →</a></div>

---

### 12. awk: pull out columns

`awk` reads a file line by line and splits each line into columns. `$1` is the first column, `$2` the second, and so on.

```mermaid
flowchart TD
    L["alice 25 qa"] --> C1["$1<br/>alice"]
    L --> C2["$2<br/>25"]
    L --> C3["$3<br/>qa"]
    style C1 fill:#EFF6FF,stroke:#1D4ED8
    style C2 fill:#ECFDF5,stroke:#047857
    style C3 fill:#FFF7ED,stroke:#C2410C
```

| Command | What it does |
| :--- | :--- |
| `awk --version` | Check awk is installed |
| `awk '{print $1}' team.txt` | Print the first column of every line |
| `awk -F',' '{print $2}' users.csv` | Split by comma instead of space, print column 2 |

```console
tester@linux:~$ awk -F',' '{print $2}' users.csv
name
Alice
Rahim
```

**Try it**
- [ ] Make a file of names and ages. Print only the ages.

> [!TIP]
> **Remember:** awk sees every line as columns: `$1`, `$2`, `$3`.

<div align="right"><a href="#13-ssh-into-an-aws-ec2-server">Next: SSH →</a></div>

---

## Part 3 · Servers

### 13. SSH into an AWS EC2 server

Practise on a real Linux server for free: AWS console → Services → Compute → EC2.

```mermaid
flowchart LR
    S1["1. Launch instance<br/><i>Ubuntu, free tier</i>"] --> S2["2. Instance type<br/><i>t3.micro, 8 GB</i>"]
    S2 --> S3["3. Key pair<br/><i>RSA, .pem</i>"]
    S3 --> S4["4. Launch + copy<br/><i>Public DNS</i>"]
    S4 --> S5["5. chmod 400<br/><i>lock the key</i>"]
    S5 --> S6["6. ssh -i<br/><i>you are in</i>"]
    style S6 fill:#ECFDF5,stroke:#047857
```

```console
tester@laptop:~$ chmod 400 "LinuxServerKey.pem"
tester@laptop:~$ ssh -i "LinuxServerKey.pem" ubuntu@ec2-xx.compute.amazonaws.com
ubuntu@ip-172-31:~$
```

| Protocol | Full name | Connects you to |
| :--- | :--- | :--- |
| **SSH** | Secure Shell | a **Linux** server |
| **RDP** | Remote Desktop Protocol | a **Windows** machine |

**Try it**
- [ ] Launch a free-tier server, log in with `ssh -i`, then stop it.

> [!IMPORTANT]
> **Remember:** Done practising? **Stop the instance** to stay in the free tier.

<div align="right"><a href="#14-get-files-and-tools-on-the-server">Next: scp, wget, apt →</a></div>

---

### 14. Get files and tools on the server

```mermaid
flowchart LR
    L["💻 Your laptop"] -- "scp (upload)" --> S["🖥️ Server<br/>/home/ubuntu"]
    I["🌐 Internet"] -- "wget (download)" --> S
    A["📦 Packages"] -- "sudo apt install" --> S
    style S fill:#ECFDF5,stroke:#047857
```

| Command | What it does |
| :--- | :--- |
| `scp -i "key.pem" report.txt ubuntu@DNS:/home/ubuntu` | Upload a file. Run it from your **laptop**, not the server |
| `wget "https://link-to-file"` | Download a file from the internet |
| `sudo apt update` | First thing on a fresh server. `sudo` = run as admin |
| `sudo apt install openjdk-21-jdk` | Install Java 21 |
| `java --version` | Check it worked |
| `java -jar jenkins.war` | Start a `.war` file, for example Jenkins |

**Try it**
- [ ] Upload a file with `scp`, then check it with `ls` on the server.

> [!TIP]
> **Remember:** `scp` uploads. `wget` downloads. `apt` installs.

<div align="right"><a href="#15-run-find-and-stop-processes">Next: Processes →</a></div>

---

### 15. Run, find and stop processes

Close your terminal and normal commands stop. `nohup` (**no h**ang **up**) keeps a process running after you log out. The `&` at the end sends it to the background.

```mermaid
flowchart LR
    A["nano launch.sh<br/><i>create a script</i>"] --> B["java -jar jenkins.war<br/><i>write this inside</i>"]
    B --> C["nohup sh launch.sh &<br/><i>runs in background</i>"]
    C --> D["ps -ef<br/><i>find the PID</i>"]
    D --> E["kill 4821<br/><i>stop it</i>"]
    style C fill:#ECFDF5,stroke:#047857
    style E fill:#FEF2F2,stroke:#B91C1C
```

| Command | What it does |
| :--- | :--- |
| `nohup sh launch.sh &` | Run a script that survives logout |
| `ps -ef` | List every running process |
| `kill PID` | Stop a process by its ID |

```console
ubuntu@ip-172-31:~$ ps -ef | grep jenkins
ubuntu  4821  1  java -jar jenkins.war
ubuntu@ip-172-31:~$ kill 4821
```

**Try it**
- [ ] Start `sleep 300 &`, find it with `ps -ef`, then `kill` it.

> [!TIP]
> **Remember:** `nohup` + `&` = keeps running. `ps` finds it. `kill` stops it.

<div align="right"><a href="#16-compress-files-and-folders">Next: Compress →</a></div>

---

## Part 4 · Automate

### 16. Compress files and folders

```mermaid
flowchart LR
    F["📁 logs/<br/>mon.log, tue.log, wed.log"] -- "tar -czvf" --> T["📦 logs.tar.gz<br/><i>one small file</i>"]
    T -- "tar -xzvf" --> F2["📁 logs/<br/><i>back again</i>"]
    style T fill:#ECFDF5,stroke:#047857
```

<table>
<tr>
<th width="50%">gzip: one file</th>
<th width="50%">tar: a whole folder</th>
</tr>
<tr>
<td>

```bash
gzip app.log        # → app.log.gz
gunzip app.log.gz   # → app.log
```

Works on files only, not folders.

</td>
<td>

```bash
tar -czvf logs.tar.gz logs/   # pack
tar -xzvf logs.tar.gz         # unpack
```

</td>
</tr>
</table>

| Letter | Meaning |
| :---: | :--- |
| `c` | create an archive |
| `z` | compress with gzip |
| `v` | verbose: show the files |
| `f` | file name follows |
| `x` | extract (instead of `c`) |

**Try it**
- [ ] Pack a folder with `tar -czvf`, then unpack it.

> [!TIP]
> **Remember:** `gzip` = one file. `tar -czvf` = a whole folder.

<div align="right"><a href="#17-schedule-jobs-cron-and-at">Next: cron and at →</a></div>

---

### 17. Schedule jobs: cron and at

`cron` runs a command again and again on a schedule. Every cron line has 5 time fields, then the command.

```text
┌───────────── minute        (0 - 59)
│ ┌─────────── hour          (0 - 23)
│ │ ┌───────── day of month  (1 - 31)
│ │ │ ┌─────── month         (1 - 12)
│ │ │ │ ┌───── day of week   (0 - 7, Sunday is 0 or 7)
│ │ │ │ │
0 2 * * *   rm -rf /home/ubuntu/logs     # every day at 02:00
```

A `*` means "every".

| Command | What it does |
| :--- | :--- |
| `crontab -e` | Edit your cron jobs |
| `crontab -l` | List your cron jobs |
| `crontab -r` | Remove **all** your cron jobs |

| | `cron` | `at` |
| :--- | :--- | :--- |
| **Runs** | again and again | just once |
| **Set it up** | `crontab -e` | `at 18:46`, type the command, <kbd>Ctrl</kbd> + <kbd>D</kbd> |
| **See jobs** | `crontab -l` | `atq` |
| **Remove** | `crontab -r` | `atrm 2` (2 is the job id) |

**Try it**
- [ ] Use `at` to write "hello" to a file 2 minutes from now.

> [!TIP]
> **Remember:** `cron` = again and again. `at` = just once.

<div align="right"><a href="#-cheat-sheet">Next: Cheat sheet →</a></div>

---

## 📋 Cheat sheet

| Category | Commands |
| :--- | :--- |
| **Where am I** | `pwd` · `whoami` · `ls -la` · `clear` · `history` |
| **Folders** | `mkdir` · `cd` · `cd ..` · `rmdir` · `rm -rf` |
| **Files** | `touch` · `echo >` · `echo >>` · `nano` · `vi` · `rm` |
| **Read** | `cat` · `cat -n` · `tac` · `head` · `tail -n` |
| **Copy and move** | `cp` · `cp -r` · `mv` · `mv old new` |
| **Search** | `grep -i` · `grep -v` · `grep -C` · `find -name` · `find -type` |
| **Text** | `sort` · `sort -r` · `sort -n` · `awk` · `diff` · `cmp` |
| **Server** | `ssh -i` · `scp -i` · `wget` · `sudo apt` · `chmod 400` |
| **Processes** | `nohup ... &` · `ps -ef` · `kill PID` |
| **Archive** | `gzip` · `gunzip` · `tar -czvf` · `tar -xzvf` |
| **Schedule** | `crontab -e` · `crontab -l` · `at` · `atq` · `atrm` |

---

<div align="center">

### Which command did you learn first?

Open an issue or start a discussion and tell me.

If this helped you, ⭐ **star the repo** and share it with a tester friend.

<a href="#-linux-fundamentals">↑ Back to top</a>

</div>
