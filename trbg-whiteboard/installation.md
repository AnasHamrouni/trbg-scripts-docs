# Installation

1. Download the resource package from Tebex.
2. Place the resource folder in your server resources folder as `trbg-whiteboard`.
3. Import the database schema:

```sql
SOURCE install/sql/install.sql;
```

4. Add the item from `install/qb-core/items.lua.example` to `qb-core/shared/items.lua`.
5. Copy `install/inventory/qb-inventory/whiteboard.png` to `qb-inventory/html/images/`.
6. Add the resource after dependencies in `server.cfg`:

```cfg
ensure trbg-whiteboard
```

7. Restart the server.
8. Give yourself a test item:

```text
/giveitem <id> whiteboard 1
```

## Item Example

```lua
whiteboard = {
    name = 'whiteboard',
    label = 'Whiteboard',
    weight = 4000,
    type = 'item',
    image = 'whiteboard.png',
    unique = true,
    useable = true,
    shouldClose = true,
    description = 'A placeable collaborative whiteboard.'
},
```