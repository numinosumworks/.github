# How the works fit together

2026-12-29 · Miguel Martens

Tinctura, Nekyia, Rubedo, Sigillum, Rosarium and Vas each work alone (L3). This agreement makes sure that they also work next to each other and with each other, on one server or in one small cluster. It belongs to rule L8 of the [rules for Blood projects](rules.md).

**For agents:** read this before you build something that installs, opens a port, writes a file for another program, talks to a cluster or answers an agent. When your project cannot follow a line, write an ADR with the status Proposed. Do not solve it silently in one project only.

## What each work gives to the others

| From | To | What | How |
|---|---|---|---|
| Tinctura | Rubedo, k3s, Docker | Images | The standard registry interface (OCI). It runs outside the cluster (U7) |
| Sigillum | Nekyia | Certificates and keys | Files in a folder, see [Private keys](#private-keys-between-works) |
| Rosarium | Rubedo, k3s | What should run | The Kubernetes API, with server-side apply |
| Rubedo, k3s | Nekyia | Routes and the addresses of pods | The Kubernetes API and the Gateway API |
| Vas | Rubedo, k3s | The pod network and home addresses | The standard for network plugins (CNI) and Services of the type `LoadBalancer` |
| Vas | Nekyia | A way from the server to every pod | Routes of Linux |

They use open standards only (L6). No work reads the data folder, the socket or the memory of another one, and none needs a certain version of another one.

## Names and places on a server

`NAME` is the name of the work in small letters.

| What | Where |
|---|---|
| Command | `/usr/local/bin/NAME` |
| Data, only for the service | `/var/lib/NAME`, mode `0700` |
| Settings of the owner | `/etc/NAME` |
| Socket | `/run/NAME/NAME.sock`, mode `0660` |
| System service and its user | `NAME.service`, user `NAME` |
| Group for agents | `NAME`. It gives access to the socket and to nothing that is secret |
| Group for private keys | `NAME-keys`, only where it is needed. Only the service is in it, never a person or an agent |

## Ports and addresses

Each work checks before it starts whether its port is free, and names the program that uses it.

| Work | Port or range | Reachable from |
|---|---|---|
| Tinctura | 5000 | This server, or the home network when the owner chooses that |
| Nekyia | 80 and 443 | The home network |
| Rubedo | 6443 | This server, or the home network when the owner chooses that |
| Vas | UDP 51830, for the tunnel | The other machines of the cluster |
| Sigillum, Rosarium | None | |

- **Vas does not use 51820,** the usual port of WireGuard, because the owner may already have a WireGuard of their own.
- **Pods get addresses from `10.42.0.0/16`** and services from `10.43.0.0/16`, as in k3s. The program that makes the cluster decides this, and the others read it from the cluster.
- **With more than one machine,** Tinctura must listen on the home network, because `127.0.0.1` is a different machine for each of them.

## Private keys between works

An agent must never be able to read a private key (S7), also not through a group that it needs for something else.

1. Nekyia has the group `nekyia-keys`. Only the service of Nekyia is in it.
2. The certificates folder and the keys in it are readable for `nekyia-keys`, never for `nekyia`.
3. Sigillum writes in a folder of its own, `/etc/nekyia/certificates/sigillum-NUMBER/`, with `fullchain.pem` and `privkey.pem`. It cannot change certificates that the owner put there.
4. A certificate and its key change in one step, and Nekyia checks that they belong together before it uses them.
5. A test logs in as a user of the group `nekyia` and fails to read a key.

Any other program that gets certificates from Sigillum has a group like this too.

## The same way of talking to agents

An agent that knows one work can use the others.

| What | Agreement |
|---|---|
| Commands that every work has | `status`, `explain`, `doctor`, `report`, `pause` |
| Commands of the owner in every work | `resume`, `limit`, `upgrade`, `rollback`, `backup`, `restore`, `uninstall` |
| `restore` | Puts back a **backup**, everywhere. Taking back one change is `undo` |
| Changes | In two steps: the first call shows what will happen and gives a value, and `--confirm VALUE` does it. `pause` works at once |
| `--json` | One line with `v`, `ok` and the answer. A refusal has `code`, `cause` and `next`, and each step in `next` has `action` and `needs` (`read`, `operate` or `owner`) |
| Exit status | 0 is good, 1 means that `doctor` found faults, 2 means refused |
| MCP | `NAME mcp`, over standard input and output |
| Socket | One line of JSON with `tool`, `args` and `confirm`, and one line back |

These codes mean the same everywhere: `APPROVAL_NEEDED`, `CHANGES_PAUSED`, `CHANGE_LIMIT_REACHED`, `PREVIEW_OUTDATED`, `SERVER_NOT_RUNNING`, `NOT_ALLOWED`, `REPAIR_STOPPED`, `CLUSTER_UNREACHABLE`, `PORT_IN_USE` and `CANNOT_LISTEN`. A work does not make a second code for the same thing.

## In a cluster

| Rule | Why |
|---|---|
| Each work has an account of its own, with only the rights it needs, and signs in with a token | Rubedo cannot check client certificates, because Blood's encryption cannot |
| `connect` finds k3s by itself, and also takes a file: `connect --config FILE`, a normal `kubectl` configuration with an address, an authority and a token | It then works with Rubedo without new code |
| No work makes custom resource types of its own | The first version of Rubedo does not have them. Nekyia uses the ones of the Gateway API |
| A work changes only objects that it made, and signs its fields with its own name (`fieldManager=NAME`) | Two works never keep reversing each other |
| Rosarium never applies `status`, and leaves fields alone that another program owns | Nekyia and Vas write the status of routes and services |
| Labels, annotations and controller names start with `numinosumworks.github.io/` | They do not clash with others |
| Everything from a cluster is untrusted (S5) | Anyone who can change the cluster could otherwise give orders |

**Changing k3s:** each work writes only its own file, `/etc/rancher/k3s/config.yaml.d/NAME.yaml`, adds to lists with `+` (such as `disable+`), and removes that file again when it is uninstalled (U6). When k3s cannot read something from that file, a work may have a second file with its own name in `/etc/rancher/k3s/`, such as the registries of Tinctura, and removes it in the same way. It never edits a file of the owner or of another work.

**Changing the firewall:** each work has one table with its own name, and never touches another one.

## Order

- **Starting:** no work waits for another one. When something is not there yet, it tries again and says so in `status`.
- **Installing everything:** Tinctura, the cluster, Vas (with more than one machine), Nekyia, Sigillum, Rosarium.
- **Turning Vas on** gives every pod a new address. Lift the emergency stop of Nekyia first, because it does not learn new addresses during a stop.

## Tests

Each pair is tested by the work that receives something, with the real other program, not with a copy of it.

| Test | In |
|---|---|
| A certificate from Sigillum is used by Nekyia without a restart, and an agent cannot read the key | Sigillum and Nekyia |
| k3s pulls an image through Tinctura without internet | Tinctura |
| Rosarium applies a route, and Nekyia serves it. Rosarium does not undo the status that Nekyia writes | Rosarium |
| Nekyia reaches a pod on another machine | Vas |
| Rosarium, Tinctura and Nekyia work with Rubedo | Rubedo |

**One test of everything together** follows when all first versions are there. On one clean machine with k3s, all works are installed. A merge then installs an app with a secret, its image comes from Tinctura, and a phone opens it under its own name with a certificate from Sigillum. Each work is then restarted, paused, upgraded and removed, while the others keep working.
