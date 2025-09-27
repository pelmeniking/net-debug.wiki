# Net-Debug Tools Cheat Sheet

This container includes a variety of tools for network debugging and troubleshooting.  
Here’s a reference with useful options and examples.

> Disclaimer: All tools included in this container are existing open-source projects.  
> This cheat sheet only demonstrates how to use them inside the `net-debug` image.  
> Links to the respective upstream projects are provided below.

---

### 🔹 curl
- Send HTTP/HTTPS/FTP requests.
- Examples:
  ```bash
  curl -I https://example.com             # show headers only
  curl -L http://short.url                # follow redirects
  curl -X POST -d "a=1&b=2" http://api    # send POST request
  curl -H "Authorization: Bearer TOKEN" https://api.example.com
  curl -o file.html https://example.com   # save output to file
  ```

---

### 🔹 bind-tools (dig, nslookup)
- DNS queries and lookups.
- Examples:
  ```bash
  dig example.com ANY                     # query all records
  dig +short MX example.com               # mail servers
  dig -x 8.8.8.8                          # reverse DNS
  nslookup -type=TXT example.com
  ```

---

### 🔹 iputils (ping)
- Check connectivity and latency.
- Examples:
  ```bash
  ping -c 4 example.com                   # send 4 pings
  ping -i 0.2 example.com                 # interval 200ms
  ping -s 512 example.com                 # packet size 512 bytes
  ```

---

### 🔹 netcat-openbsd (nc)
- Versatile TCP/UDP client/server.
- Examples:
  ```bash
  nc -vz my-service 80                    # check if port is open
  nc -l -p 1234                           # listen on port 1234
  echo "hello" | nc my-service 9000       # send data
  nc -u -l 5000                           # UDP listener
  ```

---

### 🔹 tcpdump
- Capture packets with filters.
- Examples:
  ```bash
  tcpdump -i any                          # capture all interfaces
  tcpdump -n host 10.0.0.5                # filter by host
  tcpdump -i eth0 port 80                 # capture HTTP traffic
  tcpdump -vvv -X                         # verbose with hex + ASCII
  ```

---

### 🔹 nmap
- Network and port scanner.
- Examples:
  ```bash
  nmap my-service                         # default scan
  nmap -sV my-service                     # detect service versions
  nmap -A my-service                      # aggressive scan (OS, traceroute, scripts)
  nmap -p 20-100 10.0.0.5                 # scan port range
  nmap -Pn 10.0.0.0/24                    # no ping scan on subnet
  ```

---

### 🔹 traceroute
- Trace the routing path.
- Examples:
  ```bash
  traceroute example.com
  traceroute -I example.com               # use ICMP instead of UDP
  traceroute -T example.com               # use TCP SYN
  ```

---

### 🔹 busybox-extras
- Extra BusyBox commands (telnet, tftp).
- Examples:
  ```bash
  telnet my-service 25
  tftp 10.0.0.5 -c get file.txt
  ```

---

### 🔹 iperf3
- Bandwidth performance testing.
- Examples:
  ```bash
  iperf3 -s                               # run as server
  iperf3 -c 10.0.0.5                      # run as client
  iperf3 -c 10.0.0.5 -t 60                # run 60 sec test
  iperf3 -c 10.0.0.5 -u -b 100M           # UDP test at 100Mbps
  ```

---

### 🔹 mtr
- Real-time traceroute with packet loss/latency.
- Examples:
  ```bash
  mtr example.com
  mtr -r -c 10 example.com                # report mode, 10 cycles
  mtr --udp example.com                   # use UDP instead of ICMP
  ```

---

### 🔹 socat
- Advanced socket manipulation.
- Examples:
  ```bash
  socat TCP-LISTEN:8080,fork TCP:my-service:80  # simple TCP proxy
  socat - TCP:example.com:80                    # pipe stdin/stdout to TCP
  socat UDP4-LISTEN:5000,fork STDOUT            # log UDP packets
  ```

---

### 🔹 jq
- JSON processor.
- Examples:
  ```bash
  curl -s https://api.github.com | jq '.current_user_url'
  echo '{"foo":1,"bar":{"baz":2}}' | jq '.bar.baz'
  jq '.[] | {name, id}' data.json
  ```

## Tools

This container bundles existing open-source tools for network debugging:
 
- [curl](https://curl.se/)  
- [bind-tools (dig, nslookup)](https://www.isc.org/bind/)  
- [iputils (ping)](https://github.com/iputils/iputils)  
- [netcat-openbsd](https://github.com/openbsd/src/tree/master/usr.bin/nc)  
- [tcpdump](https://www.tcpdump.org/)  
- [nmap](https://nmap.org/)  
- [traceroute](http://traceroute.sourceforge.net/)  
- [busybox-extras](https://busybox.net/)  
- [iperf3](https://software.es.net/iperf/)  
- [mtr](https://www.bitwizard.nl/mtr/)  
- [socat](http://www.dest-unreach.org/socat/)  
- [jq](https://stedolan.github.io/jq/)  
