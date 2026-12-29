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

<<<<<<< HEAD
=======

>>>>>>> 9e912eb02df94dbd9e83b10b739758d4a48a0f4d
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
<<<<<<< HEAD
| `ls -l` | List files with detailed information and permissions |
=======
| `ls -l` | List files with detailed information |
>>>>>>> 9e912eb02df94dbd9e83b10b739758d4a48a0f4d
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
   └─$ touch file1.txt file2.txt file3.txt

<<<<<<< HEAD
   ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ ls -l
   total 8
   drwxrwxr-x 2 surjeet surjeet 4096 Dec 28 10:42 demo-dir
   -rw-rw-r-- 1 surjeet surjeet    0 Dec 28 15:45 file1.txt
   -rw-rw-r-- 1 surjeet surjeet    0 Dec 28 15:45 file2.txt
   -rw-rw-r-- 1 surjeet surjeet    0 Dec 28 15:45 file3.txt
   -rw-rw-r-- 1 surjeet surjeet   24 Dec 28 11:32 hello.txt
=======
┌──(surjeet㉿kali)-[~/Desktop/Linux]
└─$ ls -l
total 8
drwxrwxr-x 2 surjeet surjeet 4096 Dec 28 10:42 demo-dir
-rw-rw-r-- 1 surjeet surjeet    0 Dec 28 15:45 file1.txt
-rw-rw-r-- 1 surjeet surjeet    0 Dec 28 15:45 file2.txt
-rw-rw-r-- 1 surjeet surjeet    0 Dec 28 15:45 file3.txt
-rw-rw-r-- 1 surjeet surjeet   24 Dec 28 11:32 hello.txt
>>>>>>> 9e912eb02df94dbd9e83b10b739758d4a48a0f4d

2. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ cp file1.txt backup.txt

3. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ mv file2.txt renamed.txt

4. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ mkdir documents

5. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ mv file3.txt documents/

6. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ rm backup.txt

7. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ tree
   .
   ├── demo-dir
   ├── documents
   │   └── file3.txt
   ├── file1.txt
   ├── hello.txt
   └── renamed.txt
```


## Key Learnings
- Creating and managing directories.
- Copying and renaming files.
- Moving files between directories.
- Removing files safely.

---

# Linux Fundamentals - Lab 03


## Objective
Understand Linux file permissions and learn how to manage read, write, and execute permissions.


## Environment
- OS: Kali Linux
- Shell: Bash


## Commands Practiced
| Command | Purpose |
|---------|---------|
| `chmod` | Change file and directory permissions |
| `chown` | Change file or directory ownership |
| `chgrp` | Change group ownership |
| `stat` | Display detailed file or directory information |
| `id` | Display user and group IDs |
| `groups` | Display groups of the current user |
| `umask` | Display or set default permission mask |


## Permission Types
| Permission | Symbol | Numeric Value | Purpose |
|------------|--------|---------------|---------|
| `Read ` | r | 4 | Read file contents |
| `Write` | w | 2 | Modify file contents |
| `Execute` | x | 1 | Execute a file |
| `No Permission` | - | 0 | No access |


## Permission Categories
- u - Owner/User
- g - Group
- o - Others


## Practical Tasks
1. Create a test file.
2. Check existing file permissions using ls -l.
3. Grant execute permission using chmod.
4. Remove execute permission.
5. Set numeric permissions such as 644 and 755.
6. Display detailed ownership information using stat.
7. Check current user and group information using id and groups.
8. Create a test group and change file group ownership using chgrp.
9. Change file ownership using chown.
10. Understand default permissions usign umask.


## Observations
1. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ touch test

2. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ ls -l
   total 0
   -rw-rw-r-- 1 surjeet surjeet 0 Dec 29 15:26 test.txt

3. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ chmod +x test.txt

4. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ chmod -x test.txt

5. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ chmod 644 test.txt

   ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ chmod 755 test.txt

6. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ stat test.txt
     File: test.txt
     Size: 0               Blocks: 0          IO Block: 4096   regular empty file
   Device: 8,1     Inode: 3150353     Links: 1
   Access: (0755/-rwxr-xr-x)  Uid: ( 1000/ surjeet)   Gid: ( 1000/ surjeet)
   Access: 2026-12-29 15:29:27.141277271 +0530
   Modify: 2026-12-29 15:29:27.141277271 +0530
   Change: 2026-12-29 15:33:16.203172671 +0530
   Birth: 2026-12-29 15:29:27.141277271 +0530

7. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ id                                                                                                              
   uid=1000(surjeet) gid=1000(surjeet) groups=1000(surjeet),4(adm),20(dialout),24(cdrom),25(floppy),27(sudo),29(audio),30(dip),44(video),46(plugdev),100(users),101(netdev),103(scanner),116(bluetooth),121(lpadmin),124   (wireshark),130(kaboxer)

   ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ groups                                                                                                          
   surjeet adm dialout cdrom floppy sudo audio dip video plugdev users netdev scanner bluetooth lpadmin wireshark kaboxer

8. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ sudo groupadd test                                                                                              

   ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ sudo chgrp test test.txt

9. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ sudo chown root test.txt

10. ┌──(surjeet㉿kali)-[~/Desktop/Linux]     #### Check current umask
   └─$ umask
   0002

   ┌──(surjeet㉿kali)-[~/Desktop/Linux]         #### Check current umask in Symbolic format
   └─$ umask -S
   u=rwx,g=rwx,o=rx

   ┌──(surjeet㉿kali)-[~/Desktop/Linux]         #### Change umask
   └─$ umask 0027


## Key Learnings
- Understanding Linux permission types.
- Understanding user, group, and others.
- Changing permissions using chmod, chown and chgrp.
- Reading symbolic and numeric permission values.
- Understanding basic Linux access control.


## Disclaimer
> All practical activities are performed in my own authorized lab environment.
