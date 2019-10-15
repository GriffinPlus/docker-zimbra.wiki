# Overview

This how-to addresses the deployment of the Zimbra container on a Docker host with *docker-compose* to kick off Zimbra with free X.509 certificates issued by the Letsencrypt certificate authority. To achieve this Zimbra is run along with Jason Wilder's [nginx-proxy](https://github.com/jwilder/nginx-proxy) and the Yves Blusseau's [letsencrypt-nginx-proxy-companion](https://github.com/JrCs/docker-letsencrypt-nginx-proxy-companion).

The following examples make some assumptions about the environment:
- The Zimbra server is accessable on the public internet using the hostname `zimbra.my-domain.com`, i.e. DNS is set up correctly
  - An 'A' record defining the hostname of the Zimbra installation on the internet is pointing to your cluster node(s)
  - An 'MX' record for the domain(s) Zimbra should handle is/are pointing to this hostname

Please adjust the examples to fit your needs.
