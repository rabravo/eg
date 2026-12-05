# ping

ping a host with default settings

    ping google.com


send only 4 packets

    ping -c 4 google.com


set the interval between packets to 0.5 seconds

    ping -i 0.5 google.com


set the packet size in bytes (default 56)

    ping -s 1024 google.com


ping an IPv6 address

    ping6 ::1


set TTL (time to live)

    ping -t 64 google.com


set timeout in seconds (stop waiting after N seconds)

    ping -W 2 google.com


flood ping (send as fast as possible, requires root)

    sudo ping -f google.com


suppress output, just check exit code (0 = reachable)

    ping -c 1 -q google.com


set source interface

    ping -I eth0 google.com


set source IP address

    ping -S 192.168.1.10 google.com


do not resolve hostnames (show IPs only)

    ping -n google.com


set deadline — stop after N seconds regardless of packet count

    ping -w 5 google.com


