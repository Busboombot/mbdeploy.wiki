# MB Deploy

> Build micro:bit firmware and flash it to one board or a whole fleet, over USB or across the LAN.

<!-- subsystem: {"org":"Busboombot","title":"MB Deploy","blurb":"Build micro:bit firmware and flash it to one board or a whole fleet, over USB or across the LAN.","order":100} -->

- [Command reference](https://github.com/Busboombot/mbdeploy/wiki/commands) — Every subcommand and flag, the exit-code contract, and the stdout/stderr split.
- [Deploying the daemon](https://github.com/Busboombot/mbdeploy/wiki/deployment) — Installing mbdeploy serve as a systemd service on a node with boards attached — and where the actual machines are documented.
- [The device model](https://github.com/Busboombot/mbdeploy/wiki/device-model) — Two chips and two identities, what the registry stores, and how a target string is resolved.
- [Building and flashing](https://github.com/Busboombot/mbdeploy/wiki/flashing) — What deploy actually runs, how a locked nRF is recovered automatically, and why pyOCD's output is streamed.
- [The fleet daemon](https://github.com/Busboombot/mbdeploy/wiki/fleet-daemon) — serve, its two mDNS services, both wire protocols verbatim, and the exclusivity rules between them.
- [Overview and installation](https://github.com/Busboombot/mbdeploy/wiki/overview) — What mbdeploy solves, what it depends on, and how to install it on macOS and Linux.
- [The remote client](https://github.com/Busboombot/mbdeploy/wiki/remote-client) — --remote on list, connect, and deploy — how a board is found on the LAN, and which flags stop meaning anything.
- [Start here](https://github.com/Busboombot/mbdeploy/wiki/start-here) — What mbdeploy is, where the machines are documented, and what is still missing.
- [Troubleshooting](https://github.com/Busboombot/mbdeploy/wiki/troubleshooting) — The failures that look like bugs and are not, and the ones that are.


---

> 🔒 **Internal:** Machine names, IPs, credentials → [mbdeploy private](http://robot-garage.home/mbdeploy)
