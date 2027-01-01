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
| `ls -l` | List files with detailed information and permissions |
| `cp` | Copy files |
| `mv` | Move or rename files |
| `rm` | Remove files |
| `tree` | Display files and directories in a hierarchical tree structure |


## Practical Tasks
1. Create three empty files using `touch`.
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

   ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ ls -l
   total 8
   drwxrwxr-x 2 surjeet surjeet 4096 Dec 28 10:42 demo-dir
   -rw-rw-r-- 1 surjeet surjeet    0 Dec 28 15:45 file1.txt
   -rw-rw-r-- 1 surjeet surjeet    0 Dec 28 15:45 file2.txt
   -rw-rw-r-- 1 surjeet surjeet    0 Dec 28 15:45 file3.txt
   -rw-rw-r-- 1 surjeet surjeet   24 Dec 28 11:32 hello.txt

   ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ ls -l
   total 8
   drwxrwxr-x 2 surjeet surjeet 4096 Dec 28 10:42 demo-dir
   -rw-rw-r-- 1 surjeet surjeet    0 Dec 28 15:45 file1.txt
   -rw-rw-r-- 1 surjeet surjeet    0 Dec 28 15:45 file2.txt
   -rw-rw-r-- 1 surjeet surjeet    0 Dec 28 15:45 file3.txt
   -rw-rw-r-- 1 surjeet surjeet   24 Dec 28 11:32 hello.txt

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
2. Check existing file permissions using `ls -l`.
3. Grant execute permission using `chmod`.
4. Remove execute permission.
5. Set numeric permissions such as 644 and 755.
6. Display detailed ownership information using `stat`.
7. Check current user and group information using `id` and `groups`.
8. Create a test group and change file group ownership using `chgrp`.
9. Change file ownership using `chown`.
10. Understand default permissions usign `umask`.


## Observations
```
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
```


## Key Learnings
- Understanding Linux permission types.
- Understanding user, group, and others.
- Changing permissions using chmod, chown and chgrp.
- Reading symbolic and numeric permission values.
- Understanding basic Linux access control.

---

# Linux Fundamentals - Lab 04


## Objective
Understand Linux process management and learn how to monitor, identify, control, and manage running process.


## Environment
- OS: Kali Linux
- Shell: Bash


## Commands Practiced
| Command | Purpose |
|---------|---------|
| `ps` | Display running processes |
| `top` | Monitor running processes in real time |
| `htop` | Interactive process monitoring |
| `pgrep` | Find process IDs by name |
| `kill` | Send signals to a process |
| `killall` | Send signals to processes by name |
| `jobs` | Display background and suspended jobs |
| `bg` | Resume a suspended job in the background |
| `fg` | Bring a background job to the foreground |
| `nice` | Start a process with a specified priority|
| `renice` | Change the priority of a running process |

| Nice Value | Priority |
|------------|----------|
| `-20` | Highest priority |
| `0` | Default priority |
| `19` | Lowest priority |


## Practical Tasks
1. Display running processes using `ps`.
2. View detailed process information using `ps aux`.
3. Monitor processes using `top` and `htop`.
4. Find process IDs using `pgrep`.
5. Send Signals to processes using `kill`.
6. Manage processes by name using `killall`.
7. Create and manage background jobs using `jobs`,`bg` and `fg`.
8. Start processes with different priorities using `nice`.
9. Modify process priorities using `renice`.
10. Verify process status and terminate practice processes safely.


## Observations
```
1. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ ps
       PID TTY          TIME CMD
      2608 pts/0    00:00:00 bash
      3382 pts/0    00:00:00 ps

2. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ ps aux
   USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
   root           1  0.9  0.4  28088 17104 ?        Ss   14:06   0:00 /sbin/init splash
   root           2  0.0  0.0      0     0 ?        S    14:06   0:00 [kthreadd]
   surjeet     1301  0.1  0.3  19796 13524 ?        Ss   14:07   0:00 /usr/lib/systemd/systemd --user

3. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ top
   top - 14:10:00 up 3 min,  1 user,  load average: 0.19, 0.30, 0.14
   Tasks: 329 total, 1 running, 328 sleep, 0 d-sleep, 0 stopped, 0 zombie
   %Cpu(s):  1.2 us,  1.3 sy,  0.0 ni, 97.3 id,  0.0 wa,  0.0 hi,  0.2 si,  0.0 st 
   MiB Mem :   3879.8 total,   1047.8 used,   2832.0 avail,   1457.3 buff/cache     
   MiB Swap:   3169.0 total,      0.0 used,   3169.0 free.    1609.9 free Mem 

       PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND                                      
      1821 surjeet   20   0  376096  46368  36756 S   0.7   1.2   0:00.69 vmtoolsd                                     
        16 root      20   0       0      0      0 I   0.3   0.0   0:00.04 rcu_preempt

4. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ pgrep -a bash
   2608 /bin/bash

5. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ sleep 300 &      #### create a practice process, & = background the process
   [1] 7572

   ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ pgrep -a sleep         #### Find the process ID
   7572 sleep 300

   ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ kill 7572

   ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ pgrep -a sleep
   [1]+  Terminated                 sleep 300

6. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ sleep 300 &
   [1] 9981

   ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ sleep 400 &
   [2] 10014

   ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ killall sleep
   [1]-  Terminated                 sleep 300
   [2]+  Terminated                 sleep 400

   ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ pgrep -a sleep

7. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ sleep 300
   ^Z    #### ctrl+z temporarily suspend
   [1]+  Stopped                    sleep 300

   ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ jobs
   [1]+  Stopped                    sleep 300

   ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ bg
   [1]+ sleep 300 &

   ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ jobs
   [1]+  Running                    sleep 300 &

   ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ fg
   sleep 300
   ^C    #### ctrl+c Terminate process

8. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ nice -n 10 sleep 300 &       #### New process start
   [1] 13103

   ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ ps -o pid,ni,pri,comm -p 13103        #### Verify Nice value
       PID  NI PRI COMMAND
     13103  10   9 sleep

9. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ renice 15 -p 13103        #### Change priority of existing process
   13103 (process ID) old priority 10, new priority 15

   ┌──(surjeet㉿kali)-[~/Desktop/Linux]
   └─$ ps -o pid,ni,pri,comm -p 13103        # Verify Value change or not
       PID  NI PRI COMMAND
     13103  15   4 sleep

10. ┌──(surjeet㉿kali)-[~/Desktop/Linux]
    └─$ kill 13103         #### Practice process terminate
```


## Key Learnings
- Understand Linux processes.
- Monitoring CPU and memory usage.
- Identifying and controlling processes.
- Managing foreground and background jobs.
- Understanding process signals and priorities.


## Disclaimer
> All practical activities are performed in my own authorized lab environment.
