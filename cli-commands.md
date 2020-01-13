ssh -N -L localhost:8080:localhost:8888 root@159.65.8.38 

[]\\ conda activate base ... jupyter notebook --ip 0.0.0.0 --no-browser --port=8080 --allow-root  ... 피씨 터미널에 위 명령어 실행하면 브라우저에서 로컬호스트로 접근 가능함

netstat -tulpn

`tail -f /proc/<pid>/fd/1`
1 = stdout, 2 = stderr

`strace -p1234 -s9999 -e write` 
where 1234 is the process ID. (-s9999 avoids having strings truncated to 32 characters, and write the system call that produces output.)
