# whois

look up registration info for a domain

    whois example.com


look up info for an IP address

    whois 8.8.8.8


query a specific whois server

    whois -h whois.verisign-grs.com example.com


show only the registrar info (grep for key fields)

    whois example.com | grep -i registrar


show expiration date

    whois example.com | grep -i expir


show nameservers

    whois example.com | grep -i "name server"


look up an ASN (autonomous system number)

    whois AS15169
