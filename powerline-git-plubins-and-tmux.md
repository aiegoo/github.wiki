### installing fonts with administrative privileges
https://medium.com/@slmeng/how-to-install-powerline-fonts-in-windows-b2eedecace58

`set-executionPolicy Bypass / Default
설치 위치는 c/win32 ...

[-]// tmux -d to create a new session with detached window

[article](https://stackoverflow.com/questions/48997929/how-do-i-create-a-tmux-session-with-multiple-windows-already-opened)

tmx () {
    # Use -d to allow the rest of the function to run
    tmux new-session -d -s SessionName
    tmux new-window -n Win1
    # -d to prevent current window from changing
    tmux new-window -d -n Win2
    tmux new-window -d -n Win3
    tmux new-window -d -n Win4
    # -d to detach any other client (which there shouldn't be,
    # since you just created the session).
    tmux attach-session -d -t SessionName
}

### tmux powerline
 sudo locale
\ sudo locale-gen "en_US.UTF-8"
\  sudo dpkg-reconfigure locales
\ or y in $(locale | cut -d '=' -f 2| sort |uniq );do locale-gen $y
\ vim /etc/locale.gen
\ vim /etc/environment
\ vim /etc/default/locale

### sudo apt install powerline
`/root/anaconda3/bin/powerline-daemon`
\ `/usr/share/powerline/bindings/bash/powerline.sh`

### system-wide config sudo su \ vim /etc/bash.bashrc
`
if [ -f `which powerline-daemon` ]; then
  powerline-daemon -q
  POWERLINE_BASH_CONTINUATION=1
  POWERLINE_BASH_SELECT=1
  . /usr/share/powerline/bindings/bash/powerline.sh
fi
`