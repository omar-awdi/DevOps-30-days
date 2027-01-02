## Day 2: Nginx fails to start

**Symptom:** the website is down after maintenance, and `sudo systemctl start nginx` returns `Job for nginx.service failed`.

**Investigation**

1. Check whether another program uses port 80:

```bash
sudo ss -lntp | grep :80
```

Finding: no output, so the port is free.

2. Check the service logs:

```bash
sudo journalctl -u nginx -n 20 --no-pager
```

Finding: `invalid parameter "server_name" in /etc/nginx/conf.d/site.conf:3`
3. Open the config file:

```bash
sudo nano /etc/nginx/conf.d/site.conf
```

```nginx
server {
    listen 80
    server_name example.local;
    root /usr/share/nginx/html;
}
```

Finding: `listen 80` on line 2 has no `;`.
**Root cause:** missing `;` after `listen 80` on line 2.

**Fix:** add the `;`, test the configuration, then restart and enable the service.

```bash
sudo nginx -t
sudo systemctl restart nginx
sudo systemctl enable nginx
```

**Verification:** `curl -I http://localhost` should return `200 OK`.

**Prevention:** run `sudo nginx -t` after every configuration change.

**What I learned:** check the line in the error message and the line before it.
