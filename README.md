# Homepage Dashboard for Pi5

Dashboard displaying Pi5 system metrics and a curated list of hosted services.

## Features

- **System metrics**: compact resources block in the header
- **Live service widgets**: AdGuard Home (query/block stats) and Uptime Kuma (monitor status) render live data on their cards
- **Weather + greeting + clock** header widgets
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

Set `APP_PORT` in `.env` to serve the homepage dashboard on a different external port (default 3003; container stays on 3000).

Dokploy automatically:
- Creates dokploy-network
- Creates the `homepage-config` named volume
- Mounts config directory from repo

## Configuration

- `config/settings.yaml` - Dashboard appearance & layout (group order/columns)
- `config/widgets.yaml` - Header widgets: greeting, clock, weather, resources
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

## Volumes

- `./config`: Bind mount for homepage config (edit directly in repo)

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
- Named volumes persist config/data across container/compose removals
- Requires host filesystem read access for system metrics
