# StreamHuts 📻

**Your radio, your way.**

StreamHuts provides turnkey internet radio infrastructure for churches and ministries, leveraging open-source excellence to deliver enterprise-grade streaming.

---

### 🛠️ The Stack

We focus on reliability and automation to keep the message moving.

- **Core Streaming**: [AzuraCast](https://azuracast.com/) (Self-hosted AGPLv3)
- **Infrastructure**: DigitalOcean Droplets & Vultr VPS
- **Automation**: [n8n](https://n8n.io/) for workflow orchestration
- **Backup**: Backblaze B2 with [Restic](https://restic.net/) encryption
- **Monitoring**: UptimeRobot integration
- **Web Presence**: Next.js (Standalone) & Caddy/Nginx

### 🏗️ Architecture

```mermaid
graph LR
    A[Church Content] --> B(AzuraCast)
    B --> C{Distribution}
    C --> D[Web Player]
    C --> E[Alexa Skill]
    C --> F[Mobile App]
    G[n8n Automation] -.-> B
    H[Restic/B2] -.-> B
```

### 🔗 Resources

- **Website**: [streamhuts.com](https://streamhuts.com)
- **Pricing**: [View our tiers](https://streamhuts.com/#pricing)
- **Support**: Managed hosting and 24/7 technical oversight.

---
*Built for the church. Powered by Linux.*
