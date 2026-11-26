# fork

create a child process that is a copy of the parent

    pid_t pid = fork();


check the return value to distinguish parent from child

    pid_t pid = fork();
    if (pid < 0) {
        perror("fork failed");
        exit(1);
    } else if (pid == 0) {
        printf("child process, pid=%d\n", getpid());
    } else {
        printf("parent process, child pid=%d\n", pid);
    }


parent waits for child to finish

    pid_t pid = fork();
    if (pid == 0) {
        // child work
        exit(0);
    } else {
        int status;
        wait(&status);
        printf("child exited with status %d\n", WEXITSTATUS(status));
    }


fork then exec — replace child with another program

    pid_t pid = fork();
    if (pid == 0) {
        char *args[] = {"ls", "-l", NULL};
        execvp("ls", args);
        perror("execvp");
        exit(1);
    } else {
        wait(NULL);
    }


fork multiple children and wait for all

    for (int i = 0; i < 3; i++) {
        if (fork() == 0) {
            printf("child %d\n", i);
            exit(0);
        }
    }
    while (wait(NULL) > 0)
        ;


zombie process: child finishes before parent calls wait

    if (fork() == 0)
        exit(0);       /* child exits immediately */
    sleep(10);         /* parent does not call wait — child is a zombie */


orphan process: parent exits before child finishes

    if (fork() == 0) {
        sleep(10);     /* child outlives parent, adopted by init */
        exit(0);
    }
    exit(0);           /* parent exits immediately */
