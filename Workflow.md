### Signing in
Login:

- `ssh nguyehi@134.10.103.248`
- `screen` to start a new screen

Logout:

- `Ctrl+A` + `Ctrl+D` to detach screen
- `exit`

Relogin:

- `screen -R` to reattach screen

### To kill a session:
`screen -S [session_id] -X quit`

### To start a new session:
`screen -S [session_name]`
