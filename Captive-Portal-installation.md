## Gunicorn

Install:

`sudo pip3 install gunicorn`

Configure systemd:

`$ cat /etc/systemd/system/gunicorn.socket`
`[Unit]`
`Description=gunicorn socket`

`[Socket]`
`ListenStream=/run/gunicorn.sock`
`User=www-data`

`[Install]`
`WantedBy=sockets.target`

`$ cat /etc/systemd/system/gunicorn.service`
`[Unit]`
`Description=gunicorn daemon`
`Requires=gunicorn.socket`
`After=network.target`

`[Service]`
`Type=notify`
`User=www-data`
`Group=www-data`
`RuntimeDirectory=gunicorn`
`WorkingDirectory=/home/pi/internet-filter`
`ExecStart=/usr/local/bin/gunicorn 'portal:create_app()' `
`ExecReload=/bin/kill -s HUP $MAINPID`
`KillMode=mixed`
`TimeoutStopSec=5`
`PrivateTmp=true`

`[Install]`
`WantedBy=multi-user.target`

Start Gunicorn:

`systemctl enable --now gunicorn.socket`

Test:

`sudo -u www-data curl --unix-socket /run/gunicorn.sock http`

Gunicorn logs to /var/log/syslog.


