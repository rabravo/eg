# pipe

create a pipe — fd[0] is read end, fd[1] is write end

    int fd[2];
    pipe(fd);


write to a pipe and read from it

    int fd[2];
    pipe(fd);
    write(fd[1], "hello", 5);
    char buf[6];
    read(fd[0], buf, 5);
    buf[5] = '\0';
    printf("%s\n", buf);


connect parent and child with a pipe — child writes, parent reads

    int fd[2];
    pipe(fd);
    if (fork() == 0) {
        close(fd[0]);              /* child does not read */
        write(fd[1], "hi", 2);
        close(fd[1]);
        exit(0);
    } else {
        close(fd[1]);              /* parent does not write */
        char buf[3];
        read(fd[0], buf, 2);
        buf[2] = '\0';
        printf("parent got: %s\n", buf);
        wait(NULL);
    }


redirect child's stdout into the pipe using dup2

    int fd[2];
    pipe(fd);
    if (fork() == 0) {
        close(fd[0]);
        dup2(fd[1], STDOUT_FILENO); /* child stdout → pipe write end */
        close(fd[1]);
        execlp("ls", "ls", NULL);
        exit(1);
    } else {
        close(fd[1]);
        char buf[256];
        int n;
        while ((n = read(fd[0], buf, sizeof(buf))) > 0)
            write(STDOUT_FILENO, buf, n);
        wait(NULL);
    }


chain two commands with a pipe (ls | grep foo)

    int fd[2];
    pipe(fd);
    if (fork() == 0) {             /* left side: ls */
        dup2(fd[1], STDOUT_FILENO);
        close(fd[0]); close(fd[1]);
        execlp("ls", "ls", NULL);
        exit(1);
    }
    if (fork() == 0) {             /* right side: grep foo */
        dup2(fd[0], STDIN_FILENO);
        close(fd[0]); close(fd[1]);
        execlp("grep", "grep", "foo", NULL);
        exit(1);
    }
    close(fd[0]); close(fd[1]);    /* parent closes both ends */
    wait(NULL); wait(NULL);


always close unused pipe ends — reader hangs if write end stays open

    close(fd[1]);   /* close write end in the process that only reads */
