# scp

copy a file from local to remote

    scp file.txt user@remote.machine:/remote/path/


copy a file from remote to local

    scp user@remote.machine:/remote/path/file.txt /local/path/


copy a directory recursively

    scp -r mydir/ user@remote.machine:/remote/path/


copy between two remote machines

    scp user1@remote1:/path/file.txt user2@remote2:/path/


use a non-default port

    scp -P 2222 file.txt user@remote.machine:/remote/path/


use a specific identity file (key)

    scp -i ~/.ssh/id_ed25519 file.txt user@remote.machine:/remote/path/


preserve file timestamps and permissions

    scp -p file.txt user@remote.machine:/remote/path/


show progress and verbose output

    scp -v file.txt user@remote.machine:/remote/path/


copy through a jump host

    scp -J proxy.user@proxy.machine file.txt user@target.machine:/remote/path/


limit bandwidth in Kbits/s

    scp -l 500 file.txt user@remote.machine:/remote/path/
