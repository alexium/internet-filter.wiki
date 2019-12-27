Here is a list of features that would make this more of an enterprise-grade system.

## Content and URL filtering

Configure the Squid Proxy to bump connections by mimicking the destination server certificate. This requires that clients trust the Certificate Authority used by the Squid Proxy. Requests to hosts that are not in the whitelist can be filtered based on the URL and content. Performance testing would need to be done.

## High availability

Provide a high availability configuration for the Squid Proxy and Captive Portal service. High Availability for the router is not within scope, given that this will depend on the design of the local network.

## Remote administration

Enable the local administrator to set up an SSH tunnel from the Captive Portal server to a bastion host. This will allow remote administration of the system.

## Blacklists

Allow use of blacklists to filter by host name.

## Granting unfiltered internet access to an IP address

Allow an authenticated user to grant unfiltered internet access to an end user IP address for a specified period of time. 

## Monitoring, logging, reporting

Production quality monitoring, logging and reporting. 

Free monitoring and alerting using [UptimeRobot heartbeat monitoring](https://uptimerobot.com/heartbeatMonitoring) which can be called via a health check script.

## User authentication

Ability to plug in to existing authentication systems like Google Sign-In or OpenID Connect.

## Safe search

Configure to ensure safe search only. 

## Security review

Perform a security review and implement any recommendations for hardening.
