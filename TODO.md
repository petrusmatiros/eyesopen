# TODO

| Status | Task | Notes |
| ------ | ---- | ----- |
| done | Fix server crash on game start (`killVoteCount` of undefined) | `server/role.js` read `roles.<role>.godfather.killVoteCount` (bad refactor in `7d1549b`); now reads `roles.<role>.killVoteCount`. Cloudflare verified not blocking (page 200, socket.io polling 200, WebSocket 101). Requires redeploy. |
| done | Fix server crash when showing role card (`playerIsReady is not defined`) | `server/server.js` `updateRoleCard`/`checkForRoleCard`: declared `playerIsReady` with `let`, and `allReady = true` now updates the outer variable instead of a block-scoped `const`. Requires redeploy. |
| pending | Fix remaining undeclared variables in `server/server.js` (strict-mode crashes) | `newInputValue`, `roomCode` (~1461), `abilityMessage`, `previousVoteTargetPlayer`, `voteTargetPlayer`, `theVoteTarget`, `theVoteTargetPlayer`. Found with `biome lint --only=correctness/noUndeclaredVariables server`. Needs plan. |
