# Commands Used

```bash
# Network Scanning
nmap -sS -p 80 <target-ip>

# Web Scanning
nikto -h http://<target-ip>

# Log Monitoring
sudo tail -f /var/log/apache2/access.log

# Wireshark Filters
http
tcp.port == 80
```
س