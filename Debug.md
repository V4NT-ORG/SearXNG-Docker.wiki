To access the ```logs``` of one ```specific container```:

1. SearXNG: ```docker-compose logs -f searxng```
2. Redis: ```docker-compose logs -f searxng-redis```

#### Additional Bot Protection

To check blocked IP Address, from ```link_token: true```:
```
sudo -H journalctl -u "uwsgi@searxng" | grep -o 'BLOCK: .* SUSPICIOUS_IP_WINDOW' | sudo sort -u > suspicious_ip_list.txt
```