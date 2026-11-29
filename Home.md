<!-- Generated from docs/README.md in the main branch. Edit it there, changes here are overwritten. -->
# PocketCloud documentation

PocketCloud is a cloud system for Minecraft Bedrock networks. It starts, stops and scales
[PowerNukkitX](https://github.com/PowerNukkitX/PowerNukkitX) servers and [WaterdogPE](https://github.com/WaterdogPE/WaterdogPE)
proxies from templates, on one machine or on a cluster of machines.

These pages describe the Java version (branch `main`, version 1.0.0 and up). The pages of the old PHP version are under
**Legacy PHP** in the sidebar.

## Start here

| Page | Contents |
|------|----------|
| [Getting started](Getting-Started) | Requirements, quickstart, the template setup, where files are, enabling the panel |
| [Commands](Commands) | Every console command |
| [Web panel](Web-Panel) | The browser interface: servers, templates, players, statistics, console |
| [HTTP API](HTTP-API) | REST endpoints for your own tools and bots |

## Cluster

Run one network on several machines. Every machine runs the same `pocketcloud.jar`; no database or external service
is needed.

| Page | Contents |
|------|----------|
| [Cluster](Cluster) | Overview of all cluster pages and a quick start |
| [Setup](Cluster-Setup) | Requirements, ports and creating a cluster step by step |
| [Configuration](Cluster-Configuration) | `node.yml`, `config.yml`, `cluster.yml`, `redis.yml`, bStats |
| [Templates & replication](Cluster-Templates) | How template files reach every node, history, rollback |
| [Scheduling](Cluster-Scheduling) | How the head picks a node, drain mode |
| [Failures & recovery](Cluster-Failures) | What happens when a node or the head goes down |
| [Security](Cluster-Security) | mTLS, join tokens, certificates |
| [Plugin API](Cluster-Plugin-API) | Nodes in the plugin API |
| [Upgrading](Cluster-Upgrading) | From one machine to a cluster |
| [Troubleshooting](Cluster-Troubleshooting) | Common log messages and what to do |
| [Known limitations](Cluster-Limitations) | What the cluster does not do yet |

## Help

Questions and support on [Discord](https://discord.gg/3HbPEpaE3T). Bugs and ideas as
[GitHub issues](https://github.com/PocketCloudSystem/PocketCloud/issues).
