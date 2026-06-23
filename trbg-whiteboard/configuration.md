# Configuration

Main configuration lives in `config.lua`.

Important areas:

- `Config.Item`: inventory item name.
- `Config.Models`: supported board props and surface calibration.
- `Config.Render`: in-world rendering distance and refresh behavior.
- `Config.Editor`: page limits, payload limits, object limits, and rate limits.
- `Config.Permissions`: edit, move, pickup, lock, unlock behavior.
- `Config.DB`: database flush interval.

After changing frontend source in `web/src`, rebuild the NUI before testing or packaging:

```powershell
cd web
npm install
npm run build
```