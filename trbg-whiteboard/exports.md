# Exports

Server exports:

```lua
exports['trbg-whiteboard']:GetBoard(id)
exports['trbg-whiteboard']:GetBoardCount()
exports['trbg-whiteboard']:GiveBoard(src, info)
```

Example:

```lua
exports['trbg-whiteboard']:GiveBoard(src, {
    title = 'Operations Board'
})
```