<!-- Generated from docs/cluster/README.md in the java branch. Edit it there, changes here are overwritten. -->
# PocketCloud Cluster

PocketCloud can run on several machines as one cluster. Every machine runs the same `pocketcloud.jar` as a
**node**; one node at a time is the **head** and decides where servers start. Servers (PowerNukkitX, WaterdogPE)
can run on any node and are managed from the console or HTTP API of any node.

A single machine without a cluster keeps working exactly as before: it is one node that is always head.

> **Status:** the cluster is part of PocketCloud V4 (Java, branch `java`). It is new: test it before you move a production network onto several machines, and report problems on [Discord](https://discord.gg/3HbPEpaE3T) or as a GitHub issue.

## Pages

| Page | Contents |
|------|----------|
| [Overview](Cluster-Overview) | Head-node model, what is shared, what each node does |
| [Setup](Cluster-Setup) | Requirements, ports, addresses, creating a cluster step by step |
| [Configuration](Cluster-Configuration) | `node.yml`, `config.yml`, `cluster.yml`, `redis.yml`, `server_settings.yml`, template settings `nodes`/`staticNode` |
| [Templates & replication](Cluster-Templates) | How template files are synchronised, `.pcignore`, conflicts, history, rollback, pause |
| [Scheduling](Cluster-Scheduling) | How the head picks a node, strategies, drain mode, start retries |
| [Failures & recovery](Cluster-Failures) | Node down, head down, network partition, adopting servers after a restart |
| [Security](Cluster-Security) | mTLS, the cluster CA, join tokens, removing nodes, certificates |
| [Commands](Cluster-Commands) | `node ...`, the cluster-related `template ...` subcommands, `server` in a cluster |
| [HTTP API](Cluster-HTTP-API) | Node routes, request forwarding, `X-PocketCloud-Node`, history, schedules, backups |
| [Web panel](Web-Panel) | The browser interface on `/cloud/panel/` |
| [Plugin API](Cluster-Plugin-API) | `INode`, `CloudAPI.nodes()`, `ICloudServer.node()`, `ServerSearchQuery.onNode` |
| [Upgrading](Cluster-Upgrading) | From a single-node setup to a cluster (bridge update!) |
| [Troubleshooting](Cluster-Troubleshooting) | Common log messages and what to do |
| [Known limitations](Cluster-Limitations) | What the cluster does not do (yet) |

## Quick start

```text
# machine 1 (existing PocketCloud, node.yml: name node-1, advertisedAddress 10.0.0.11)
node add node-2 10.0.0.12
node add node-3 10.0.0.13      # after node-2 has joined

# machine 2 and 3 (empty folder with pocketcloud.jar)
java -jar pocketcloud.jar --join <token file written by node add>

# any node
node list
```

Read [Setup](Cluster-Setup) before doing this on real machines: ports, addresses and proxy templates need attention.
