### Signing in
Login:

- `ssh nguyehi@134.10.103.248`
- `screen` to attach/start a new screen

Logout:

- `Ctrl+A` + `Ctrl+D` to detach screen
- `exit` to log out

Relogin:

- `screen -R` to re-attach screen

### To kill a session:
`screen -S [session_id] -X quit`

### To start a new session:
`screen -S [session_name]`

### Transfer files
```scp [local dir] [remote dir]```

e.g. `scp prepare-iwslt15.sh nguyehi@134.10.103.248:~/fairseq/prepare-iwslt15.sh`