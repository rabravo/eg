# signal

register a handler for a signal

    signal(SIGINT, handler);


basic signal handler — catch Ctrl-C

    void handler(int sig) {
        printf("caught signal %d\n", sig);
    }
    signal(SIGINT, handler);


restore default behavior for a signal

    signal(SIGINT, SIG_DFL);


ignore a signal

    signal(SIGPIPE, SIG_IGN);


send a signal to a process by pid

    kill(pid, SIGTERM);


send a signal to the calling process

    raise(SIGINT);


send a signal to all processes in a process group

    kill(0, SIGTERM);


common signals

    SIGINT   2    interrupt (Ctrl-C)
    SIGQUIT  3    quit (Ctrl-\)
    SIGKILL  9    kill (cannot be caught or ignored)
    SIGTERM  15   terminate (default kill signal)
    SIGCHLD  17   child stopped or terminated
    SIGSTOP  19   stop process (cannot be caught or ignored)
    SIGPIPE  13   broken pipe — write to pipe with no readers
    SIGALRM  14   timer signal from alarm()


use sigaction for reliable signal handling (preferred over signal())

    struct sigaction sa;
    sa.sa_handler = handler;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = 0;
    sigaction(SIGINT, &sa, NULL);


block a signal temporarily

    sigset_t mask;
    sigemptyset(&mask);
    sigaddset(&mask, SIGINT);
    sigprocmask(SIG_BLOCK, &mask, NULL);
    /* critical section */
    sigprocmask(SIG_UNBLOCK, &mask, NULL);


set an alarm to send SIGALRM after n seconds

    signal(SIGALRM, handler);
    alarm(5);


reap children automatically by ignoring SIGCHLD

    signal(SIGCHLD, SIG_IGN);
