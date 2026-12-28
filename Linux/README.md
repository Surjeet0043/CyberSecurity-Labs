# Linux Fundamentals - Lab 01


## Objective
Learn basic Linux navigation and file inspection commands.


## Environment
- OS: Kali Linux
- Shell: Bash


## Commands Practiced
| Command | Purpose |
|---------|---------|
| `pwd` | Display current directory |
| `touch` | Create a empty file |
| `ls -la` | List all files, including hidden files |
| `mkdir` | Create a empty directory |
| `cd` | Change directory |
| `whoami` | Display current username |
| `uname -a` | Display system information |
| `file` | Identify file type |
| `cat` | Display file contents |


## Practical Tasks

1. Check the current working directory.
2. List all files, including hidden files.
3. Identify the current user.
4. Display Linux system information.
5. Inspect the file type of /etc/passwd.


## Observations

```
┌──(surjeet㉿kali)-[~/Desktop/Linux]
└─$ pwd
/home/surjeet/Desktop/Linux

┌──(surjeet㉿kali)-[~/Desktop/Linux]
└─$ ls -la
total 8
drwxrwxr-x  2 surjeet surjeet 4096 Dec 28 10:42 .
drwxr-xr-x 10 surjeet surjeet 4096 Dec 28 10:39 ..
-rw-rw-r--  1 surjeet surjeet    0 Dec 28 10:42 hello.txt

┌──(surjeet㉿kali)-[~/Desktop/Linux]
└─$ whoami
surjeet

┌──(surjeet㉿kali)-[~/Desktop/Linux]
└─$ uname -a
Linux kali 7.3.7+kali.3-amd64 #1 SMP PREEMPT_DYNAMIC Kali 7.3.7-1kali4 (2026-12-14) x86_64 GNU/Linux

┌──(surjeet㉿kali)-[~/Desktop/Linux]
└─$ file /etc/passwd
/etc/passwd: ASCII text
```

## Key Learnings

- Linux navigation commands.
- Basic file inspection.
- Understanding the Linux environment.


## Disclaimer
> All practical activities are performend in my own authorized lab environment.
