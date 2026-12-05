# ss

show all sockets

    ss -a


show all TCP sockets

    ss -t


show all UDP sockets

    ss -u


show listening sockets only

    ss -l


show listening TCP sockets

    ss -lt


show listening UDP sockets

    ss -lu


show PIDs and process names

    ss -p


show all listening TCP sockets with PIDs

    sudo ss -tlnp


skip DNS resolution (show IPs instead of hostnames)

    ss -n


show all established TCP connections

    ss -tn state established


show sockets for a specific port

    ss -tn sport = :80


show sockets for a specific destination port

    ss -tn dport = :443


show sockets connected to a specific remote IP

    ss dst 192.168.1.1


show socket memory usage

    ss -m


show extended socket info (timers, etc.)

    ss -e


show summary statistics

    ss -s


watch connections continuously (refresh every second)

    watch -n 1 ss -tn
