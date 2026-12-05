# curl

fetch a URL and print the response

    curl https://example.com


save response to a file

    curl -o output.html https://example.com


follow redirects

    curl -L https://example.com


send a POST request with JSON body

    curl -X POST -H "Content-Type: application/json" \
        -d '{"key":"value"}' https://api.example.com/endpoint


add a request header

    curl -H "Authorization: Bearer TOKEN" https://api.example.com


show response headers only

    curl -I https://example.com


download a file, preserving the remote filename

    curl -O https://example.com/file.tar.gz


send a form POST

    curl -X POST -F "field=value" https://example.com/form


send a form POST with untrusted user input (safe against injection)

    curl -X POST --form-string "field=$VALUE" https://example.com/form


show both request and response headers (verbose)

    curl -v https://example.com


show only the HTTP status code

    curl -o /dev/null -s -w "%{http_code}" https://example.com


send a PUT request

    curl -X PUT -H "Content-Type: application/json" \
        -d '{"key":"value"}' https://api.example.com/resource/1


send a DELETE request

    curl -X DELETE https://api.example.com/resource/1


use basic authentication

    curl -u username:password https://api.example.com


resume an interrupted download

    curl -C - -O https://example.com/largefile.tar.gz


limit transfer rate

    curl --limit-rate 500k -O https://example.com/file.tar.gz


set a timeout in seconds

    curl --max-time 10 https://example.com


skip SSL certificate verification (insecure)

    curl -k https://self-signed.example.com


use a proxy

    curl -x http://proxy.example.com:8080 https://example.com


save and reuse cookies

    curl -c cookies.txt -b cookies.txt https://example.com


upload a file

    curl -T file.txt https://example.com/upload


show timing breakdown

    curl -o /dev/null -s -w "\ntime_namelookup: %{time_namelookup}\ntime_connect: %{time_connect}\ntime_starttransfer: %{time_starttransfer}\ntime_total: %{time_total}\n" https://example.com


