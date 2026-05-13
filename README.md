# 🔒 Azure Zero Trust Perimeter Lab

> A hardened Ubuntu instance with **zero public exposure** — managed entirely out-of-band via Azure Serial Console.

---

## ⚡ Attack Surface: Zero

| Vector | Status | Detail |
|--------|--------|--------|
| Public IP | ❌ None | VM is invisible to the internet |
| SSH (Port 22) | ❌ Blocked | No inbound rules |
| RDP (Port 3389) | ❌ Blocked | No inbound rules |
| VNet Scope | ✅ Private | Isolated subnet only |
| Management | ✅ Serial Console | Out-of-band, no network path needed |

---

## 🏗️ Architecture

```
[ Public Internet ]
        |
        ✗  ← No public IP. No NSG inbound rules.
        |
[ Azure VNet — Private Subnet ]
        |
[ Ubuntu VM — 10.0.0.4 ]
        |
[ Azure Serial Console ] ← Only management path
```

---

## 🛡️ Security Design Decisions

**No Public IP**
The VM is provisioned without a public IP address, making it unreachable from the internet at the network layer — before any firewall rules even apply.

**VNet Isolation**
Deployed inside a private subnet with no peering or gateway routes to the public internet. Lateral movement is scoped to the VNet boundary.

**Out-of-Band Management via Serial Console**
All administration is performed through the Azure Serial Console — a hypervisor-level management channel that requires no open ports, no public IP, and no network connectivity to the VM.

---

## 📸 Proof of Concept

### 1. No Public IP Assigned
![Public IP: None](./public-ip-none.png)
*Azure portal confirming 0 public IP addresses on the network interface.*

### 2. Private Address Only (Serial Console)
![Serial Console — ip addr output](./serial-console-proof.png)
*`ip addr` output showing `10.0.0.4/24` with no public mapping.*

---

## 📦 Deploy It Yourself

The [`template.json`](./template.json) ARM template reproduces this exact configuration.

```bash
az deployment group create \
  --resource-group <your-rg> \
  --template-file template.json
```

---

## 🔗 References

- [Azure Serial Console docs](https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/serial-console-overview)
- [Zero Trust network architecture — NIST SP 800-207](https://csrc.nist.gov/publications/detail/sp/800-207/final)
- [Azure NSG best practices](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)