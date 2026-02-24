## prod.bd

prod.bd is a **developer tool/service** that provides **secure public HTTP tunnels to expose local servers on the internet**. It’s similar in purpose to tools like `ngrok`: you run a command on your computer and it generates a public URL that forwards to your local development server.


### Features:
- Instant Tunnels: Get a public URL in seconds. **No signup required**.
- Secure: End-to-end encrypted WebSocket connections.
- Deterministic URLs: Same subdomain for the same client and port.
- Fast: Built on Cloudflare Workers and Durable Objects.
- Open Source: MIT licensed. Self-host or use our service.
- Global: Low latency worldwide with Cloudflare's network.


### Typical use case:

Developers often use this kind of service when they want:

- To share a local development website with teammates or clients.
- To test webhooks or bots that require a publicly accessible URL.
- To debug remote services without deploying publicly.




### Install `prod.bd`:

_Open your terminal and run:_
```
curl -fsSL https://prod.bd/install | bash
```



### Expose Port: 

Once the CLI is installed and your local app is running on port `9001`, simply run:

```
## Expose a single port:
prod <expose_port> 
prod 9001

## Expose multiple ports:
prod <expose_port> <expose_port>
prod 9001 8000
```

That makes your localhost service available on the internet with a public URL.



### Ref: 
- [prod.bd](https://prod.bd)
- [github.com | prod.bd](https://github.com/quadtriangle/prod.bd)

