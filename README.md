# Kubernetes Ingress Demo

This project deploys two web applications to Kubernetes and routes traffic to
them through an NGINX Ingress Controller.

| Application | Container image | Kubernetes Service |
| --- | --- | --- |
| App 1 | `nginx` | `app1-service` |
| App 2 | `httpd` | `app2-service` |

The included [ingress.yaml](./ingress.yaml) configures **path-based routing**:

- `http://<INGRESS-IP>/app1` routes to App 1.
- `http://<INGRESS-IP>/app2` routes to App 2.

You can also configure **host-based routing** to use custom domains such as
`app1.example.com` and `app2.example.com`. That requires adding host rules to
the Ingress and DNS records pointing those names to the Ingress Controller's
external address; the included manifest does not currently define those host
rules.

## Architecture

```text
Client -> DNS (custom-domain setup) -> Ingress Controller -> Ingress rule
       -> Kubernetes Service -> Pod -> Container
```

The Ingress Controller receives HTTP(S) traffic and selects a Service based on
the request's host name and/or URL path.

## Real-time request flow

For the included path-based rules, a request to
`http://<INGRESS-IP>/app1` moves through the system like this:

1. The client sends an HTTP request to the Ingress Controller's external
   address with the path `/app1`.
2. The cloud load balancer forwards the connection to the NGINX Ingress
   Controller. The exact network path depends on the cluster and controller
   Service configuration.
3. NGINX matches `/app1` against the Ingress rule and selects `app1-service`.
   The manifest's `rewrite-target: /` annotation rewrites the upstream request
   path to `/`.
4. Kubernetes Service routing sends the request to a ready endpoint for
   `app1-service`. That Service selects Pods labeled `app: app1`. The cluster
   network implementation (for example, kube-proxy or an eBPF dataplane)
   determines the precise packet-forwarding mechanism.
5. The selected Pod's network namespace delivers the request to the web server
   process listening on port 80 inside the container. The process handles the
   request and returns a response along the connection.

The image (`nginx` or `httpd`) is the packaged filesystem and configuration
used to start the container. The running container is not an extra network
hop after the Pod; it runs inside the Pod, which provides the network identity
used by the Service. The same flow applies to `/app2`, whose Service selects
Pods labeled `app: app2`.

To observe a request and the corresponding workload logs while the cluster is
running, use separate terminals:

```sh
kubectl get pods -o wide -w
kubectl logs -f deployment/app1
```

In another terminal, send a request through the Ingress:

```sh
curl -v http://<INGRESS-IP>/app1
```

The logs show what the application records; they do not necessarily expose
every proxy or network event. For controller-level details, inspect the
Ingress Controller logs and events as well.

## Prerequisites

- A Kubernetes cluster (AKS, EKS, GKE, or another supported cluster).
- `kubectl` configured to access the cluster.
- An NGINX Ingress Controller installed, typically in the `ingress-nginx`
  namespace.
- A domain name and access to its DNS settings for custom-domain routing.

## Deploy the applications and path-based Ingress

From the repository root, apply the Deployments, Services, and Ingress:

```sh
kubectl apply -f app1/
kubectl apply -f app2/
kubectl apply -f ingress.yaml
```

Check that the resources and Ingress Controller are ready:

```sh
kubectl get deployments,services,ingress
kubectl get svc -n ingress-nginx
```

Use the `EXTERNAL-IP` of `ingress-nginx-controller` to access the applications:

```text
http://<INGRESS-IP>/app1
http://<INGRESS-IP>/app2
```

If the external address is still `<pending>`, wait for the cloud load balancer
to provision it. Some providers return a hostname instead of an IP address.

## Configure custom domains

To route `app1.example.com` and `app2.example.com` to separate applications:

1. Replace `example.com` with your domain.
2. Add host rules like the following to the Ingress manifest (these rules
   replace the current path-based rules):

   ```yaml
   apiVersion: networking.k8s.io/v1
   kind: Ingress
   metadata:
     name: domain-ingress
   spec:
     ingressClassName: nginx
     rules:
       - host: app1.example.com
         http:
           paths:
             - path: /
               pathType: Prefix
               backend:
                 service:
                   name: app1-service
                   port:
                     number: 80
       - host: app2.example.com
         http:
           paths:
             - path: /
               pathType: Prefix
               backend:
                 service:
                   name: app2-service
                   port:
                     number: 80
   ```

3. Apply the updated manifest:

   ```sh
   kubectl apply -f ingress.yaml
   ```

4. At your DNS provider, create an `A` record for each domain pointing to the
   Ingress Controller's external IP:

   | Record name | Type | Value |
   | --- | --- | --- |
   | `app1.example.com` | `A` | `<INGRESS-IP>` |
   | `app2.example.com` | `A` | `<INGRESS-IP>` |

   If your provider gives the load balancer a hostname rather than an IP,
   configure the appropriate DNS record type (often `CNAME`) instead.
