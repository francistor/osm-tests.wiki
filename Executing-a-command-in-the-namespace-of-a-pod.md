Get the target container with `docker ps|grep <name-to-look-for>`
Get the pid of the process `with docker inspect --format '{{ .State.Pid }}' container-id-or-name`

Execute the command with `sudo nsenter -t <container pid> -n <command to execute>`