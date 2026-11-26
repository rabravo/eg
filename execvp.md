# execvp

replace the current process with a new program

    execvp("ls", (char *[]){"/bin/ls", "-l", NULL});


basic usage: run a command with arguments

    char *args[] = {"/bin/echo", "hello", "world", NULL};
    execvp(args[0], args);


run a program found via PATH (no need for full path)

    char *args[] = {"ls", "-la", NULL};
    execvp("ls", args);


exec after fork — child replaces itself with another program

    pid_t pid = fork();
    if (pid == 0) {
        char *args[] = {"grep", "pattern", "file.txt", NULL};
        execvp("grep", args);
        perror("execvp");  // only reached on error
        exit(1);
    }


handle execvp failure (it only returns on error)

    execvp("nonexistent", args);
    perror("execvp failed");
    exit(EXIT_FAILURE);


simple shell: parse input and exec the command

    #include <stdio.h>
    #include <sys/types.h>
    void parse(char *line, char **argv)
    {
    while (*line != '\0') {
    while (*line == ' ' || *line == '\t' || *line == '\n')
        *line++ = '\0';
    *argv++ = line;
    while (*line != '\0' && *line != ' ' &&
           *line != '\t' && *line != '\n')
        line++;
    }
    *argv = '\0';
    }
    void execute(char **argv)
    {
    pid_t pid;
    int status;
    if ((pid = fork()) < 0) {
        printf("*** ERROR: forking child process failed\n");
        exit(1);
    }
    else if (pid == 0) {
        if (execvp(*argv, argv) < 0) {
            printf("*** ERROR: exec failed\n");
            exit(1);
        }
    }
    else {
        while (wait(&status) != pid)
            ;
    }
    }
    void main(void)
    {
    char line[1024];
    char *argv[64];
    while (1) {
        printf("Shell -> ");
        gets(line);
        printf("\n");
        parse(line, argv);
        if (strcmp(argv[0], "exit") == 0)
            exit(0);
        execute(argv);
    }
    }


pass environment variables by using execve instead

    char *env[] = {"PATH=/usr/bin", "HOME=/root", NULL};
    execve("/bin/ls", args, env);
