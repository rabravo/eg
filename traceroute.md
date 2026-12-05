# traceroute

trace the route to a host

    traceroute example.com


trace to an IP address

    traceroute 8.8.8.8


use ICMP instead of UDP probes (like ping)

    traceroute -I example.com


set max hops (default 30)

    traceroute -m 15 example.com


set wait time per probe in seconds (default 5)

    traceroute -w 2 example.com


skip DNS resolution (show IPs only)

    traceroute -n example.com


set number of probes per hop (default 3)

    traceroute -q 1 example.com


use TCP SYN probes on port 80 (useful through firewalls)

    traceroute -T -p 80 example.com


set source interface

    traceroute -i eth0 example.com
