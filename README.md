# Container Escape Arsenal

> **Professional CTF Container Escape Toolkit**
> Complete attack chain: User → Container Root → Host User → Host Root

```
╔══════════════════════════════════════════════════════════╗
║   CONTAINER ESCAPE ARSENAL  v1.0.0                      ║
║   CTF Container Escape Professional Toolkit             ║
║   User -> Container Root -> Host User -> Host Root      ║
╚══════════════════════════════════════════════════════════╝
```

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Language](https://img.shields.io/badge/Language-Bash-green.svg)]()
[![CTF](https://img.shields.io/badge/Type-CTF%20Toolkit-blue.svg)]()
[![Version](https://img.shields.io/badge/version-1.0.0-brightgreen.svg)]()

> ⚠️ **FOR CTF AND AUTHORIZED PENETRATION TESTING ONLY**

---

## 📋 Attack Chain

```
[User / www-data]
      │
      ▼
Phase 1: User → Container Root
  ├─ SUID binaries (GTFOBins)
  ├─ Sudo misconfigurations
  ├─ Writable /etc/passwd
  └─ Kernel exploits (Dirty Pipe, Dirty Cow)
      │
      ▼
Phase 2: Container Escape → Host
  ├─ Privileged container + device mount
  ├─ Docker socket exploitation
  ├─ cgroup release_agent (CVE-2022-0492)
  ├─ CAP_SYS_PTRACE process injection
  └─ runc CVEs (2025-31133, 52565, 52881)
      │
      ▼
Phase 3: Host User → Host Root
  ├─ Sudo NOPASSWD
  ├─ Docker group membership
  ├─ Writable cron jobs
  ├─ NFS no_root_squash
  └─ SUID on host
      │
      ▼
   🎯 HOST ROOT
```

---

## 📁 Project Structure

```
container-escape-arsenal/
├── scripts/
│   ├── ctf_escape_pro.sh        # Main toolkit (all phases)
│   ├── suid_exploit.sh          # SUID binary scanner + GTFOBins hints
│   ├── privileged_escape.sh     # Privileged container escape + host mount
│   ├── docker_socket_escape.sh  # Docker socket exploitation
│   └── cgroup_escape.sh         # CVE-2022-0492 cgroup release_agent
└── docs/
    └── references.md            # Technique references
```

---

## 🚀 Quick Start

```bash
git clone https://github.com/vulnquest58/container-escape-arsenal.git
cd container-escape-arsenal
chmod +x scripts/*.sh

# Full automated scan
./scripts/ctf_escape_pro.sh

# Individual scripts
./scripts/suid_exploit.sh
./scripts/privileged_escape.sh
./scripts/docker_socket_escape.sh
./scripts/cgroup_escape.sh
```

---

## ⚡ Quick Reference

| Technique | Condition | Script |
|-----------|-----------|--------|
| Privileged escape | `-w /dev` | `privileged_escape.sh` |
| Docker socket | `-S /var/run/docker.sock` | `docker_socket_escape.sh` |
| cgroup escape | `CAP_SYS_ADMIN` | `cgroup_escape.sh` |
| SUID exploitation | Any SUID binary | `suid_exploit.sh` |
| Full chain | Auto-detect | `ctf_escape_pro.sh` |

---

## 🔗 References

- [GTFOBins](https://gtfobins.github.io/) — SUID/sudo binary exploitation
- [HackTricks Container Escape](https://book.hacktricks.xyz/linux-hardening/privilege-escalation/docker-security)
- [CVE-2022-0492](https://nvd.nist.gov/vuln/detail/CVE-2022-0492) — cgroup escape
- [Technical Write-up](https://vulnquest58.github.io/posts/container-escape-arsenal/)

---

## 👤 Author

**VulnQuest** · [vulnquest58.github.io](https://vulnquest58.github.io)
