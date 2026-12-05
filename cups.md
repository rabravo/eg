# cups

check the status of the CUPS printing service

    systemctl status cups.service


restart the CUPS printing service

    systemctl restart cups.service


list all printers and their status

    lpstat -t


show the default printer

    lpstat -d


list available printer devices/URIs

    lpinfo -v


browse local network printing services (via avahi)

    avahi-browse --all --ignore-local --resolve --terminate


enable printer sharing

    cupsctrl --share-printers


enable debug logging

    cupsctrl --debug-logging

