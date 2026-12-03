# Home

# 🏡 Homelab Central Hub

Welcome to the Homelab Dashboard. This portal serves as the central index for all infrastructure, services, and systems running in the lab. Use the quick links below to navigate to specific consoles or documentation.

---

## 🚦 System Health Overview

A quick glance at the status of critical services. *Update these dynamically or manually based on your current setup.*

| Service | Status | Uptime | Last Check | Access |
| :--- | :--- | :--- | :--- | :--- |
| 🌐 Networking (Router/VPN) | ✅ Active | 99.9% | Just Now | [Router Console Link](http://router.local) |
| 💾 NAS Storage (Samba/ZFS) | ✅ Healthy | 100% | [Last Sync Time] | [NAS UI Link](http://nas.local) |
| ⚙️ VM Host (Proxmox/ESXi) | ✅ Online | 99.5% | Just Now | [VM Dashboard Link](http://pve.local) |
| 🐳 Docker/Container Engine | ✅ Running | - | Just Now | [Docker Host Link](http://docker.local) |
| 📊 Monitoring (Grafana/Prometheus) | 🟡 Warning | - | [Last Data Point] | [Grafana Dashboard Link](http://grafana.local) |

---

## 🚀 Quick Access Console Links

These are direct links to the most frequently used operational consoles.

### 🖥️ Virtual Machines & Compute
*   [Proxmox Dashboard]({{site.link}/vm_dashboard}) - Manage VMs and Containers
*   [Jellyfin Media Server]({{site.link}/media_server}) - Access media streams
*   [Pi-Hole/Ad-Blocker]({{site.link}/dns_service}) - Check DNS logs and block lists

### 💾 Storage & Backups
*   [ZFS Pool Status]({{site.link}/storage_status}) - Check disk health and RAID status
*   [Backup Manager]({{site.link}/backups}) - View recent backup jobs and restore points

### 🕸️ Services & Infrastructure
*   [Portainer (Docker UI)]({{site.link}/portainer}) - Manage running containers
*   [Nextcloud Instance]({{site.link}/cloud_storage}) - Access personal cloud files
*   [Traefik/Reverse Proxy]({{site.link}/proxy_dashboard}) - Check domain routing and SSL status

---

## 📜 Recent Activities & Logs

A snapshot of the latest events in the lab. This section is useful for quickly identifying recent resource usage or maintenance tasks.

### 🔔 Alerts
*   **[2026-11-20]** Disk usage on NAS reached 85% capacity. (Action required: Clear cache)
*   **[2026-11-18]** Guest network firewall rule successfully updated.
*   **[2026-11-15]** VM Host rebooted successfully for kernel update.

### 🛠️ Maintenance Log
*   **[2026-11-14]** Applied security patches across all core containers.
*   **[2026-11-10]** Migrated services from old hardware to new hypervisor.

---

## 📖 Documentation & Reference

For detailed setup guides, configuration files, and architectural diagrams.

*   [[Homelab Architecture Diagram]] - Visual representation of all interconnected systems.
*   [[Server Configuration Guide]] - Detailed notes on OS, Docker, and network settings.
*   [[Service Deployment Checklist]] - Steps for adding new software to the lab.
*   [[Security Policy Handbook]] - Rules for firewall, access control, and passwords.