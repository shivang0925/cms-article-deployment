# Write-up Template

### Analyze, choose, and justify the appropriate resource option for deploying the app.

| | Virtual Machine (VM) | App Service |
|---|---|---|
| **Cost** | Billed per hour for the VM size whether or not it serves traffic, plus disk, public IP and the admin time spent on patching. Even the cheapest size (B1ls) costs more than the App Service Free/Basic tier for a small app. | Billed per App Service Plan. The Free (F1) and Basic (B1) tiers are enough for this CMS, and there is no OS maintenance cost. |
| **Scalability** | Scaling up means resizing the VM, which requires a restart. Scaling out needs a VM Scale Set plus a load balancer that you configure yourself. | Scale up by changing the plan tier, and scale out (manually or with autoscale rules) with a slider. The built-in load balancer is managed by Azure. |
| **Availability** | You are responsible for OS updates, web server (nginx) configuration, TLS certificates, restarts and health checks. High availability needs multiple VMs and Availability Sets/Zones. | Azure manages the OS, runtime, patching and TLS on `*.azurewebsites.net`. Paid tiers include an SLA, deployment slots and automatic restarts. |
| **Workflow** | Manual setup: SSH in, install Python, the ODBC driver and nginx, set up a reverse proxy and self-signed certificate, clone the repo and keep the process running. Every deployment is a manual pull and restart unless you build your own CI/CD. | Push to GitHub and the Deployment Center / GitHub Actions workflow builds and deploys automatically. App settings hold secrets, and the Log stream shows logs without logging into a server. |

**Choice: Azure App Service**

**Justification:**
- The CMS is a small, stateless Flask web app with a supported Python runtime and no need for OS-level access or custom software beyond the Python packages and the ODBC driver, which App Service's Linux Python image already includes.
- It is the cheaper option at this scale (the Free/Basic tier is enough) and has no OS maintenance overhead.
- Deployment is automated through GitHub Actions, configuration and secrets are stored as App Settings instead of in code, and HTTPS is provided automatically. HTTPS is required for the Microsoft sign-in redirect URI.
- Built-in scaling, monitoring and the Log stream cover the logging requirement (successful and failed logins) without extra setup.

### Assess app changes that would change your decision.

I would move to a VM if the app's needs changed in any of these ways:
- **OS-level or custom software is needed**: for example native libraries, background daemons, or a database driver or runtime version that App Service doesn't support.
- **Full control over the server is needed**: custom networking, kernel or firewall tuning, a specific web server configuration, or running several different services on the same machine.
- **Workloads aren't web requests**: long-running batch jobs, heavy CPU/GPU processing, or processes that run longer than App Service's request timeouts.
- **Compliance or licensing requires it**: for example dedicated, isolated hosts or software licensed per machine.
- **Steady, very high traffic**: a reserved VM, or a fleet of them, can cost less than equivalent App Service capacity, provided the team can take on patching and operations.