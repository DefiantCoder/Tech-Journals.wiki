dns-resolver.sh file

command: `./dns-Reslover.sh 10.0.5 10.0.5.22` `./dns-Reslover.sh _first.3.IP dns.server.ip.addres_`

`#!/bin/bash`

`server=`
`echo "dns reslolution for 10.0.5"`
`for i in $(seq 0 255); do`
        `hosts=.$i`
        `for host in $hosts; do`
                `nslookup $hosts $server | grep "="`
        `done`
`done`