# samsh

A Unix shell written in C. It runs programs, connects them with pipes, redirects input and output, and does job control: background jobs, Ctrl+Z to stop a job, and `fg` and `bg` to bring it back. It also has its own built-in commands for moving around (`hop`), listing files (`reveal`), command history (`log`) and managing processes (`activities`, `ping`).

Built for the Operating Systems and Networks course at IIIT Hyderabad (Monsoon 2025). About 1,250 lines of C, using only POSIX system calls.

## Build and run

Linux or macOS, with gcc and make:

```bash
make
./shell.out
```

It compiles with `-std=c99 -Wall -Wextra -Werror`. `make clean` removes the build files.

The prompt looks like `<user@host:~/some/dir>`. `~` is the directory the shell was started in, not your home directory.

## What it supports

**Command lines**

```bash
cat notes.txt | grep todo | wc -l         # pipes, any number of stages
sort < names.txt > sorted.txt             # input and output redirection
echo done >> log.txt                      # append
make ; ./shell.out                        # run one after another
sleep 30 &                                # run in the background
```

Each line is checked against a small grammar before it runs (command groups joined by `;` and `&`, each group a pipeline of commands with optional redirections), and a malformed line prints `Invalid Syntax!` instead of running half of it.

**Built-in commands**

| Command | What it does |
|---|---|
| `hop [dir ...]` | change directory. Takes `~`, `.`, `..`, `-` (previous directory) and several paths in a row |
| `reveal [-a] [-l] [dir]` | list a directory. `-a` includes hidden files, `-l` prints one per line |
| `log` | show the last 15 commands, kept across sessions in `.shell_log` |
| `log purge` | clear the history |
| `log execute <n>` | run the n-th most recent command again |
| `activities` | list the processes started by this shell, sorted by name, with Running or Stopped |
| `ping <pid> <signal>` | send a signal to a process (the number is taken modulo 32) |
| `fg [job]`, `bg [job]` | bring a job to the foreground, or resume a stopped job in the background |

**Signals**

- Ctrl+C stops the foreground job but not the shell.
- Ctrl+Z stops the foreground job and puts it in the job list, where `fg` or `bg` can continue it.
- Ctrl+D exits, killing any jobs that are still running.

## How it works

- Each pipeline runs in its own process group. The first child's PID becomes the group ID and the other stages join it with `setpgid`, so Ctrl+C and Ctrl+Z reach every process in the pipeline (`kill(-pgid, sig)`) and never the shell itself.
- Pipes are set up with two alternating pipe pairs, so a pipeline of any length only needs two open pipes at a time. Each child sets up its own `dup2` redirections and restores the default signal handlers before `execvp`.
- The shell waits for foreground jobs with `waitpid(..., WUNTRACED)`, so it notices when a job is stopped rather than finished. Background jobs are checked with `WNOHANG` before each prompt, and the shell prints whether each finished job exited normally.
- Jobs are kept in a linked list with their PID, command and state.

## Code layout

```
src/main.c       main loop, running pipelines, signals, background job checks
src/parser.c     grammar check for a command line
src/builtins.c   hop, reveal, log
src/jobs.c       job list, activities, ping, fg, bg
src/input.c      reading and splitting input
src/prompt.c     the prompt
include/         headers
```
