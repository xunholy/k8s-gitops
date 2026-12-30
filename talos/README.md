# Talos

Three control plane nodes, no workers. All three run the same machine config.

| Node | Address |
| --- | --- |
| talos-eha-ot0 | 192.168.50.101 |
| talos-3bi-qc3 | 192.168.50.102 |
| talos-5ve-trz | 192.168.50.103 |
| Kubernetes API (shared) | 192.168.50.200 |

- `generated/controlplane.enc.age.yaml`: the full machine config, including every CA and key.
- `generated/talosconfig.enc.age.yaml`: the client login. It lasts one year.
- `patches/`: parts of the config kept readable. Change the encrypted file as well.
- `integrations/`: manifests Talos downloads from the `main` branch at bootstrap.

## The key that opens everything

All of the above is encrypted with one age key, kept in `~/.config/sops/age/keys.txt`.
Without it, recover it from git with access to the `raspbernetes` Google Cloud project:

```bash
export GOOGLE_APPLICATION_CREDENTIALS=~/keys/raspbernetes-d72f2d61e4ac.json
mkdir -p ~/.config/sops/age
sops -d kubernetes/clusters/cluster-00/secrets/sops-age.encrypted.yaml \
  | yq '.data["age.agekey"]' | base64 -d > ~/.config/sops/age/keys.txt
chmod 600 ~/.config/sops/age/keys.txt
```

## Renew the client login

This works even after the old login has expired, because it is issued from the CA in git:

```bash
task talos:renew     # writes a new talosconfig.enc.age.yaml; commit it
task talos:config    # replaces ~/.talos/config
talosctl -n 192.168.50.101 kubeconfig --force   # the admin kubeconfig also lasts a year
```

The CAs are valid until October 2035. To replace them sooner, for example after a leak,
run `talosctl rotate-ca` as a dry run first (the default). Afterwards the new CAs must be
copied into `controlplane.enc.age.yaml`, or git can no longer rebuild the cluster.

## Change the machine config

Patch one node at a time, check it, then record the same change in git. Use `sops set`
or `sops edit` for the encrypted file: keys containing `ca`, `key`, `token` or `secret`
are encrypted, and a plain text edit breaks it.

A new node, or a new node address, must be added to `providerIpPrefixes` in
`kubernetes/apps/base/kube-system/kubelet-csr-approver/app/values.yaml` and to
`integrations/cert-approver/cert-approver.yaml` first. Otherwise its kubelet gets no
certificate, and logs and exec to that node fail.

## Rebuild the cluster

`main` must be pushed and public, because Talos downloads the CNI from it. The nodes need
the addresses in the table; they come from DHCP reservations on the router.

1. Boot each node from the Talos ISO (see below) and apply the config:

   ```bash
   task talos:config
   sops -d talos/generated/controlplane.enc.age.yaml > /dev/shm/controlplane.yaml
   for ip in 192.168.50.101 192.168.50.102 192.168.50.103; do
     talosctl apply-config --insecure --nodes "$ip" --file /dev/shm/controlplane.yaml
   done
   rm /dev/shm/controlplane.yaml
   ```

2. Start etcd on one node only. Restore the latest snapshot if there is one. The last three
   daily snapshots are on the NAS in `/mnt/tank/k8s/nfs`:

   ```bash
   age -d -i ~/.config/sops/age/keys.txt etcd-<date>.db.gz.age | gunzip > etcd.db
   talosctl -n 192.168.50.101 bootstrap --recover-from=./etcd.db   # from a snapshot
   talosctl -n 192.168.50.101 bootstrap                            # or empty
   talosctl -n 192.168.50.101 kubeconfig --force
   ```

3. For an empty cluster, install Flux. It then installs everything else:

   ```bash
   task fluxcd:bootstrap
   ```

   Flux starts without its Ceph volume and gets it once Ceph is running.

An etcd snapshot holds Kubernetes objects, not application data. If the Ceph disks were
lost, application data comes back from the VolSync backups on the NAS.

## Upgrade Talos and Kubernetes

Download the latest Talos binary by substituting the version in the download URL:

```bash
curl -L https://github.com/siderolabs/talos/releases/download/v1.15.0/talosctl-linux-amd64 -o talosctl
sudo mv talosctl /usr/local/bin/talosctl
sudo chmod +x /usr/local/bin/talosctl
```

Verify the local client is updated:

```bash
talosctl version
```

Upgrade one node at a time, non-leader etcd members first (`talosctl etcd status`
shows the leader), always passing the installer image explicitly (the image in
the live machine config is not bumped by `talosctl upgrade`). The schematic adds
the `iscsi-tools` extension. Take an etcd snapshot first
(`talosctl -n <node-ip> etcd snapshot db.snapshot`; it holds Secrets in plaintext).

For each node:

```bash
# 1. Gate: Ceph must be 81 active+clean and every workload Ready.
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph pg stat

# 2. Drain first. Allow for workloads with long graceful stops.
kubectl cordon <node>
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data --timeout=25m

# 3. Upgrade through another node's endpoint; talosctl uncordons when Ready.
talosctl -e <other-node-ip> -n <node-ip> upgrade \
  --image factory.talos.dev/installer/b629e405f5a20ec93f34868f86e6ab24ded1930f5853d0e130fda300b9283a14:v1.15.0

# 4. Wait for Ceph to return to 81 active+clean, the host noout flag to clear
#    and every workload to be Ready before the next node.
```

The drain also re-stages every RBD volume on the node, which is how CSI cephx
key rotations reach volumes that are already mounted.

Then upgrade Kubernetes (dry-run first; it re-applies the CNI and
`extraManifests`, so they must match what Flux runs). Go one minor version at a time,
and keep `--manifests-no-prune`: without it the Cilium TLS Secrets, which are not in
the bootstrap manifests, would be pruned:

```bash
talosctl -n <node-ip> upgrade-k8s --to 1.38.0 --manifests-no-prune --dry-run
```

## Protectli AMD64 devices

To boot Talos onto a Protectli device, follow these steps:

Flash Ubuntu onto a flash drive.
Install Ubuntu onto the device and complete the setup.
Run the following commands:

```bash
wget https://factory.talos.dev/image/b629e405f5a20ec93f34868f86e6ab24ded1930f5853d0e130fda300b9283a14/v1.15.0/metal-amd64.iso
dd if=metal-amd64.iso of=/dev/sda && sync
```

**Note:** *You might need to run the commands with sudo. Also, validate the block device using `lsblk` and `df -a` to ensure you're writing to the appropriate drive.*

Restart the device with sudo restart.
Enjoy running Talos!
