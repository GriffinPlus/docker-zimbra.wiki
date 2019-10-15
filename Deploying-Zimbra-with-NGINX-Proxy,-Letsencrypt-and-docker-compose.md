# Overview

This how-to addresses the deployment of the Zimbra container on a Docker host with *docker-compose* to kick off Zimbra with free X.509 certificates issued by the Letsencrypt certificate authority. To achieve this Zimbra is run along with Jason Wilder's [nginx-proxy](https://github.com/jwilder/nginx-proxy) and the Yves Blusseau's [letsencrypt-nginx-proxy-companion](https://github.com/JrCs/docker-letsencrypt-nginx-proxy-companion).

The following examples make some assumptions about the environment:
- The Zimbra server is accessable on the public internet using the hostname `zimbra.my-domain.com`, i.e. DNS is set up correctly
  - An 'A' and optionally 'AAAA' record defining the hostname of the Zimbra installation on the internet is pointing to your cluster node(s)
  - An 'MX' record for the domain(s) Zimbra should handle is/are pointing to this hostname

Please adjust the examples to fit your needs.

# Howto

## Step 1 - Configuring a User-Defined Network

If you do not already have an user-defined network for public services, you can create a simple bridge network (called *frontend* in the example below) and define the subnets, from which docker will allocate ip addresses for containers. Most probably you will have only one IPv4 address for your server, so you should choose a subnet from the site-local ranges (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16). Docker takes care of connecting published services to the public IPv4 address of the server. Any IPv6 enabled server today has at least a /64 subnet assigned, so any single container can have its own IPv6 address, network address translation (NAT) is not necessary. Therefore you should choose an IPv6 subnet that is part of the subnet assigned to your server. Docker recommends to use a subnet of at least /80, so it can assign IP addresses by ORing the (virtual) MAC address of the container with the specified subnet.
```
docker network create -d bridge \
  --subnet 192.168.0.0/24 \
  --subnet 2001:xxxx:xxxx:xxxx::/80 \
  --ipv6 \
  frontend
```

## Step 2 - Create a Volume for the Zimbra Container

The *zimbra* container installs a minimalistic Ubuntu 18.04 LTS and Zimbra onto a docker volume. You can create a named volume using the following command:

```
docker volume create zimbra-data
```

## Step 3 - Install Zimbra

Before installing Zimbra, you should ensure that your DNS contains the following records:
- An `A` record mapping the FQDN of the Zimbra container to the public IPv4 address of the docker host (e.g. zimbra.my-domain.com), the docker host maps the service ports to the container.
- An `AAAA` record mapping the FQDN of the Zimbra container to its public IPv6 address (e.g. zimbra.my-domain.com)
- A `MX` record with the hostname of the Zimbra container (as specified by the `A`/`AAAA` records)

The following command will install *Zimbra* onto the created volume. You will have the chance to customize Zimbra using Zimbra's menu-driven installation script. You can install all features except the *DNS Cache* as it will interfere with the DNS cache shipped with the container. Please replace the hostname with the hostname you specified in the `A`/`AAAA` DNS records. Since the IPv4 address via which the container will be publicly accessable, is actually assigned to the docker host, the installation script will complain that there is a problem with the DNS. Just ignore the warning and proceed. It will be working at the end.