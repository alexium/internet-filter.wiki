# Intercept

Intercept mode means that clients do not have to be configured to connect to the proxy. Instead, web requests are transparently routed through the proxy by a network device. Squid has three modes of intercept proxying:

1. Default
2. Bump
3. Splice

## Default

In default mode, the proxy terminates the client request and creates a new HTTP(S) connection to the server. Squid presents the client with its own SSL certificate and can thus decrypt all parts of the traffic. This works fine for HTTP traffic but triggers browser security errors for HTTPS traffic

## Bump

In "bump" mode, the proxy terminates the client request and creates a new HTTP(S) connection to the server. Squid presents a certificate to the client that mimics the server's certificate and can thus decrypt all parts of the traffic. Browsers may detect this type of man-in-the-middle attack and trigger a security warning. 

## Splice

In splice mode, the packets from the client are forwarded to the server without decrypting. This is the only intercept mode that does not trigger security warnings for HTTPS traffic.
