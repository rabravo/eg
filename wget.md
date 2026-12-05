# wget

download a file from a URL

    wget https://example.com/file.zip


save to a specific filename

    wget -O output.zip https://example.com/file.zip


resume an interrupted download

    wget -c https://example.com/file.zip


download in the background

    wget -b https://example.com/file.zip


download quietly (no output)

    wget -q https://example.com/file.zip


skip SSL certificate verification (insecure)

    wget --no-check-certificate https://self-signed.example.com


limit download speed

    wget --limit-rate=500k https://example.com/file.zip


set number of retries

    wget --tries=3 https://example.com/file.zip


set timeout in seconds

    wget --timeout=10 https://example.com


use basic authentication

    wget --user=username --password=password https://example.com/protected


send a custom header

    wget --header="Authorization: Bearer TOKEN" https://api.example.com


mirror a website recursively

    wget -m https://example.com


download a site recursively, converting links for offline use

    wget -r -k -p https://example.com


download only specific file extensions

    wget -r --accept=pdf,zip https://example.com


download while rejecting specific file extensions

    wget -r --reject=gif,jpg https://example.com


read URLs from a file

    wget -i urls.txt


use a proxy

    wget -e use_proxy=yes -e http_proxy=http://proxy.example.com:8080 https://example.com


