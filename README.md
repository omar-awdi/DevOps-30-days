# 30 Days of DevOps Troubleshooting

One realistic practice incident per day on Rocky Linux, each different from the others.
Topics: Linux permissions, systemd, networking, firewalld, Nginx, SSH, logs, Git, Docker.

| Day | Problem | Topics |
|-----|---------|--------|
| 1 | Nginx returns 403 Forbidden on a new page | Permissions, logs, SELinux |

---

## Day 1: Nginx returns 403 Forbidden

**Symptom:** `new.html` returns `403 Forbidden`, although Nginx is `active` and the port is open.

**Investigation**

```bash
sudo tail -n 20 /var/log/nginx/error.log
ls -l /usr/share/nginx/html/new.html
namei -l /usr/share/nginx/html/new.html
```

The error log shows `(13: Permission denied)`.

**Root cause:** the file was `-rw------- root root`, so the `nginx` worker could not read it.

**Fix**

```bash
sudo chmod 644 /usr/share/nginx/html/new.html
```

**Verification:** repeat the failing request and expect `200 OK`.

```bash
curl -I http://localhost/new.html
```

**Prevention:** after each deployment, check file permissions and SELinux labels, then request the page.

**Also worth knowing:** a wrong SELinux label (e.g. `user_home_t`) causes the same 403 even with `644`.
Check with `ls -Z` and `sudo ausearch -m AVC -ts recent`; fix with `sudo restorecon -v <file>`.

---

## Template

## Day N: Title

**Symptom:**

**Investigation**

**Root cause:**

**Fix**

**Verification:**

**Prevention:**

**What I learned:**
