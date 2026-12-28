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
| `touch` | Create an empty file |
| `ls -la` | List all files, including hidden files |
| `mkdir` | Create a new directory |
| `cd` | Change directory |
| `whoami` | Display current username |
| `uname -a` | Display system information |
| `file` | Identify file type |
| `cat` | Display file contents |
| `echo` | Display text, or write it to a file using '>' |
| `>>` | Append text to the end of a file |


## Practical Tasks
1. Check the current working directory.
2. List all files, including hidden files.
3. Identify the current user.
4. Display Linux system information.
5. Inspect the file type of /etc/passwd.


## Observations
```
1. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ pwd
   /home/surjeet/Desktop/Linux

┌──(surjeet㉿kali)-[~/Desktop/Linux]
└─$ touch hello.txt

2. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ ls -la
   total 8
   drwxrwxr-x  2 surjeet surjeet 4096 Dec 28 10:42 .
   drwxr-xr-x 10 surjeet surjeet 4096 Dec 28 10:39 ..
   -rw-rw-r--  1 surjeet surjeet    0 Dec 28 10:42 hello.txt

┌──(surjeet㉿kali)-[~/Desktop/Linux]
└─$ echo "Hello Everyone!" > hello.txt

┌──(surjeet㉿kali)-[~/Desktop/Linux]
└─$ cat hello.txt 
Hello Everyone!

┌──(surjeet㉿kali)-[~/Desktop/Linux]
└─$ echo Learning Linux >> hello.txt
┌──(surjeet㉿kali)-[~/Desktop/Linux]
└─$ cat hello.txt                                                                                                   
Hello Everyone!
Learning Linux

3. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ whoami
   surjeet

4. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ uname -a
   Linux kali 7.3.7+kali.3-amd64 #1 SMP PREEMPT_DYNAMIC Kali 7.3.7-1kali4 (2026-12-14) x86_64 GNU/Linux

5. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ file /etc/passwd
   /etc/passwd: ASCII text

┌──(surjeet㉿kali)-[~/Desktop/Linux]
└─$ mkdir demo-dir && cd demo-dir
┌──(surjeet㉿kali)-[~/Desktop/Linux/demo-dir]
└─$ pwd
/home/surjeet/Desktop/Linux/demo-dir
```


## Key Learnings
- Linux navigation commands.
- Basic file inspection.
- Understanding the Linux environment.
- Creating empty files.
- Creating and managing directories.


## Disclaimer
> All practical activities are performed in my own authorized lab environment.


---


# Linux Fundamentals - Lab 02


## Objective
Learn basic Linux file and directory management commands.


## Environment
- OS: Kali Linux
- Shell: Bash


## Commands Practiced
| Command | Purpose |
|---------|---------|
| ` ls -l` | List files with detailed information |
| `cp` | Copy files |
| `mv` | Move or rename files |
| `rm` | Remove files |
| `tree` | Display files and directories in a hierarchical tree structure |


## Practical Tasks
1. Create three empty files using touch.
2. Create a copy of file1.txt named backup.txt.
3. Rename file2.txt to renamed.txt.
4. Create a directory named documents.
5. Move file3.txt into the documents directory.
6. Remove backup.txt.
7. Verify the final directory structure.


## Observations
```
1. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ touch file1 file2 file3

┌──(surjeet㉿kali)-[~/Desktop/Linux]
└─$ ls -l
total 8
drwxrwxr-x 2 surjeet surjeet 4096 Dec 28 10:42 demo-dir
-rw-rw-r-- 1 surjeet surjeet    0 Dec 28 15:45 file1
-rw-rw-r-- 1 surjeet surjeet    0 Dec 28 15:45 file2
-rw-rw-r-- 1 surjeet surjeet    0 Dec 28 15:45 file3
-rw-rw-r-- 1 surjeet surjeet   24 Dec 28 11:32 hello.txt

2. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ cp file1 backup.txt

3. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ mv file2 renamed.txt

4. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ mkdir documents

5. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ mv file3 documents/

6. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ rm backup.txt

7. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ tree
   .
   ├── demo-dir
   ├── documents
   │   └── file3
   ├── file1
   ├── hello.txt
   └── renamed.txt
```


## Key Learnings
- Creating and managing directories.
- Copying and renaming files.
- Moving files between directories.
- Removing files safely.


## Disclaimer
> All practical activities are performed in my own authorized lab environment.