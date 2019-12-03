### Signing in
Login:

- `ssh nguyehi@134.10.103.248`
- `screen` to start a new screen

Logout:

- `Ctrl+A` + `Ctrl+D` to detach screen
- `exit`

Relogin:

- `screen -R` to reattach screen

### To begin training
`python3 main.py --mode train --data-dir ./data --dump-dir ./dump --pairs en2vi --config en2vi`

### To kill a session:
`screen -S [session_id] -X quit`

### To start a new session:
`screen -S [session_name]`
