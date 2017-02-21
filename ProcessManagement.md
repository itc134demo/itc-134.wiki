   * Memory address
   * cpu cycles (also known as cpu time) 
   * cpu priority ER NI nice value -> to assign a different cpu priority:

```
		example to lower the priority of a process:

		renice 16 [-p <PID>]

		where PID is the process id

		example: renice 20 -p 1919
```
    * identity: PID (Process ID) and user
```
		example:
		student@mysql-debian:~$ ps aux | grep term
		student  13675  0.2  0.6 412440 27840 ?        Sl   13:13   0:01 /usr/lib/gnome-terminal/gnome-terminal-server
		   |      |                                                       |
		   |      |							  |
                   |      |							  |----------Full Path of the Command that started the process
                   |      |
                   |      |----This is the Process ID (PID)
                   |-----------This is user id of the owner of the process (UID)

```

Processes are started by other processes



   * For a visualization of process inheritance/which processes started which processes use `pstree`
   * Process permissions to the filesystem are locked down by the user and group permissions, meaning
a process only has permissions to the area of the filesystem that the user they're running as has perms to.