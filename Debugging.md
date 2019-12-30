# Debugging

This documents some of the commands that I used to debug the system.

## Squid

Install tcpdump:

```
sudo apt-get update
sudo apt-get install tcpdump
```

## EdgeRouter

### Configuration

Configure a firewall rule so that you do not lock yourself out of the internet during installation.

```
    modify SQUID {
        rule 10 {
            action accept
            description "Allow john laptop traffic"
            source {
                mac-address 00:E0:4C:68:01:33
            }
        }
```

The /config/config.boot is the saved configuration. The `show configuration` command displays the active configuration, which has been committed, but not necessarily saved. 

### Cron

Logs for the shell script: `/var/log/vyatta/cfg-stdout.log`


To log when the cron jobs are executed in `/var/log/messages`, change log level from notice to info:

```
set system syslog global facility cron level info
```

Cron schedule is configured in `/etc/cron.d/vyatta-crontab`.

The normal way to log output from cron commands is something like the following:

```
command 2>&1 | /usr/bin/logger -t <name>
```

But it seems that Vyatta cron does not permit redirecting output. So the shell script calls `logger` when started in non-interactive mode.

### Documentation

* https://vyos.readthedocs.io/