5. After DNS has propagated, visit `http://app1.example.com` and
   `http://app2.example.com`.

## HTTPS

For production, serve the domains over HTTPS. The Ingress can reference a TLS
Secret containing the certificate and private key. Alternatively, install
cert-manager and configure an issuer (for example, Let's Encrypt) to automate
certificate issuance and renewal. Follow the documentation for your cluster's
Ingress Controller and certificate issuer.

## Routing notes

- Multiple host names can share one Ingress Controller and load balancer
  address.
- Host-based routing is a good fit when applications have their own domains.
- Path-based routing is useful when applications share a host, as in the
  included demo.
- TLS termination typically happens at the Ingress Controller.

## Interview Q&A (around 7 years' experience)

These sample answers emphasize design choices, operational trade-offs, and
production ownership rather than definitions alone.

### 1. How does an Ingress request reach an application in this setup?

The client resolves the domain to the Ingress Controller's external address
and sends an HTTP request with a `Host` header and path. The controller
implements the Ingress rules, selects a matching backend, and forwards the
request to the Kubernetes Service. The Service selects ready Pods using its
label selector. In this repository, the Services select Pods labeled `app1`
and `app2`.

### 2. What is the difference between an Ingress resource and an Ingress Controller?

The Ingress resource is a Kubernetes API object that declares HTTP(S) routing
rules. It does not process traffic by itself. An Ingress Controller watches
those resources and configures a proxy or load balancer to implement them.
I verify that the intended controller is installed and that the Ingress class
matches it; this manifest uses `ingressClassName: nginx`.

### 3. How do host-based and path-based routing differ, and when would you use each?

Host-based routing matches the request's host, for example
`app1.example.com`, and is useful when applications need separate domains.
Path-based routing matches the URL path, for example `/app1` and `/app2`, and
is useful when applications share a domain. I choose based on DNS, application
URL behavior, and ownership boundaries. This repository currently demonstrates
path-based routing; its custom-domain example uses host-based rules instead.

### 4. How can multiple domains use one public IP?

Each DNS record can resolve to the same Ingress Controller address. The
controller distinguishes requests using the HTTP `Host` header (and TLS SNI
during a TLS handshake) and routes each host to its backend. DNS only directs
clients to the address; the Ingress rules perform the application routing.

### 5. What does `rewrite-target: /` do, and what should you watch for?

It tells the NGINX Ingress Controller to rewrite matched request paths to `/`.
That can work for simple root-served applications, but it can break apps that
expect their original path or serve assets and links under a path prefix. I
confirm the application's base-path behavior and test redirects and static
assets. If paths must be preserved or selectively rewritten, I use an
appropriate controller-specific rule and validate it against that
controller's documentation. I also avoid applying a rewrite annotation more
broadly than intended.

### 6. How would you enable HTTPS and manage certificates?

I would configure TLS on the Ingress with the correct host names and a TLS
Secret in the same namespace as the Ingress. For a managed lifecycle, I would
use cert-manager with an approved issuer, validate DNS or HTTP challenge
requirements, and monitor certificate expiry and renewal. I would also confirm
that HTTP redirects to HTTPS are intentional and that the certificate covers
every served hostname.

### 7. A domain returns 404 or the wrong application. How do you troubleshoot?

I work through the request path: verify DNS resolution and the external
address, test the request with the expected host header, inspect the Ingress
rules and class, then check controller events and logs. Next I verify the
Service selector and its ready endpoints, followed by Pod readiness and
application logs. For example:

```sh
kubectl describe ingress
kubectl get ingress,services,endpoints
kubectl get pods --show-labels
kubectl describe service app1-service
kubectl logs -n ingress-nginx deploy/ingress-nginx-controller
```

I distinguish a controller-level 404 (often no matching host/path) from an
application response, and check whether a rewrite changed the path.

### 8. What would you improve before using this demo in production?

I would use maintained, pinned application image versions and a controlled
image update process; define readiness and liveness probes and resource
requests/limits; configure replicas and disruption planning appropriate to
availability goals; and add TLS, monitoring, and access controls. I would
validate the Ingress Controller's own replicas, scaling, upgrades, and
availability separately from the application workloads. The current demo is
intentionally minimal and does not include these production controls.

### 9. Does an Ingress provide high availability by itself?

No. Ingress rules describe routing, while availability depends on the
controller, its load balancer, DNS, backend replicas, and the cluster. I assess
failure domains, run enough controller and application replicas for the
service-level objective, configure health checks and disruption budgets where
appropriate, and test node or zone failure scenarios. A single external IP
does not by itself guarantee availability.

### 10. When would you consider Gateway API instead of Ingress?

I would consider Gateway API when the platform needs more expressive routing,
clear separation between infrastructure and application ownership, or
standardized capabilities beyond the Ingress API. I would first confirm
controller support, feature parity, operational maturity, and a migration and
rollback plan. For straightforward HTTP host/path routing, Ingress may remain
the simpler fit.
