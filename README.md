# traefik-local

Local dev routing with [Traefik](https://traefik.io/) + [traefik-lazyload](https://github.com/zix99/traefik-lazyload). Every container gets a `*.localhost` hostname automatically; idle containers are stopped after a delay and started on demand, so you can run many projects without eating RAM.

```
app1.localhost ─┐
app2.localhost ─┼─► traefik ─► traefik-lazyload ─► wakes/stops the target container
app1.story ... ─┘
```

## Requirements

- Docker with compose v2
- DNS resolution for `*.localhost`. On macOS, `/etc/resolver` + dnsmasq or stable `hosts` entries; on Linux `systemd-resolved` with a `*.localhost` wildcard or a small dnsmasq. The hostnames below are what work out of the box on systems that resolve `*.localhost` to `127.0.0.1`.
- curl tests from the host use the Host header: `curl -H 'Host: myapp.localhost' http://127.0.0.1/`

## 1. Create the shared network

The network is `external` to the projects so every project can join it without owning it:

```bash
docker network create webproxy
```

## 2. Start the stack

```bash
docker compose up -d --force-recreate
```

- Traefik dashboard: http://localhost:8080
- Lazyload status host: http://lazyloader.localhost

## 3. Add a project

Point each project's compose file at this network and give its containers labels. See [`template-project/`](template-project/) for a ready-to-copy starting point:

```bash
cp -r template-project /path/to/my-project
```

Key pieces copied into the project:

| What | Why |
|---|---|
| `networks: webproxy (external)` | joins the shared Traefik network |
| `traefik.enable=true` | Traefik only picks up explicitly-enabled containers |
| port label (e.g. `loadbalancer.server.port=3000`) | tells Traefik which container port to route to |
| `lazyloader.hosts=myapp.localhost` | lets lazyload map the hostname so it can wake/stop the container |
| `lazyloader.stopdelay` | idle time before the container is stopped |
| bind-mount source + anonymous `node_modules` volume | edit code live without rebuilds; keep deps inside the image |

### Component breakdown (`docker-compose.yml`)

- **traefik** — auto-discovers containers on `webproxy`, routes `Host(container-name.localhost)` (the *container name*, not the compose service/project, via `defaultRule`).
- **lazyloader** — a low-priority (`-100`) catch-all `HostRegexp(^[a-z0-9_.-]+\.localhost$)` router. The regex intentionally allows dots so nested hostnames like `storybook.app.localhost` work. When the app container is stopped it returns `202`, lazyload sees the `lazyloader.hosts` label, starts the container, then replays the request.

## Notes / gotchas

- **Labels are baked at container creation.** After changing compose labels, you usually need `docker compose up -d --force-recreate <service>` (or `--force-recreate`) — `docker restart` does **not** re-apply labels and thus may keep serving stale routes.
- **Dependency changes (e.g. reinstalling npm packages) need `--renew-anon-volumes`** if the project uses an anonymous `/app/node_modules` volume — plain `--force-recreate` keeps the stale volume, shadowing new deps.
- Port `8080` hosts the dashboard; bind it on `127.0.0.1` if you don't want it exposed.
- The `lazyload` image defaults to amd64; the `platform: linux/amd64` override in the compose keeps it running on Apple Silicon.