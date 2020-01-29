# Squid

[Squid](https://wiki.squid-cache.org/) is a free web proxy server that can be configured as a web filter. 

## Proxy modes

You can configure a web proxy in one of two modes:

1. Explicit
2. Intercept

### Explicit

In explicit mode, clients must be configured to connect to the proxy using HTTP Connect. Squid can be configured using [these instructions for the Raspberry Pi](https://danscourses.com/turn-a-raspberry-pi-into-a-web-filter-proxy-with-squidguard/). 

### Intercept

Intercept mode means that clients do not have to be configured to connect to the proxy. Instead, web requests are transparently routed through the proxy by a network device. Squid has three modes of intercept proxying:

1. Default
2. Bump
3. Splice

#### Default

In default mode, the proxy terminates the client request and creates a new HTTP(S) connection to the server. Squid presents the client with its own SSL certificate and can thus decrypt all parts of the traffic. This works fine for HTTP traffic but triggers browser security errors for HTTPS traffic

#### Bump

In "bump" mode, the proxy terminates the client request and creates a new HTTP(S) connection to the server. Squid presents a certificate to the client that mimics the server's certificate and can thus decrypt all parts of the traffic. Browsers may detect this type of man-in-the-middle attack and trigger a security warning. 

#### Splice

In splice mode, the packets from the client are forwarded to the server without decrypting. This is the only intercept mode that does not trigger security warnings for HTTPS traffic.

The client normally sends the server hostname in clear text in the SSL handshake as part of SNI. You can configure Squid to "peek" at the server hostname, without decrypting the traffic.

## Proxy auth

Explicit mode allows you to set up proxy authentication, [which cannot be used in intercept mode](https://wiki.squid-cache.org/SquidFaq/InterceptionProxy#Why_can.27t_I_use_authentication_together_with_interception_proxying.3F).

Run Squid on two ports:

http_port 3128
http_port 3129

Port 3128 filters web access for unauthenticated users. Port 3129 allows unfiltered web access. The squid.conf directives are:

```
acl filtered localport 3128
acl unfiltered localport 3129
acl auth_users proxy_auth REQUIRED
url_rewrite_access deny unfiltered
auth_param basic program /usr/lib/squid/basic_ncsa_auth /etc/squid/passwd
http_access allow auth_users unfiltered
http_access allow filtered localnet
http_access deny all
```

Create a user with the following shell comands:

`sudo htpasswd -c /etc/squid/passwd john`

Then test:

curl -x 192.168.3.10:3128 https://www.google.com/          # fails
curl -x 192.168.3.10:3128 https://www.headroyce.org/       # works
curl -x 192.168.3.10:3129 https://www.google.com/          # prompt for auth
curl -x 192.168.3.10:3129 --proxy-anyauth -U john:pw <url> # works

You can use a [Chrome extension](https://chrome.google.com/webstore/detail/proxy-auto-auth/ggmdpepbjljkkkdaklfihhngmmgmpggp) to enter your username and password automatically. 

I encountered various problems with proxy auth and ended up not using it:

1. Performance: Authenticated users have to go through the proxy, even though their traffic is not filtered. There may be performance impact.

2. Chrome OS support: Chrome OS does not list proxy auth as a fully supported feature. Operating system services such as system updates, time and date settings may not work. My experience was that the feature did not always work, and it was difficult to debug. I encountered [this issue](https://superuser.com/questions/448184/google-chrome-proxy-authentication-dialogue-timeout). I could not get one of our Chromebooks to connect to the proxy. Another Chromebook worked with proxy auth when a user was logged in with a Gmail account but not with a G Suite account.

3. Chrome policies: The administrators of our children's school disable the proxy settings on student Chromebooks to prevent students from bypassing the school's controls.

## Debugging

Explicit mode can be tested from the command line using:

`curl -x localhost:3128 <url>`

When testing intercept mode from your developer machine, you can use the Captive Portal to disable traffic routing through the proxy, when you need to access the internet. 

Install tcpdump:

```
sudo apt-get update
sudo apt-get install tcpdump
```

Add the following to [raise the log level](https://wiki.squid-cache.org/SquidFaq/SquidLogs) in /var/log/squid/cache.log:

`debug_options ALL,3 33,9 83,9`

Add [additional fields to the logs](http://www.squid-cache.org/Doc/config/logformat/):

```
logformat sslbump %tl %>a %Ss/%03<Hs %<st %rm %>ru %[un %Sh/%<a %mt %ssl::>sni
access_log daemon:/var/log/squid/access.log sslbump
```

You can reload the Squid configuration file with:

`sudo squid -k reconfigure`
