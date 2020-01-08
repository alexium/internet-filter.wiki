* [Cabinet](#cabinet)
* [Router](#router)
  * [Firmware](#firmware)
  * [Backup](#backup)
* [Portal](#portal)
  * [Flask](#flask)
  * [Gunicorn](#gunicorn)
  * [Nginx](#nginx)
* [Squid](#squid)
* [Clients](#clients)
  * [Chromebooks](#chromebooks)

# Cabinet

You need a locked cabinet to hold the routers in order to prevent anyone from connecting a cable directly to your ISP's router and getting unfiltered internet access. I used this [H Wilson metal utility cart](https://www.amazon.com/dp/B005IGYOBW/).

# Router

This installation was tested on an [Ubiquiti EdgeRouter ER-X](https://www.ui.com/edgemax/edgerouter-x/) running EdgeOS v2.0.6.

## Firmware

Upgrade firmware:

```
add system image https://dl.ui.com/firmwares/edgemax/v2.0.x/ER-e50.v2.0.6.5208541.tar
show system image 
reboot
add system boot-image
reboot
```

## Backup

You can backup the EdgeRouter configuration by downloading from the System page in the web interface, then save  to a storage service like Google Drive.

# Portal

The Captive Portal installation was tested on a Raspberry Pi running the following version of Raspbian:

```
$ cat /etc/os-release
PRETTY_NAME="Raspbian GNU/Linux 10 (buster)"
$ uname -a
Linux raspberrypi 4.19.75-v7l+ ...
```

[Enable SSH](https://www.raspberrypi.org/documentation/remote-access/ssh/) on the Pi.

## Flask

```
sudo pip3 install flask-sqlalchemy flask-login
git clone https://github.com/alexium/internet-filter.git
cd internet-filter
export FLASK_APP=portal
export FLASK_ENV=development
flask init-db
flask run --host=0.0.0.0
```

Set up the production environment, to override Flask environment variables in `portal/__init__.py`:

```
$ cat instance/prod.cfg
SECRET_KEY = b'xxxxxx'
SQLALCHEMY_DATABASE_URI='sqlite:////home/pi/internet-filter/instance/prod.db'
SERVER_NAME='192.168.3.10'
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

# Squid

The Squid installation was tested on a Raspberry Pi running the following version of Raspbian:

```
$ cat /etc/os-release

$ uname -a
Linux raspberrypi 4.19.75-v7l+ ...
```

# Clients

You do not need to do any client configuration if you are filtering at the DNS layer or if you are filtering at the network layer using a transparent proxy.

However, you may need to close some security loopholes on clients to ensure that they can only connect to your network. Otherwise they could get unfiltered internet access by connecting to other networks from their devices.

The only type of client with which I am familiar are Chromebooks.

## Chromebooks

You cannot disable wireless on a Chromebook unless you have a Chrome Enterprise plan. If there are any open wireless networks around your home then your children can get unfiltered network access. If your child takes their Chromebook to a public space with an open wifi network then they can get unfiltered internet access.

Your children's Chromebooks may be managed by their school using a Chrome Enterprise plan. In this case, their school may have some options to prevent unfiltered internet access when off campus. You can talk to your school's network administrator to figure out options. They may be able to lock down network settings or configure their web filter when the student is off campus.

