# SiteWatcher

From this directory, start SiteWatcher and create the owner account.

```sh
docker compose up -d --wait
docker compose exec web sitewatcher setup
```

Open http://127.0.0.1:18080 to sign in. Set `SITEWATCHER_PORT` to change
the port. The default bind is local. For remote access, follow the
[reverse-proxy instructions](https://github.com/NikKurkov/sitewatcher/blob/main/docs/usage.en.md).

Web and worker share the `sitewatcher-data` volume. Keep it to retain
settings and monitoring history across container upgrades.
