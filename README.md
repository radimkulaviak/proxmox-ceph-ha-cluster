# Proxmox 3-Node HA Cluster & Ceph: Failure Test Report

**Language versions:** [Česky](README_CZ.md) | [Deutsch](README_DE.md)

**Environment:** home lab, 20-21 August 2026. 3x Proxmox VE nodes (pve1, pve2, pve3), Ceph storage, workload: nginx + PHP-FPM web VM and a 3-node MariaDB Galera cluster. Old hardware (Xeon E5410, SAS/SATA HDD).

**Author:** Radim Kulaviak (isol.cz)

## Topology
| Node | IP | Ceph OSD | VMs |
|---|---|---|---|
| pve1 | 192.168.0.200 | osd.0 (137 GiB) | VM 100, web1 (101), db1 (102) |
| pve2 | 192.168.0.201 | osd.1, osd.2 (314 GiB) | db2 (103) |
| pve3 | 192.168.0.202 | osd.3 (233 GiB) | db3 (104) |

- **Storage:** Ceph pool `vm-pool`, replication size 3, 683 GiB raw capacity. With one copy per node on 3 nodes, usable capacity is limited by the smallest node: about 137 GiB at most, less in practice because Ceph needs free reserve.
- **HA:** VMs 100, 101, 102 are managed by the Proxmox HA manager. db2 and db3 (103, 104) are not; their availability relies on Galera replication only.

## Results at a glance
| Test | Scenario | Result |
|---|---|---|
| A | `systemctl stop mariadb` on db2 | Galera 3 → 2 nodes, service kept running, back to 3 synced via IST within seconds |
| B | db2 VM network link set down (`link_down=1`) | Ceph and Proxmox HA unaffected, Galera 3 → 2, recovered via IST |
| C | planned reboot of pve3 (CRM master) | new CRM master elected within seconds, physical boot ~4.5 min, Ceph `HEALTH_WARN` without data loss |
| D | pve2 network cable pulled for ~10-15 min | no HA-managed VM on that node (db2 was cut off with it), MON quorum 2/3 kept, `HEALTH_OK` within minutes after reconnect |
| E | pve1 shut down for >20 min, then pve3 shut down by mistake during recovery | HA-managed VMs restarted on other nodes, no data loss, full `HEALTH_OK` about 48 min after the start |

## Test A: application failure (MariaDB stop)
- **Scenario:** `systemctl stop mariadb` on `db2`, the other two nodes continue.
- **Result:** `wsrep_cluster_size` 3 → 2, remaining nodes `Synced`. A web test page showed db2 failing and db1/db3 answering. Proxmox HA was not involved.
- **Recovery:** `systemctl start mariadb` triggered an incremental state transfer (IST), back to 3 synced nodes within seconds.

