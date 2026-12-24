# TODO

| Status | Task | Notes |
| ------ | ---- | ----- |
| done | Fix server crash on game start (`killVoteCount` of undefined) | `server/role.js` read `roles.<role>.godfather.killVoteCount` (bad refactor in `7d1549b`); now reads `roles.<role>.killVoteCount`. Cloudflare verified not blocking (page 200, socket.io polling 200, WebSocket 101). Requires redeploy. |
