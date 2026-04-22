## F5 Application Load Balancer Ansible Deployment

## The Problem

When a new application needs load balancing across two data centers, the manual build requires coordination between network engineers, IP address management, DNS, and approval workflows. A typical request involves reserving IPs in InfoBlox, building LTM pools and virtual servers on F5 devices in both sites, configuring GTM wide IPs for active/active or active/failover distribution, notifying stakeholders, and documenting everything — a process that routinely takes 45+ minutes per application and is error-prone when performed under pressure.

## How It Works

This repository provides a full end-to-end Ansible workflow for provisioning an application load balancer across two data centers. The workflow:

1. **Pre-check** — validates that the FQDN doesn't already resolve, the WideIP record doesn't exist, and all backend node FQDNs are resolvable in DNS
2. **Approval notification** — sends a Microsoft Teams message to the engineering team with build details for approval
3. **IP reservation** — reserves a VIP address in InfoBlox for each site
4. **LTM configuration** — creates pools, pool members, SSL profiles, and virtual servers on F5 LTMs in Site A and (if production/UAT) Site B
5. **GTM configuration** — creates WideIP records with either Active-Active or Active-Failover load balancing between sites
6. **Success notification** — emails verification details to engineering and posts a success notification to Teams
7. **Automatic rollback** — if any step fails, the cleanup playbook triggers automatically to remove partial resources

The workflow is designed to run inside an AWX or Ansible Automation Platform (AAP) Tower job template, with the variables populated from a front-end request form.

## Requirements

- Ansible 2.12 or later
- Ansible collections: `f5networks.f5_modules`, `infoblox.nios_modules`, `community.general`
- Access to F5 BIG-IP LTM and GTM devices in both data centers
- An InfoBlox Grid with API access
- A Microsoft Teams webhook URL for notifications
- SMTP relay for success emails
- AWX or Ansible Automation Platform to orchestrate the workflow (recommended)

## Usage

1. Configure your environment variables in `vars/LB_vars.yml` — F5 and InfoBlox credentials, Teams webhook URL, domain name
2. Populate the inventory file with your F5 LTM devices grouped by environment (dev/uat/prod)
3. Build an AWX or Tower workflow template chaining: Pre-check → Approval → LTM Config → GTM Config → Success
4. Submit requests via the workflow survey with required variables:
   - `HOSTNAME`, `ENV`, `VIP_PORT`, `PROTO`, `LB_METHOD`, `PERSISTENCE`
   - Optional: `ECV_URI`, `ECV_RCV` for custom health monitors
5. The workflow handles approval, build, and notification automatically
6. To tear down a build: run the cleanup playbook with the same HOSTNAME and ENV variables

### **File Descriptions**

| File Name | Description |
| :-------- | :---------- | 
| f5-loadbalancer-ltm-precheck.yml | Performs a pre-check to verify that the FQDN does not already resolve and verify a WideIP record of the same name does not already exist. It also verifies that the provided nodes resolve in DNS.|
| f5-loadbalancer-ltm-config.yml | Imports the variables and loops through tasks to build out resources in both the SITE_A and SITE_B data centers.|
| f5-loadbalancer-ltm-cleanup.yml | Used for automated cleanup of resources for testing purposes.|
| f5-loadbalancer-approve.yml | Sends a message to MS Teams with details of the build for Engineering Approval purposes.|
| f5-loadbalancer-success.yml | Gathers verification details of the build, emails the results to the engineering team, sends a 'Success' notification to the requestor and MS Teams notification to the engineering channel.|
| vars/LB_vars.yml | Declare common variables |
| tasks/LB_Pool.yml | Creates and adds nodes to an LTM Pool.|
| tasks/LB_VIP.yml | Creates a Virtual IP.|
| tasks/LB_LTM_Cleanup.yml | Cleans up created resources on the LTMs in the event of a failure.|
| role/ | Contains common roles.|

### **Variables**

| Variable | Example | Description |
| :------- | :------ | :---------- |
| NAME | Doe, John | Requestors name passed on by the submission form |
| EMAIL | john.doe<area>@example.com | Requestors email passed on by the submission form |
| HOSTNAME | testing-lab1 | Hostname that will be appended with **example.com** in GTM for building the WideIP.|
| ENV | prod _or_ uat _or_ it _or_ dev | If __it__ or __dev__, resources are only built in one DC and no WideIP is created. If __uat__ or __prod__, resources are created in multiple data centers|
| VIP_PORT | 443 | Indicates the listening port number for the WideIP FQDN.|
| PROTO | tcp _or_ udp | Indicates the protocol used by the application for configuring the VIPs.|
| LB_METHOD | ACTIVE _or_ FAILOVER | Sets the load balancing type on the WideIP to either Active-Active or Active-Failover respectively.|
| PERSISTENCE | None _or_ source_addr | Indicates which default persistence profile to use when creating the VIPs.|
| CREATE_CNAME | Yes _or_ No | Indicates if a CNAME record should be created in InfoBlox.|
| ECV_URI | /health | Optional URL for ECV monitor.|
| ECV_RCV | 200 OK | Optional return code for ECV monitor. |
| IRULES | _my_custom_irule_ | Optional. Name of an F5 iRule to attach to the GTM WideIP record. Omit for no iRule. |

### **Code Walk Through**

The design of the Application Load Balancer code uses the following workflow:

1. Call the playbook **f5-loadbalancer-ltm-precheck.yml**. This pre-check does the following:
    1. Will verify the provided FQDN does not already resolve
    2. Ensures the WideIP A record does not already exist
    3. Verifies that the provided node FQDNs resolve to an IP address
2. Call the playbook **f5-loadbalancer-ltm-config.yml**. This playbook performs the following:
    1. Performs the following tasks; first in Data Center A then, if ENV does not equal **it** or **dev**, Data Center B:
        1. Calls **roles/create-ip-reservation** to reserve an IP address.
        2. Calls **tasks/LB_Pool.yml** to create the LTM nodes and pool.
        3. Calls **tasks/LB_VIP.yml** to create the LTM VIP.
        4. Exports the VIP name and assigns the GTM server name to use with the VIP to variables.

Should any errors occur in the process, the **tasks/f5-loadbalancer-ltm-cleanup.yml** playbook will be triggered to clean up all created resources with the exception of the LTM nodes. The reason for this is because it is unknown by these cleanup scripts if the nodes were pre-existing on the LTM prior to this playbook run. Leaving the nodes defined on the LTM will not cause future issues.

### **How To Use**

Design an AWX/Tower workflow process as described above. Credentials will be need as outlined in the **vars/LB_vars.yml** file. Also, verify the __DOMAIN__ variables in this file to ensure they match the environment the code is operating in (lab or core network).

### **Known Errors and Limitations**

>None - master branch in full production

### **Change Log**

**v2.2**
- Added an option for ECV Monitors

**v2.1:**
- Changed the monitor for the pool from using the PROTO variable to using https_1.1
- Added change log to documentation