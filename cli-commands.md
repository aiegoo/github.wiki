netstat -tulpn

`tail -f /proc/<pid>/fd/1`
1 = stdout, 2 = stderr

`strace -p1234 -s9999 -e write` 
where 1234 is the process ID. (-s9999 avoids having strings truncated to 32 characters, and write the system call that produces output.)
