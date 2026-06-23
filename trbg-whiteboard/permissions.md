# Permissions

Unlocked boards can be configured for shared public use. Locked boards remain protected.

Typical behavior:

- Owner/admin can manage the board.
- Unlocked boards can allow public edit, move, and pickup depending on `Config.Permissions`.
- Lock/unlock should remain owner/admin controlled.
- Job, gang, and explicit shared citizen ID rules can be used for restricted boards.

Review `Config.Permissions` before releasing the script on a live server.