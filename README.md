# Homepage Dashboard for Pi5

Dashboard displaying Pi5 system metrics with graphs and a curated list of hosted services.

## Features

- **Live time-series graphs**: CPU, RAM, temperature and storage usage chart cards (Glances service widget) in the `System` group, plus a compact resources block in the header
- **Live service widgets**: AdGuard Home (query/block stats) and Uptime Kuma (monitor status) render live data on their cards
- **Container status dots**: services in this compose (netdata, glances) show Docker health via the mounted socket
- **Weather + greeting + clock** header widgets
- **Netdata**: Comprehensive real-time monitoring with beautiful interactive charts
- **Glances integration**: Additional system monitoring with historical charts
- **Curated service list**: Services are listed explicitly in `config/services.yaml` (Docker auto-discovery is intentionally disabled)
- **Persistent volumes**: Config survives container restarts
- **Dokploy compatible**: Uses dokploy-network for integration
- **Dark theme** optimized for readability

## Setup with Dokploy UI

1. Create new compose project in Dokploy UI
2. Point to this repository
3. Deploy
4. Access at `http://your-pi-ip:$APP_PORT` (default 3003)

## Port

Set `APP_PORT` in `.env` to serve the homepage dashboard on a different external port (default 3003; container stays on 3000). Glances and Netdata publish no host port and have no public domain: they are only reachable on `dokploy-network` (homepage reads Glances at `http://glances:61208`).

Dokploy automatically:
- Creates dokploy-network
- Creates named volumes for Netdata
- Mounts config directory from repo

## Configuration

- `config/settings.yaml` - Dashboard appearance & layout (group order/columns)
- `config/widgets.yaml` - Header widgets: greeting, clock, weather, resources, Glances graphs
- `config/services.yaml` - The curated list of hosted services (incl. live widgets)
- `config/docker.yaml` - Docker socket server for container status dots

Widget secrets are read from `.env` on the Pi via `HOMEPAGE_VAR_*` (see
`.env.example`): `ADGUARD_USER`/`ADGUARD_PASS` for the AdGuard widget and
`KUMA_SLUG` (a published Uptime Kuma status-page slug) for the Kuma widget.
Leave them blank to disable the respective widget.

## Adding a service

Docker auto-discovery is **intentionally disabled** — services are listed by hand in
`config/services.yaml` so naming, grouping and icons stay under central control (the app
repos carry no `homepage.*` labels). To surface a new service, add an entry under the
right group:

```yaml
- Applications:
    - My App:
        icon: my-app.png          # dashboard-icons name, or an mdi-*/si-* icon
        href: https://my-app.leojan.fr   # omit for a card with no link
        description: What it does
```

Groups and their column counts are defined in `config/settings.yaml`. Icons resolve
against [dashboard-icons](https://github.com/walkxcode/dashboard-icons); `mdi-*` and
`si-*` prefixes also work.

To re-enable auto-discovery later, create `config/docker.yaml` with a `socket:
/var/run/docker.sock` instance and add `homepage.*` labels to each container.

## Services

- **homepage**: Main dashboard (https://dashboard.leojan.fr or http://192.168.178.13:$APP_PORT)
- **netdata**: Real-time performance monitoring (internal only, no public URL or host port)
  - 1000+ metrics tracked
  - Interactive charts with 1-second granularity
  - Zero configuration needed
- **glances**: System metrics collector with API for graphs

## Volumes

- `./config`: Bind mount for homepage config (edit directly in repo)
- `netdata-config`: Netdata configuration
- `netdata-lib`: Netdata database/metrics storage
- `netdata-cache`: Netdata cache

## Editing Config

Config auto-syncs from repo on every deploy:

1. Edit config files in repo locally
2. Commit and push to git
3. Redeploy in Dokploy (or auto-deploys if webhook configured)
4. Init container syncs latest config to volume automatically
5. Homepage restarts with new config

**No manual steps needed** - just push to git and redeploy.

## Notes

- Homepage: https://dashboard.leojan.fr (or `APP_PORT` locally, default 3003)
- Uses dokploy-network for container integration
- Glances provides detailed metrics with 2-second refresh
- Netdata provides 1000+ metrics with 1-second granularity
- Named volumes persist config/data across container/compose removals
- Requires host filesystem read access for system metrics
- Both Glances and Netdata run in privileged mode for full system access

## Netdata Features

Netdata tracks everything on your Pi5:
- **System**: CPU, RAM, swap, processes, interrupts, context switches
- **Disk**: I/O, space, inodes, backlog
- **Network**: bandwidth, packets, errors, drops per interface
- **Sensors**: Temperature, voltage, fan speeds
- **Applications**: Docker containers, system services
- **Custom dashboards**: Create your own views
- **Alarms**: Built-in health monitoring

Access at `http://your-pi-ip:19999` for the full interactive dashboard.

## Adjusting Metrics

Modify `config/widgets.yaml` to change:
- Disk partition: `disk:sda1` (change to your partition)
- Network interface: `network:eth0` (change to your interface)
- Temperature sensor: `sensor:cpu_thermal` (check available sensors via Glances)
