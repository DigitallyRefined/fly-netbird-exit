# NetBird Fly.io exit node

Run a VPN with global exit nodes with fly.io, NetBird and GitHub!

A fork of [patte/fly-tailscale-exit](https://github.com/patte/fly-tailscale-exit) for [NetBird](https://netbird.io/).

```bash
docker run --rm -it -v .fly:/.fly -v .:/app -w /app flyio/flyctl launch
docker run --rm -it -v .fly:/.fly -v .:/app -w /app flyio/flyctl scale count 1
docker run --rm -it -v .fly:/.fly -v .:/app -w /app flyio/flyctl ips allocate-v6
docker run --rm -it -v .fly:/.fly -v .:/app -w /app flyio/flyctl secrets set NB_MANAGEMENT_URL="https://netbird.example.com" NB_SETUP_KEY="..."
docker run --rm -it -v .fly:/.fly -v .:/app -w /app flyio/flyctl deploy
docker run --rm -it -v .fly:/.fly -v .:/app -w /app flyio/flyctl logs
```

Then in your NetBird dashboard set the Fly peer to be an exit node that other users can access.
