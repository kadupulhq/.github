<p align="center">
  <img src="https://raw.githubusercontent.com/kadupulhq/.github/main/profile/assets/kadupul-icon.png" alt="Kadupul flower with a gold metric trace" width="160">
</p>

<h1 align="center">Kadupul</h1>

<p align="center"><strong>Network monitoring and time-series graphing.</strong></p>

<p align="center">
  <a href="https://kadupulhq.github.io/website/">Documentation</a> ·
  <a href="https://kadupulhq.github.io/website/concepts/architecture/">Architecture</a> ·
  <a href="https://github.com/kadupulhq/kadupul/discussions">Discussions</a>
</p>

Kadupul polls network devices and servers over SNMP or with scripts.
It stores measurements in round-robin databases and uses RRDtool to graph
changes over time.

**[Pre-alpha](https://kadupulhq.github.io/website/project/status/)**. There is no
supported production release yet. To try Kadupul in an isolated environment,
[install it](https://kadupulhq.github.io/website/start/install/),
[add a device](https://kadupulhq.github.io/website/start/first-device/), then
[read your first graph](https://kadupulhq.github.io/website/start/first-graph/).

## Repositories

| Repository | What it is |
|---|---|
| [kadupul](https://github.com/kadupulhq/kadupul) | Network monitoring application |
| [website](https://github.com/kadupulhq/website) | Source for the documentation site |
| [rondi](https://github.com/kadupulhq/rondi) | Rust RRD storage engine aiming for RRDtool and `rrdcached` compatibility (pre-alpha) |
| [terraform](https://github.com/kadupulhq/terraform) | Repository settings, labels and branch rules |
| [template](https://github.com/kadupulhq/template) | Starting point for new repositories in the organization |

Report a vulnerability privately through
[Security Advisories](https://github.com/kadupulhq/kadupul/security/advisories/new),
and read [the security policy](https://github.com/kadupulhq/.github/blob/main/.github/SECURITY.md)
before submitting a report.