## Test B: VM network isolation
- **Scenario:** `qm set 103 --net0 virtio,bridge=vmbr0,link_down=1` on pve2 (equivalent to unplugging the VM's cable, the host and Ceph network stay untouched).
- **Result:** `ceph -s` unchanged, VM 103 stayed `running`, Galera dropped to 2 nodes. The layers are independent: this is an application-level problem only.
- **Recovery:** `link_down=0`, Galera IST, back to 3/3.
- **Side incident:** I forgot to restore `link_down=0`, which later caused `WSREP: failed to open gcomm backend connection` when starting MariaDB. A full `qm stop` / `qm start` fixed it.

## Test C: planned reboot of one node (pve3, CRM master)
- **Result:** the CRM master moved automatically within seconds. Ceph showed `HEALTH_WARN` (degraded redundancy). The outage was shorter than the 10-minute `mon_osd_down_out_interval`, so the OSD was not marked `out`. HA-managed VM 100 was not on that node and was not affected. db3 (104) runs on pve3 and was down with it; I did not record the Galera state in this test.
- **Takeaway:** recovery time here is limited by the physical boot of old hardware (~4.5 min), not by the Proxmox/Ceph mechanism.

## Test D: unplanned node outage (pve2, cable)
- **Result:** no HA-managed VM ran on pve2, so no failover was needed. db2 (103) was cut off together with the node; I did not record the Galera state in this test. Ceph degraded but MON quorum 2/3 held. After reconnecting, `HEALTH_OK` returned automatically within a few minutes.

## Test E: node outage with HA-managed VMs plus a second failure
- **Scenario:** `shutdown -h now` on pve1 (VM 100, web1, db1, all HA-managed), outage over 20 minutes. During the return of pve1 I shut down pve3 by mistake, which caused a second fencing event.
- **Timeline** (approximate, from my notes; the lab is now powered off, so I could not verify the times in logs):

| Time after shutdown | Event |
|---|---|
| ~1 min | MON quorum 2/3, osd.0 down, HA failover: vm:100 → pve2, vm:101 → pve3, vm:102 → pve2 |
| ~10 min | Ceph marks OSDs `out`, redundancy degraded by 33 % |
| ~36 min | pve1 powered on |
| ~36-48 min | pve3 shut down by mistake while the cluster was recovering, vm:101 recovered to pve1, pve3 back online (exact order and times not recorded reliably) |
| ~48 min | `HEALTH_OK`, 33 PGs `active+clean`, HA stable |

- **Result:** both outages survived without data loss and without manual action on the HA/Ceph layer. db1 rejoined Galera automatically (`wsrep_cluster_size` back to 3).
- **Takeaway 1:** *healthy Ceph and quorum do not make a VM highly available by themselves.* VM 104 (db3) was not in the HA manager, stayed `stopped` after pve3 recovered and needed a manual `qm start 104`. A VM that should move to another node needs `ha-manager add vm:<ID> --state started`. A VM that should only start again with its own node needs `qm set <ID> --onboot 1`.
- **Takeaway 2:** *check where HA left your database replicas.* The failover started db1 on pve2 next to db2. During the outage this helps, because Galera can have three members again. The risk comes after pve1 returns: without placement rules db1 stays on pve2, and the failure of that single host would then take two of three Galera nodes and the quorum. This came up only when reviewing the results.

## Lessons for production designs
1. Decide for **every** critical VM whether it belongs in the HA manager or only needs `onboot`. Do not leave any with neither.
2. Keep Galera nodes on separate hosts. After a failover move the VM back (`qm migrate <ID> <node> --online`), keep the VMs out of HA with `onboot` on their own node, or use HA rules that keep them apart (negative resource affinity, Proxmox VE 9 and later).
3. Give every node the same Ceph capacity. Here it was about 20 % / 46 % / 34 % (pve1 / pve2 / pve3), and with replication 3 the space above the smallest node cannot be used by this pool.
4. With replication 3 on 3 nodes, Ceph has nowhere to rebuild the third copy after a node outage. It stays degraded until the node returns. A fourth node solves this.
5. Recovery time on this old hardware is dominated by boot time (~4.5 min). I expect it to be much lower on modern hardware, but I have not measured that.
6. Test cascading failures (a second node failing during recovery), not only single outages.
7. Check that application services inside VMs are enabled at boot (`systemctl is-enabled`).

## Not tested yet
- A real physical disk failure (pulling a disk, not only stopping the OSD service)
- A node failure under simultaneous load
- A complete Ceph rebalance cycle (after a node outage it needs at least a fourth node)

## Commands used to check state
```bash
ceph -s
pvecm status
ha-manager status
mysql -e "SHOW STATUS LIKE 'wsrep_cluster_size';"
```

## Conceptual parallels to AWS (study notes for SAA-C03)
Analogies only, the services are not equivalent.

| Proxmox / Ceph | Similar AWS idea |
|---|---|
| Ceph MON quorum (tolerates 1 of 3 failures) | Multi-AZ failover (e.g. RDS) |
| Ceph OSD replication and rebalancing | Replicated storage across AZs |
| Proxmox HA manager (CRM/LRM) | Auto Scaling group with health checks |
| `mon_osd_down_out_interval` (10 min) | Health check grace period |

*Scope: lab results on old hardware, no performance benchmarks. Times are approximate.*
