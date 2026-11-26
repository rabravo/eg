# dup2

duplicate oldfd onto newfd — newfd now refers to the same file as oldfd

    dup2(oldfd, newfd);


redirect stdout to a file

    int fd = open("out.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
    dup2(fd, STDOUT_FILENO);   /* stdout now writes to out.txt */
    close(fd);                 /* original fd no longer needed */
    printf("this goes to out.txt\n");


redirect stdin from a file

    int fd = open("input.txt", O_RDONLY);
    dup2(fd, STDIN_FILENO);    /* stdin now reads from input.txt */
    close(fd);


redirect stderr to a file

    int fd = open("err.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
    dup2(fd, STDERR_FILENO);
    close(fd);


redirect stdout into a pipe (child side)

    int fds[2];
    pipe(fds);
    if (fork() == 0) {
        dup2(fds[1], STDOUT_FILENO);
        close(fds[0]); close(fds[1]);
        execlp("ls", "ls", NULL);
        exit(1);
    }


redirect stdin from a pipe (child side)

    int fds[2];
    pipe(fds);
    if (fork() == 0) {
        dup2(fds[0], STDIN_FILENO);
        close(fds[0]); close(fds[1]);
        execlp("grep", "grep", "foo", NULL);
        exit(1);
    }


merge stderr into stdout

    dup2(STDOUT_FILENO, STDERR_FILENO);


save and restore stdout

    int saved = dup(STDOUT_FILENO);    /* save original stdout */
    int fd = open("out.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
    dup2(fd, STDOUT_FILENO);
    close(fd);
    printf("this goes to file\n");
    dup2(saved, STDOUT_FILENO);        /* restore original stdout */
    close(saved);
    printf("this goes to terminal\n");
