# netstat

show all active connections

    netstat -a


show only TCP connections

    netstat -t


show only UDP connections

    netstat -u


show listening ports only

    netstat -l


show listening TCP ports

    netstat -lt


show listening UDP ports

    netstat -lu


show PIDs and program names for each connection

    netstat -p


show all listening TCP connections with PIDs (requires root for all PIDs)

    sudo netstat -tlnp


skip DNS resolution (show IPs instead of hostnames)

    netstat -n


show all active connections and listening ports

    netstat -an


check what process is listening on a specific port

    netstat -anp | grep <port>


show network interface statistics

    netstat -i


show routing table

    netstat -r


show summary statistics by protocol

    netstat -s


watch connections continuously (refresh every second)

    watch -n 1 netstat -tn


count established connections

    netstat -an | grep ESTABLISHED | wc -l


