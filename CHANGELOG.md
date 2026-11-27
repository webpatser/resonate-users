# Changelog

All notable changes to `webpatser/resonate-users` are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.3.1] - 2026-11-27

### Changed

- String-literal `strval` callables in `UserRegistry` are first-class callables (`strval(...)`).
- `#[\Override]` on `UserChannelPlugin` and `UsersServiceProvider` methods that implement an interface or override a parent method.

## [1.3.0] - 2026-11-22

### Changed

- **Breaking:** PHP 8.6 or newer is required (`"php": "^8.6"`). PHP 8.5 is no longer supported, and CI runs on 8.6 only, with assertions on.
- Requires `webpatser/resonate` `^1.4` and `webpatser/fledge-fiber` `^13.43.0.3`.
- The event loop is `Fledge\Loop` (`webpatser/fledge-loop`) instead of `Revolt\EventLoop`. The package's own code does not call it; the test suite does and requires `webpatser/fledge-loop` as a development dependency. Plugin hosts that call `Revolt\EventLoop` must switch to `Fledge\Loop`.
- Language pass over `src/` for PHP 8.6: nothing was a clear, provably equivalent win, so public API and behaviour are unchanged.
- Development dependencies: `pestphp/pest` moves to `^5.0` (PHPUnit 13), since Pest 4 cannot be installed on PHP 8.6, and `orchestra/testbench` to `^11.0`.

## [1.2.0] - 2026-11-18

### Changed

- Requires `webpatser/resonate` `^1.2`.
- Always joins the user channel through `PluginContext::joinUserChannel()`; the `pusher:subscribe` fallback for older cores is gone.

### Changed (performance)

- Closing a connection no longer asks the cluster whether the user is still online while the user has another device open on this node; the cluster-wide check runs only when the user's last local device closes.
- The heartbeat rewrites each user's device set with one script call instead of several commands, in chunks of 500 users; a failed rewrite no longer skips the remaining users.

### Fixed

- A sign-in whose connection closed while it was still being registered no longer joins the user channel or leaves its socket in the device set.
- After a Redis restart, failover or script flush, the heartbeat re-reads a user's sockets before it resends the rewrite, so a device that signed in meanwhile is not dropped from the set.

### Note

- Core 1.2 refuses client subscribes to user channels itself, so the client sees core's refusal message instead of this plugin's; the error code stays `4009`.

## [1.1.0] - 2026-10-25

### Added

- Node liveness. Every running `UserChannelPlugin` writes `{prefix}-nodes:{appId}:{nodeId}` at boot and refreshes it on every heartbeat with the configured `ttl`, whether or not anyone is signed in. The key sits outside the `{prefix}:{appId}:*` user sweep, so `snapshot()` never reads it as a user.
- `UserRegistry::hasLiveNode()` and `UserRegistry::liveNodes()`, so a reader can tell an empty index (nobody is connected) from a silent one (no socket server is reporting). A Redis failure throws; it is never answered as "no live node".

### Upgrading

Restart the websocket server (`php artisan resonate:start`, or `resonate:reload`) so the plugin starts writing its node key. No config change. Until every node runs 1.1.0, `hasLiveNode()` only sees the upgraded ones.

## [1.0.0] - 2026-10-24

Stable release. Requires `webpatser/resonate` `^1.0`. No API changes; see [UPGRADE.md](UPGRADE.md).

### Changed

- Require `webpatser/resonate` `^1.0` (was `^0.7`)

## [0.7.1] - 2026-10-22

### Changed

- Raise the `webpatser/fledge-fiber` floor to `^13.38`.

## [0.7.0] - 2026-09-23

### Changed

- Versioning now tracks `webpatser/resonate`'s minor version: `0.7.x` targets resonate 0.7.
- Require `webpatser/resonate` `^0.7` (was `^0.6.2|^0.7`), dropping support for resonate 0.6 and earlier.

## [0.1.1] - 2026-09-23

### Changed

- Support `webpatser/resonate` v0.7.

## [0.1.0] - 2026-09-14

First release.

### Added

- `UserChannelPlugin`: handles the Pusher protocol's `pusher:signin`, so a connection carries a user identity whether or not it ever joins a presence channel. The signature is the one `pusher/pusher-php-server`'s `authenticateUser()` produces and Laravel's `/broadcasting/user-auth` route already serves, so an application signs its users in with machinery it already has.
- A signed-in connection joins `#server-to-user-{id}`, the channel `sendToUser()` triggers on. Delivery needs nothing new: an ordinary broadcast to that name already reaches every device on every node through the existing event dispatcher.
- `UserRegistry`: a synchronous reader for the host application. `isOnline()`, `sockets()`, `deviceCount()`, `channelFor()`, and a pipelined `snapshot()` of every connected user of an application.
- `UserDeviceIndex` and `UserKeys`: the per-node Redis index behind the reader, self-healing by TTL and rebuilt from live connections on every heartbeat.
- `UserSignedIn`, `UserSignInRejected` and `UserWentOffline` events.

### Security

- A direct `pusher:subscribe` to a user channel is refused. Those channels carry no `private-` or `presence-` prefix, so core subscribes anyone who asks; membership is granted by signin and nothing else. Without the guard one client could read another's direct messages.
- The key half of `auth` is compared against the connection's own application, so a token minted for one tenant cannot be presented on another tenant's socket.
- A second signin on an identified connection is refused rather than allowed to switch a live socket's identity.
- User ids are percent-encoded before they form a Redis key, so a colon cannot split a key into the wrong segments and a glob metacharacter cannot widen a `SCAN` sweep onto another user.

### Fixed

- `POST /apps/{id}/users/{userId}/terminate_connections` reaches signed-in users who never joined a presence channel, on this node and across the cluster. Both paths match on the `user_id` recorded against a channel connection, and the user channel subscription carries it. No change to the server was needed.

[Unreleased]: https://github.com/webpatser/resonate-users/compare/v1.3.1...HEAD
[1.1.0]: https://github.com/webpatser/resonate-users/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/webpatser/resonate-users/compare/v0.7.1...v1.0.0
[0.7.1]: https://github.com/webpatser/resonate-users/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/webpatser/resonate-users/compare/v0.1.1...v0.7.0
[0.1.1]: https://github.com/webpatser/resonate-users/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/webpatser/resonate-users/releases/tag/v0.1.0
