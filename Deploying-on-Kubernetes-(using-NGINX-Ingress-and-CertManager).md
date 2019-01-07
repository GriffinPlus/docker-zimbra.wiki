
# WORK IN PROGRESS...

----

# Overview

This how-to addresses the deployment of the Zimbra container on a Kubernetes cluster that is running [NGINX Ingress](https://github.com/kubernetes/ingress-nginx) to reverse-proxy web traffic to web services in the cluster and [CertManager](https://github.com/jetstack/cert-manager) to manage X.509 certificates for these services.

# Howto

## Step 1) Creating a Namespace

Running the Zimbra container requires some resources to be created in the Kubernetes cluster. It is recommended to put these resources in a namespace dedicated to Zimbra. This can be done by creating a file with the following content:

```yaml
# namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: zimbra
```

The namespace can be created using the following command:
```shell
me@kube:~$ kubectl apply -f namespace.yaml
namespace/zimbra created
```

## Step 2) Creating the Deployment

The following resource definition creates a deployment containing the Zimbra container. For the sake of simplicity it uses a `hostPath` volume. Please adjust this part according to your cluster setup.

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: zimbra
  name: zimbra
  namespace: zimbra
spec:
  replicas: 1
  selector:
    matchLabels:
      app: zimbra
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: zimbra
      annotations:
        container.apparmor.security.beta.kubernetes.io/zimbra: unconfined
        container.seccomp.security.alpha.kubernetes.io/zimbra: unconfined
    spec:
      terminationGracePeriodSeconds: 180
      containers:
      - name: zimbra
        image: griffinplus/zimbra
        env:
        - name: EXTERNAL_HOST_FQDN
          value: zimbra.griffin.plus
        volumeMounts:
        - name: zimbra
          mountPath: /data
        - name: tls-certs
          mountPath: /data/app/tls
          readOnly: true
        imagePullPolicy: Always
        securityContext:
          capabilities:
            add:
            - NET_ADMIN
            - SYS_ADMIN
            - SYS_PTRACE
      volumes:
      - name: zimbra
        hostPath:
          path: "/kube-data/zimbra"
      - name: tls-certs
        secret:
          secretName: tls-zimbra.griffin.plus
          items:
          - key: tls.key
            path: zimbra.key
          - key: tls.crt
            path: zimbra.crt
      restartPolicy: Always
```

The container requires some extra permissions to run properly. For details about this, please see the [documentation](https://github.com/GriffinPlus/docker-zimbra) of the Zimbra container.

The environment variable `EXTERNAL_HOST_FQDN` must be set to the hostname the Zimbra installation should be known in the internet. It configures the internal split-horizon DNS server, so the Zimbra container has an adjusted view of itself.

## Step 3) Creating Services

The deployment created in the previous step has a dynamic cluster ip and is only visible within the cluster. To make Zimbra accessable from other pods within the cluster a service resource needs to be added:

```yaml
# service-internal.yaml
apiVersion: v1
kind: Service
metadata:
  name: zimbra
  namespace: zimbra
spec:
  selector:
    app: zimbra
  type: ClusterIP
  ports:
  - name: smtp
    port: 25
    protocol: TCP
  - name: http
    port: 80
    protocol: TCP
  - name: pop3
    port: 110
    protocol: TCP
  - name: imap
    port: 143
    protocol: TCP
  - name: https
    port: 443
    protocol: TCP
  - name: smtps
    port: 465
    protocol: TCP
  - name: submission
    port: 587
    protocol: TCP
  - name: imaps
    port: 993
    protocol: TCP
  - name: pop3s
    port: 995
    protocol: TCP
  - name: xmpp
    port: 5222
    protocol: TCP
  - name: xmpp-lagacy
    port: 5223
    protocol: TCP
```

The added service makes Zimbra accessable in the cluster, but not to the public internet.

The following service resource makes public services visible on the specified IP address. This way is only practical, if the cluster consists of only one worker node. For multi-node clusters a *NodePort* service would be a better approach.

```yaml
# service-external.yaml
apiVersion: v1
kind: Service
metadata:
  name: zimbra-public
  namespace: zimbra
spec:
  selector:
    app: zimbra
  ports:
    - name: smtp
      port: 25
      protocol: TCP
    - name: pop3
      port: 110
      protocol: TCP
    - name: imap
      port: 143
      protocol: TCP
    - name: smtps
      port: 465
      protocol: TCP
    - name: submission
      port: 587
      protocol: TCP
    - name: imaps
      port: 993
      protocol: TCP
    - name: pop3s
      port: 995
      protocol: TCP
    - name: xmpp
      port: 5222
      protocol: TCP
    - name: xmpp-lagacy
      port: 5223
      protocol: TCP
    - name: adminpanel
      port: 7071
      protocol: TCP
  externalIPs:
  - 85.235.64.101
```

## Step 4) Getting a X.509 Certificate for Zimbra

Zimbra needs a X.509 certificate for encrypted communication. If the cluster is using *CertManager* to manage certificates, the following *Certificate* resource will request a certificate:

```yaml
# certificate.yaml
apiVersion: certmanager.k8s.io/v1alpha1
kind: Certificate
metadata:
  name: zimbra.griffin.plus
  namespace: zimbra
spec:
  secretName: tls-zimbra.griffin.plus
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
  commonName: zimbra.griffin.plus
  dnsNames:
  - zimbra.griffin.plus
  acme:
    config:
    - http01:
        ingressClass: nginx
      domains:
      - zimbra.griffin.plus
```

## Step 5) Ingress

At last an *Ingress* resource is needed to configure the NGINX ingress controller to forward handle web traffic appropriately. The ingress controller will terminate the TLS connection and talk to the Zimbra web server via HTTP only.

```yaml
# ingress.yaml
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: zimbra.griffin.plus
  namespace: zimbra
  annotations:
    nginx.ingress.kubernetes.io/backend-protocol: HTTP
spec:
  tls:
  - hosts:
    - zimbra.griffin.plus
    secretName: tls-zimbra.griffin.plus
  rules:
  - host: zimbra.griffin.plus
    http:
      paths:
      - backend:
          serviceName: zimbra
          servicePort: 80
```
