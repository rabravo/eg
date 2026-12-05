# taskset

run a command pinned to a specific CPU core (core 0)

    taskset -c 0 perl script.pl arg


run a command pinned to a range of CPU cores (0–3)

    taskset -c 0-3 ./myprogram


show the CPU affinity of a running process

    taskset -p PID


set the CPU affinity of a running process to core 2

    taskset -cp 2 PID


distribute tasks over 8 cores using modulo assignment in a loop

    for i in $(seq 0 7); do
      taskset -c $((i % 8)) perl script.pl $i &
    done

