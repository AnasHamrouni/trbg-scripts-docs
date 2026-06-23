# Troubleshooting

## Board item does not restore old pages

Confirm the `whiteboard` item is `unique = true`. Stackable items can lose metadata, which prevents restore after pickup.

## UI changes do not show in game

Rebuild the NUI:

```powershell
cd web
npm install
npm run build
```

Then restart the resource.

## Database errors on first start

Import `install/sql/install.sql` into the same database used by `oxmysql`.

## Players cannot edit unlocked boards

Check `Config.Permissions` and confirm the server was restarted after config changes.

## Need support

Open a ticket in Discord and include:

- resource version,
- server artifact version,
- framework/inventory/target/mysql versions,
- server and client logs,
- reproduction steps,
- screenshots or video if relevant.