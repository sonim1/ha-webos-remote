# Roadmap

Current functionality is described in the [README](../README.md). Future releases use semantic versioning.

## Next priorities

### Security hardening

Follow up on the [v1.0.2 review](../SECURITY.md#v102-security-review). These items are planned and have no assigned release date.

- [ ] Document a working WSS proxy configuration and verify that the upstream port is reachable only by trusted clients.
- [ ] Add configurable network and browser origin restrictions. Test direct LAN access and proxied dashboards.
- [ ] Limit failed authentication attempts and concurrent connections. Verify that legitimate clients can reconnect after standby.
- [ ] Evaluate TV certificate pinning and a recovery flow for certificate changes.
- [ ] Support separate, revocable dashboard tokens and document rotation.
- [ ] Automate secret and dependency checks in CI. Track the [sqlitedict advisory](../SECURITY.md#dependency-advisory) and evaluate removing the dependency while preserving existing JSON pairing keys.

### Remote features and reliability

- Visual dashboard configuration editor and automatic TV discovery.
- Better pairing diagnostics and recovery.
- Reconnection after TV standby or Wi-Fi interruptions; long-running pointer tests.
- TV state and volume level indicators.
- Broader model and application testing for Page Up/Down, scrolling, Gallery+ and text input.
- Simulated webOS integration tests and accessibility improvements.

## Additional features

- Multiple TV profiles and configurable Quick Apps.
- Custom layouts, themes and fullscreen mode.
- Korean/English UI translations and mobile interaction improvements.
- Screenshot regression tests and HACS default catalog submission.

Live input remains experimental until application compatibility is better established.
