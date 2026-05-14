# Hypershift Automation

Ansible automation for the parts of OpenShift fleet management that **actually hurt**: HyperShift hosted control planes on bare metal, day-2 operations that ship without breaking PVCs, multi-cluster import into RHACM without taking down the hosting cluster, and KubeVirt live migration between clusters.

We've made the mistakes already. The playbooks know about them.

The work here is opinionated and validated against real fleets. None of it is a one-click installer. If a "small fix" has ever broken your cluster on a Friday, you'll feel at home.

---

## Projects

### [hypershift-automation](https://github.com/Hypershift-Automation/hypershift-automation)

End-to-end automation for the OpenShift fleet itself.

- **HyperShift deployment**: hosting cluster setup, hosted control planes, NodePools, agent-based bare-metal provisioning. The fiddly parts (NMStateConfig per node, ISO boot, agent approval) are wrapped so you don't have to remember them on a fresh deploy at 2 AM.
- **Day 2 operations**: MachineConfig rollouts with MCP batching (because letting the whole cluster reboot at once is rarely the answer), balance-SLB bonding, logging via Loki, MetalLB pools, OpenShift Virtualization. Brownfield-friendly: re-runs do not destroy what is already configured.
- **Multi-provider Storage CSI**: Ceph (standalone) and Hitachi HSPC, with a provider-pluggable architecture and per-provider validation that actually tries to bind a PVC end-to-end. StorageClass parameters are treated as the immutable booby trap they are.
- **Cross-Cluster Live Migration (CCLM)**: full pipeline. Phase A builds the migration network (NNCP + CUDN + fleet-wide IPAM in a single ConfigMap). Phase B patches HCO and ForkliftController, schema-adaptive across OCP 4.20 / 4.21+ because the API kept moving. Phase C wires the MTV Provider mesh between clusters with a scoped ClusterRole, not cluster-admin. Tiered verification catches the mismatches before the migration does (looking at you, cross-minor ALPN handshake).
- **Standalone OpenShift**: same playbooks, different dispatch mode, for clusters that decided HyperShift isn't for them.

### [acm-import](https://github.com/Hypershift-Automation/acm-import)

Safe import of Multicluster Engine (MCE) clusters into Red Hat Advanced Cluster Management. Specifically, the kind that doesn't brick the hosting cluster.

- **The add-on conflict, prevented**: importing an MCE cluster into RHACM without prep installs three add-ons (`cluster-proxy`, `managed-serviceaccount`, `work-manager`) into the namespace the MCE operator already owns. They fight. The MCE operator loses. The hosting cluster and every hosted cluster on it follow. This playbook fixes the order: redirect the add-ons to a separate namespace, install the klusterlet with a different name, then
  import. With a validation gate that refuses to proceed if the prep isn't done.
- **Hosted cluster auto-discovery**: enables RHACM discovery and an optional auto-import policy so HyperShift hosted clusters show up in RHACM as they come online. You don't have to remember to import each one by hand.
- **RHACM tuning**: optional configuration of MCH feature gates, kubelet settings, console logo, RHACM Observability (Thanos + Grafana). The parts of RHACM that are useful but always seem to involve clicking through five console pages.
- **Parallel-safe**: multiple imports against different MCE clusters can run concurrently from the same bastion. AAP users still want serial Job Templates, because shared RHACM state is shared RHACM state.

---

## How the two fit together

```mermaid
flowchart LR
    subgraph Build [hypershift-automation]
        direction TB
        Host[Hosting cluster<br/>+ HyperShift operator]
        Hosted[Hosted clusters<br/>via NodePool + Agent]
        Host --> Hosted
    end

    subgraph Import [acm-import]
        direction TB
        Prep[Prep add-ons<br/>+ klusterlet name]
        ImportMCE[Import MCE cluster]
        Discover[Auto-discover<br/>hosted clusters]
        Prep --> ImportMCE --> Discover
    end

    RHACM[RHACM hub<br/>multi-cluster<br/>governance + policy]

    Build -->|"fleet ready to import"| Import
    Import -->|"clusters become managed"| RHACM
```

Most operators use both in sequence: build a cluster with `hypershift-automation`, then bring it under RHACM management with `acm-import`. Each repo is independent. You can use one without the other if you really want to.

---

## Audience

If you operate OpenShift on bare metal at scale and need the fleet to behave like infrastructure (reproducible, day-2-able, brownfield-safe), you're in the right place. These playbooks assume operational familiarity with OpenShift, HyperShift, RHACM/MCE, and Ansible. They will not configure themselves.

If you're looking for a turnkey installer, this is not it. There isn't a turnkey for this. If there were, you wouldn't be reading this.

---

## License

Each repository ships its own LICENSE. Read it before redistributing.
