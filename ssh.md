# ssh

connect to a remote machine

    ssh user@remote.machine


connect on a non-default port

    ssh -p 2222 user@remote.machine


connect with a specific identity file (key)

    ssh -i ~/.ssh/id_ed25519 user@remote.machine


connect through a proxy (jump host)

    ssh -J proxy.user@proxy.machine user@target.machine


run a single command on the remote machine

    ssh user@remote.machine "df -h"


run a command and preserve terminal formatting

    ssh -t user@remote.machine "top"


copy SSH public key to a remote machine (enable key login)

    ssh-copy-id user@remote.machine


generate a new ED25519 key pair

    ssh-keygen -t ed25519 -C "your_comment"


check verbose connection output (useful for debugging)

    ssh -v user@remote.machine


forward remote port to local machine (reverse tunnel)

    ssh -R 8080:localhost:3000 user@remote.machine



# SSH Tunnel

forward local port 2222 to remote port 22 (copy files via tunnel)

    ssh -v -4 -L 2222:localhost:22 user@target.machine -N -f


forward local port to a remote postgres server on port 5432

    ssh -v -4 -L 2222:localhost:5432 user@db.target.machine -N -f


check if remote postgres is accepting connections through tunnel

    pg_isready -h localhost -p 2222


copy file from remote to local through tunnel

    scp -P 2222 user@localhost:/remote/file /local/path


copy file from local to remote through tunnel

    scp -P 2222 /local/file user@localhost:/remote/path



# Proxy Jump via Config

add to ~/.ssh/config

    Host target.machine
      User         target.user
      HostName     target.machine
      ProxyCommand ssh proxy.user@proxy.machine nc %h %p 2>/dev/null


