# Raspberry Pi k3s cluster

A three-node [k3s](https://k3s.io) Kubernetes cluster running on ARM single-board computers at home.
This repo is the source of truth for it: building the cluster, adding nodes, keeping the OS up to date
and getting `kubectl` access.

## Nodes

| Node | k3s role | Board / OS |
|---|---|---|
| `raspberry-potter` | server (control-plane, also runs workloads) | Raspberry Pi, Raspberry Pi OS bookworm |
| `serverus-snape` | agent | Raspberry Pi, Raspberry Pi OS bookworm |
| `bananasilisk` | agent | Banana Pi M4 Zero, Armbian bookworm |

## Build the cluster from scratch

```bash
cd playbooks
ansible-playbook copy_ssh.yml -k      # install the devcontainer's SSH key (asks for the ansible user's password)
ansible-playbook ping.yml             # check all nodes are reachable
ansible-playbook update.yml           # OS updates (reboots if required)
ansible-playbook configure.yml        # timezone + base packages
ansible-playbook k3s-raspberry.yml    # install k3s
```

`k3s-raspberry.yml` enables the memory cgroup on Raspberry Pi OS (reboots if needed), installs the
k3s server on the `control` node, then joins the other `workers` as agents.
The playbook is idempotent: nodes that already run k3s are skipped.

## Access the cluster

```bash
cd playbooks
ansible-playbook fetch-kubeconfig.yml
kubectl get nodes -o wide
```

The kubeconfig is written to `./kubeconfig` (repo root); the devcontainer's `KUBECONFIG` already points there.

## Operate the cluster

### Add a node

After adding the host in [workers](playbooks/inventories/raspberries.yml), run, including the control node to provide the join token:

   ```bash
   ansible-playbook copy_ssh.yml -k --limit <new-host>
   ansible-playbook configure.yml --limit <new-host>
   ansible-playbook k3s-raspberry.yml --limit raspberry-potter,<new-host>
   ```

### Remove a node

```bash
kubectl drain <host> --ignore-daemonsets --delete-emptydir-data
kubectl delete node <host>
ansible <host> -b -a "/usr/local/bin/k3s-agent-uninstall.sh"
```

On the control node, `k3s-uninstall.sh` removes the server and **destroys the whole cluster**.

### Upgrade k3s

This is done manually. Follow the [k3s upgrade docs](https://docs.k3s.io/upgrades/manual). Don't forget to bump `k3s_version` in the role defaults.

### OS maintenance

```bash
ansible-playbook update.yml        # apt upgrade on all nodes, reboot if required
```
