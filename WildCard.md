**Linux wildcards** (also called **globbing patterns**) are special characters that the shell expands into matching file and directory names before running a command.

### Core Wildcards

| **Wildcard** | **Meaning** | **Example** | **Matches** |
|---|---|---|---|
| **`*`** | Zero or more characters | `ls *.txt` | `notes.txt`, `report.txt`, `.txt` |
| **`?`** | Exactly one character | `ls file?.log` | `file1.log`, `fileA.log` (not `file10.log`) |
| **`[...]`** | Any single character inside the brackets | `ls report[1-3].pdf` | `report1.pdf`, `report2.pdf`, `report3.pdf` |
| **`[!...]`** or **`[^...]`** | Any single character *not* inside the brackets | `ls file[!0-9].txt` | `fileA.txt` (not `file1.txt`) |

### Useful Extras & Shell Expansions
* **Brace expansion (`{...}`).** Generates arbitrary strings rather than just matching existing files (e.g., `touch file{1..3}.txt` creates `file1.txt`, `file2.txt`, and `file3.txt`).
* **Recursive globbing (`**`).** Matches across subdirectories when enabled in Bash via `shopt -s globstar` (e.g., `ls **/*.log`).
* **POSIX character classes.** Inside brackets, you can use standardized sets like `[[:digit:]]`, `[[:alpha:]]`, or `[[:upper:]]` (e.g., `ls [[:upper:]]*` lists files starting with a capital letter).

### Key Rules to Remember
* **The shell expands them first.** Commands like `ls`, `cp`, or `rm` never see the wildcard character; they only receive the final list of matched filenames.
* **Hidden files are ignored.** A leading `*` will not match dotfiles (like `.bashrc`) unless you explicitly start the pattern with a dot (`.*`) or enable `dotglob`.
* **Wildcards are not Regular Expressions (Regex).** While they share symbols like `*` and `?`, their rules differ—globbing matches filenames, whereas regex matches text patterns inside tools like `grep` or `sed`.
* **Preview before deleting.** Always test a wildcard pattern with `ls` or `echo` before running destructive commands like `rm` or `mv`.
