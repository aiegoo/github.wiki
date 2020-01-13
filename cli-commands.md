ssh -N -L localhost:8080:localhost:8888 root@159.65.8.38 

[]\\ conda activate base ... jupyter notebook --ip 0.0.0.0 --no-browser --port=8080 --allow-root  ... 피씨 터미널에 위 명령어 실행하면 브라우저에서 로컬호스트로 접근 가능함

```
ssh -N -L localhost:8888:localhost:8890 root@178.128.223.232

Then log in using this

http://127.0.0.1:8890/?token=2d5fec764a62202197e1692243f9433deb1682e8910e52e7
Wait, no that is for the server
http://127.0.0.1:8888/?token=2d5fec764a62202197e1692243f9433deb1682e8910e52e7


The thing is, when you start it, it tells you the port and the ip, and everything you need to connect.

All you have to do is forward that port to your PC via SSH
ssh -N -L localhost:[Local Port]:localhost:[Server Port] root@178.128.223.232
Of course, instead of [Local Port] and [Server port]
Put in the correct ports
User Avatar
Where it is on the server, and where you want it locally
```

netstat -tulpn

`tail -f /proc/<pid>/fd/1`
1 = stdout, 2 = stderr

`strace -p1234 -s9999 -e write` 
where 1234 is the process ID. (-s9999 avoids having strings truncated to 32 characters, and write the system call that produces output.)
