# Debugging

This documents some of the commands that I used to debug the system.

## Gunicorn

Test and view logs:

```
sudo -u gunicorn curl --unix-socket /run/gunicorn.sock http
tail /var/log/syslog
journalctl -u gunicorn.socket
```


