# Squid

[Squid](https://wiki.squid-cache.org/) is a free web proxy server that can be configured as a web filter. 

## Proxy modes

You can configure a web proxy in one of two modes:

1. Explicit
2. Intercept

### Explicit

In explicit mode, clients must be configured to connect to the proxy using HTTP Connect. Squid can be configured using [these instructions for the Raspberry Pi](https://danscourses.com/turn-a-raspberry-pi-into-a-web-filter-proxy-with-squidguard/). Explicit mode allows you to set up proxy authentication, [which cannot be used in intercept mode](https://wiki.squid-cache.org/SquidFaq/InterceptionProxy#Why_can.27t_I_use_authentication_together_with_interception_proxying.3F). Explicit mode can be tested easily, for example using `curl -x localhost:3128 <url>`.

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

The client normally sends the server hostname in clear text in the SSL handshake as part of SNI. You can configure Squid to "peek" at the server hostname, without decrypting the traffic. This will not generate any browser errors.

## Debugging

Install tcpdump:

```
sudo apt-get update
sudo apt-get install tcpdump
```

