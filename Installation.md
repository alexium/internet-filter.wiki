# Captive Portal

The Captive Portal and Squid installation instructions were tested on a Raspberry Pi running the following version:

```
$ uname -a
Linux raspberrypi 4.19.75-v7l+ #1270 SMP Tue Sep 24 18:51:41 BST 2019 armv7l GNU/Linux
```

You can [enable SSH](https://www.raspberrypi.org/documentation/remote-access/ssh/) on the Pi.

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
sudo adduser --group gunicorn
sudo adduser --no-create-home --disabled-login --ingroup gunicorn gunicorn
sudo pip3 install gunicorn
sudo chown -R gunicorn instance
sudo su gunicorn -c "gunicorn --bind 0.0.0.0:5000 'portal:create_app()'"
```

Set up the production database:

```
python3
from portal import create_app
from portal.database import DB, User
from werkzeug.security import generate_password_hash
app=create_app()
app.app_context().push()
DB.create_all(app=app)
password=generate_password_hash('xxxx', method='sha256')
new_user = User(username='john', password=password)
DB.session.add(new_user)
DB.session.commit()
^D
sudo chown gunicorn instance/prod.db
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
journalctl -u gunicorn.socket
```

## Nginx

```
sudo apt-get install nginx
cd /var/www
sudo mkdir css
cd css
sudo wget https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css
```

# Squid proxy

