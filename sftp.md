# sftp

connect to a remote machine

    sftp user@remote.machine


connect on a non-default port

    sftp -P 2222 user@remote.machine


connect with a specific identity file (key)

    sftp -i ~/.ssh/id_ed25519 user@remote.machine


connect through a jump host

    sftp -J proxy.user@proxy.machine user@target.machine


download a file from remote to local

    get /remote/path/file.txt /local/path/


download a directory recursively

    get -r /remote/path/dir /local/path/


upload a file from local to remote

    put /local/path/file.txt /remote/path/


upload a directory recursively

    put -r /local/path/dir /remote/path/


list files on the remote machine

    ls


list files on the local machine

    lls


change remote directory

    cd /remote/path


change local directory

    lcd /local/path


show current remote directory

    pwd


show current local directory

    lpwd


delete a remote file

    rm /remote/path/file.txt


create a remote directory

    mkdir /remote/path/newdir


exit the session

    exit
