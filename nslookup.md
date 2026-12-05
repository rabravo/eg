# nslookup

look up the A record for a domain

    nslookup example.com


query a specific DNS server

    nslookup example.com 8.8.8.8


look up MX (mail) records

    nslookup -type=MX example.com


look up NS (nameserver) records

    nslookup -type=NS example.com


look up AAAA (IPv6) records

    nslookup -type=AAAA example.com


look up CNAME records

    nslookup -type=CNAME www.example.com


reverse DNS lookup (PTR record)

    nslookup 8.8.8.8


look up all record types

    nslookup -type=ANY example.com


enter interactive mode

    nslookup


set debug output in interactive mode

    nslookup
    > set debug
    > example.com
