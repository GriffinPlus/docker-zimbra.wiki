# Overview

This how-to addresses the deployment of the Zimbra container on a Docker host with *docker-compose* to kick off Zimbra with free X.509 certificates issued by the Letsencrypt certificate authority. To achieve this Zimbra is run along with Jason Wilder's [nginx-proxy](https://github.com/jwilder/nginx-proxy) and the Yves Blusseau's [letsencrypt-nginx-proxy-companion](https://github.com/JrCs/docker-letsencrypt-nginx-proxy-companion).

# Howto

The steps to perform are pretty the same as the steps for a Zimbra container on a docker host, so please see [here](https://github.com/GriffinPlus/docker-zimbra/wiki/Deploying-Zimbra-on-Docker-Host).

After installing Zimbra on the volume, the [docker-compose.yml](https://github.com/GriffinPlus/docker-zimbra/blob/master/docker-compose.yml) shipped with the repository can be used to fetch X.509 certificates from Letsencrypt and configure the Zimbra container to update its TLS settings appropriately.

The letsencrypt companion fetches fresh certificates, if necessary. The Zimbra container comes with a script that monitors changes to the certificate files and updates Zimbra's TLS settings, if it detects a change.
