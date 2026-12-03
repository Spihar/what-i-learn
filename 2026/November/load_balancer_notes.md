# Load Balancers

**Notes dated:** 2--3 December 2026

## 1. Forward Proxy vs. Reverse Proxy

### Forward proxy

-   A forward proxy sits in front of **clients**.
-   It manages the clients' **outbound requests** to the internet.

### Reverse proxy

-   A reverse proxy sits in front of **backend servers**.
-   It manages **inbound requests** from clients and forwards them to
    the appropriate backend server.
-   The notes give **Nginx** as an example.

## 2. Request-flow diagrams

### Reverse proxy

``` text
                 ┌───────────────┐
Client  ⇄        │ Reverse proxy │ ⇄  Server 1
                 └───────────────┘ ⇄  Server 2
```

The client communicates with the reverse proxy, which distributes
requests to backend servers.

### Forward proxy

``` text
Client  ⇄  Forward proxy  ⇄  Internet / servers
```

The forward proxy handles the client's outbound requests.

## 3. Load-balancing algorithms

The notes divide load-balancing algorithms into two categories.

### Static algorithms

-   **Round Robin**
-   **Weighted Round Robin**
-   **IP Hash**

### Dynamic algorithms

-   **Least Connections**
-   **Weighted Least Connections**

## 4. Quick revision

  -----------------------------------------------------------------------
  Topic                               Key point
  ----------------------------------- -----------------------------------
  Forward proxy                       Sits in front of clients and
                                      manages outbound requests

  Reverse proxy                       Sits in front of backend servers
                                      and manages inbound client requests

  Static load-balancing algorithms    Round Robin, Weighted Round Robin,
                                      IP Hash

  Dynamic load-balancing algorithms   Least Connections, Weighted Least
                                      Connections
  -----------------------------------------------------------------------

*These notes are organized from the two pages of the uploaded
handwritten notes. The algorithm names and categories follow the source;
detailed explanations of each algorithm were not included in the
original notes.*
