## Flask app

```
sudo pip3 install flask-sqlalchemy flask-login
git clone https://github.com/alexium/internet-filter.git
cd internet-filter
export FLASK_APP=portal
export FLASK_ENV=development
flask init-db
flask run --host=0.0.0.0
```

## Gunicorn

Install and test:

```
sudo adduser --no-create-home --disabled-login --group gunicorn
sudo adduser --no-create-home --disabled-login --ingroup gunicorn gunicorn
sudo pip3 install gunicorn
gunicorn --bind 0.0.0.0:5000 'portal:create_app()'
```

Configure systemd so that Gunicorn runs automatically:

```
$ cat /etc/systemd/system/gunicorn.socket
[Unit]
Description=gunicorn socket

[Socket]
ListenStream=/run/gunicorn.sock
User=gunicorn

[Install]
WantedBy=sockets.target

$ cat /etc/systemd/system/gunicorn.service
[Unit]
Description=gunicorn daemon
Requires=gunicorn.socket
After=network.target

[Service]
Type=notify
User=gunicorn
Group=gunicorn
RuntimeDirectory=gunicorn
WorkingDirectory=/home/pi/internet-filter
ExecStart=/usr/local/bin/gunicorn 'portal:create_app()' 
ExecReload=/bin/kill -s HUP $MAINPID
KillMode=mixed
TimeoutStopSec=5
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

Start, test and view logs:

```
systemctl enable --now gunicorn.socket
sudo -u gunicorn curl --unix-socket /run/gunicorn.sock http
tail /var/log/syslog
```



