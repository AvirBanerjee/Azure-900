# AZ-900: Microsoft Azure Fundamentals
## Unit 5 — Pricing, Cost Management, SLAs, and Azure Management and Deployment Tools

**Course Outcome Covered:** CO5 — Analyze Azure pricing, cost management and deployment tools.

**Note on scope:** The syllabus lists Azure Pricing Factors, Pricing Calculator, Cost Management Tools, Budgets and Alerts, Service Level Agreements, Azure Portal, Azure CLI, Azure PowerShell, Cloud Shell, Azure Resource Manager, and Infrastructure as Code Principles. The AZ-900 exam objectives these topics map to ("Describe cost management in Azure" and "Describe features and tools for managing and deploying Azure resources" and "Describe monitoring tools in Azure") also test several items the syllabus wording does not name: **the TCO Calculator, cost-saving options (Reservations, Savings Plan, Spot VMs, Azure Hybrid Benefit), composite SLAs and the service lifecycle, Bicep, Azure Arc, Azure Advisor, Azure Service Health, and Azure Monitor.** These are included below and marked **(AZ-900 Add-on)**.

**Prerequisites used in this unit:** Consumption-based pricing and CapEx vs OpEx (Unit 1, Sections 2 and 8), High Availability and SLAs (Unit 1, Section 9), Autoscale (Unit 1, Section 11), Resource Groups and the resource hierarchy (Unit 2, Sections 4–7), Azure Resource Manager (Unit 2, Section 8), VM options and Availability Zones (Unit 2), storage redundancy and access tiers (Unit 3), and tags, Azure Policy, and locks (Unit 4).

---

# PART A — PRICING AND COST MANAGEMENT

## 1. Azure Pricing Factors

Azure uses consumption-based pricing (Unit 1, Section 8), so the bill is the sum of many metered usage items. The exam expects you to know which factors change the price of a resource.

| Factor | How it affects cost | Example |
|---|---|---|
| **Resource type** | Each resource type is billed by different meters, and the configuration chosen changes the rate | A larger VM size costs more per hour than a smaller one; GRS storage costs more than LRS (Unit 3, Section 8) |
| **Consumption (usage)** | Pay for what is used: compute hours, GB stored, number of transactions | A VM that runs 9 hours a day is billed for 9 hours, not 24 |
| **Maintenance** | Resources that are left provisioned but idle still cost money | A forgotten test VM, or an unattached managed disk, keeps costing |
| **Geography (region)** | The same resource has different prices in different regions because local infrastructure and operating costs differ | The same VM size can be cheaper in one region than in another |
| **Network traffic (bandwidth)** | Data moving **into** Azure (inbound) is generally free; data leaving Azure (outbound) to the internet or between regions is charged | Serving large video files from Blob Storage to users incurs outbound transfer charges |
| **Subscription type** | Pay-as-you-go, Enterprise Agreement, and Cloud Solution Provider subscriptions can have different pricing terms and discounts | An enterprise with an agreement may get negotiated rates |
| **Azure Marketplace** | Third-party products are billed by the publisher's pricing, on top of the underlying Azure resources | A Marketplace VM image with licensed software adds a software charge to the VM compute cost |

**Example:**
A company deploys the same web application in two regions. Both VMs use the same size, but one region has higher local operating costs, so its hourly price is higher. The second deployment also uses GRS storage and serves heavy outbound traffic, so its storage and bandwidth charges are higher too. Region, redundancy choice, and outbound data transfer together explain the difference in the monthly bill.

**Exam Tip:** Questions often ask which action reduces cost. Typical correct answers are: choose a cheaper region where latency and data-residency rules allow, deallocate unused VMs, select the right storage redundancy and access tier, and reduce outbound data transfer.

### 1.1 Cost-Saving Options (AZ-900 Add-on)

| Option | What it is | Best suited for |
|---|---|---|
| **Azure Reservations (Reserved Instances)** | Commit to a specific resource (such as a VM size) for **1 or 3 years** in exchange for a significant discount compared with pay-as-you-go | Steady, predictable, always-on workloads |
| **Azure Savings Plan for compute** | Commit to a fixed hourly spend on compute for 1 or 3 years, applied flexibly across eligible compute services | Compute usage that is predictable in amount but changes in type or region |
| **Azure Spot Virtual Machines** | Use Azure's unused capacity at a deep discount, with the risk that Azure can **evict** the VM when it needs the capacity back | Interruptible work such as batch processing or testing |
| **Azure Hybrid Benefit** | Use existing on-premises Windows Server or SQL Server licenses (with Software Assurance or qualifying subscriptions) on Azure to avoid paying for the license again | Organizations migrating licensed software from on-premises |

**Example:**
A company runs a database VM continuously all year. Because the workload is predictable, it buys a 3-year reservation for that VM size instead of paying pay-as-you-go rates. It also applies Azure Hybrid Benefit because it already owns the Windows Server licenses, and it runs a nightly data-processing job, which can safely restart if interrupted, on Spot VMs.

---

## 2. Azure Pricing Calculator

The **Azure Pricing Calculator** is a free, web-based tool used to **estimate the cost of Azure services before deploying them**.

**How it works:**
- The user adds Azure products (VMs, App Service, storage, databases) to an estimate.
- For each product the user selects options such as region, size or tier, redundancy, and expected usage (for example, hours per month).
- The calculator shows an estimated monthly cost per product and in total, and the estimate can be saved, shared, or exported.

**Key point:** The Pricing Calculator is about the **future cost of new Azure workloads**. It does not read actual spending, and it does not compare against on-premises cost.

### 2.1 Practical Link (Experiment 8: Use Azure Pricing Calculator to estimate deployment cost for a web application)

A typical web application estimate contains:

| Component | Settings to choose |
|---|---|
| App Service (Unit 2, Section 11) | Region, operating system, pricing tier, number of instances |
| Azure SQL Database (Unit 3, Section 10) | Region, service tier, compute size, storage |
| Storage account (Unit 3, Section 7) | Region, performance, redundancy (LRS or GRS), access tier, expected GB |
| Bandwidth | Expected outbound data transfer per month |

Steps:
1. Open the Azure Pricing Calculator in a browser.
2. Search for and add each product above to the estimate.
3. Configure region, tier, and usage for each.
4. Change one setting (for example, region or storage redundancy) and observe how the total changes. This shows the pricing factors in Section 1.
5. Export the estimate and record the monthly total.

**Example:**
A team plans to run an App Service plan, an Azure SQL Database, and a GRS storage account. Before creating any resource, it adds all three to the Pricing Calculator, selects the planned region and tiers, and exports the estimate for the project budget request. When it changes storage from GRS to LRS, the estimate drops, confirming that redundancy is a cost factor.

---

## 3. Total Cost of Ownership (TCO) Calculator (AZ-900 Add-on)

The **TCO Calculator** estimates the **cost savings of migrating on-premises workloads to Azure** by comparing the cost of running the workloads on-premises with the cost of running them in Azure over a chosen time frame (such as 1, 3, or 5 years).

**How it works:**
- The user describes the current on-premises environment: servers (physical or virtual), databases, storage, and network.
- The user can adjust assumptions such as power, cooling, IT labor, and hardware costs.
- The calculator produces a side-by-side comparison of on-premises and Azure cost and shows the estimated savings. It reflects the CapEx-to-OpEx shift from Unit 1, Section 2.

**Note:** Azure Migrate (Unit 3, Section 9) also offers a business-case capability that builds a similar comparison from an inventory discovered in the actual environment. AZ-900 still tests the TCO Calculator concept.

**Pricing Calculator vs TCO Calculator (a frequent exam distinction):**

| Feature | Pricing Calculator | TCO Calculator |
|---|---|---|
| Question it answers | "How much will this Azure workload cost?" | "How much will we save by moving from on-premises to Azure?" |
| Input | Azure services and configuration the user plans to use | The existing on-premises infrastructure |
| Output | Estimated Azure cost | On-premises cost vs Azure cost over time, with savings |
| Typical moment | Planning a new deployment | Building the business case for migration |

**Example:**
A university runs 40 on-premises servers and is deciding whether to migrate. It enters the server counts, storage, and network details into the TCO Calculator, which shows the estimated three-year cost of staying on-premises against the cost on Azure. After the decision is made, the team uses the Pricing Calculator to estimate the exact Azure services it will deploy.

---

## 4. Cost Management Tools

**Microsoft Cost Management** (within **Cost Management + Billing**) is the tool used to **monitor, analyze, and control the actual spending on Azure resources** after they are deployed. It is available at no extra charge for Azure resources.

### 4.1 Main Capabilities

| Capability | Purpose |
|---|---|
| **Cost analysis** | Break down actual spending by resource, resource group, subscription, service, location, or **tag** (Unit 4, Section 7), and view trends over time |
| **Forecasting** | Predict spending for the rest of the billing period based on current usage |
| **Budgets** | Set a spending limit for a scope for a period (Section 5) |
| **Alerts** | Notify people when spending reaches defined thresholds (Section 5) |
| **Recommendations** | Suggest savings, such as resizing or shutting down underused VMs (shared with Azure Advisor, Section 14) |
| **Exports** | Send cost data to storage for reporting and analysis |

### 4.2 Using Tags and Resource Groups for Cost Visibility

Spending can be grouped by resource group, subscription, or tag. This answers questions such as "How much did the Finance department spend?" if resources carry a `Department = Finance` tag. Because **tags are not inherited automatically** (Unit 4, Section 7), an organization should use Azure Policy to require or inherit them, or the cost reports will have gaps.

### 4.3 Cost Management vs Pricing Calculator vs TCO Calculator

| Tool | Works on | Time perspective |
|---|---|---|
| Pricing Calculator | Planned Azure services | Before deployment |
| TCO Calculator | On-premises environment vs Azure | Before migration |
| Cost Management | Actual Azure resources | After deployment, continuously |

**Example:**
A department notices its monthly bill is higher than the Pricing Calculator estimate. In Cost Management, the cost analysis grouped by resource group shows that a forgotten test VM and a large amount of outbound data transfer caused the overrun. The team deletes the VM and reviews the outbound traffic.

---

## 5. Budgets and Alerts

### 5.1 Budgets

A **budget** sets a spending threshold for a defined **scope** (subscription, resource group, or management group) and a defined **time period** (such as monthly, quarterly, or annually). Cost Management compares actual and forecasted spending against it.

### 5.2 Alerts

An **alert** notifies chosen recipients when a condition is met.

| Alert type | Triggered when |
|---|---|
| **Budget alert** | Actual or forecasted spending reaches a set percentage of the budget (for example, 80 and 100 percent) |
| **Credit alert** | Prepaid credits are close to being used up |
| **Anomaly alert** | Spending changes unexpectedly compared with normal patterns |

Alerts can send **emails** or trigger an **action group**, which can run automation.

### 5.3 Important Exam Point

A budget **does not stop resources or block spending by default**. It only sends notifications. Stopping resources automatically requires extra automation triggered by the alert (for example, an action group that runs a script).

**Example:**
A department sets a monthly budget on its development subscription, with alerts at 80 percent of actual spend and at 100 percent of forecasted spend. When actual spending reaches 80 percent, the administrators receive an email. The resources keep running. They open cost analysis, find the expensive resource, and shut it down manually.

---

## 6. Service Level Agreements (SLAs)

A **Service Level Agreement (SLA)** is Microsoft's commitment for the **uptime and connectivity** of an Azure service, expressed as a percentage. It was introduced under High Availability in Unit 1, Section 9.

### 6.1 Key Facts

- Each Azure service has its own SLA, and the percentage depends on **how the service is configured**.
- If Microsoft does not meet the SLA, the customer can claim **service credits**. This is a credit on the bill, not compensation for business loss.
- Higher-availability configurations usually cost more, so the choice is a trade-off between cost and availability.
- Many **free** tiers and **preview** services have **no SLA**.

**Example of configuration affecting the SLA (VMs):**

| VM configuration | Typical SLA |
|---|---|
| Single VM using premium storage | 99.9% |
| Two or more VMs in an Availability Set (Unit 2, Section 3.1) | 99.95% |
| Two or more VMs across Availability Zones (Unit 2, Section 3) | 99.99% |

### 6.2 Approximate Downtime Allowed per Year

| SLA | Allowed downtime per year |
|---|---|
| 99% | About 3.65 days |
| 99.9% | About 8.76 hours |
| 99.95% | About 4.38 hours |
| 99.99% | About 52.6 minutes |
| 99.999% | About 5.26 minutes |

### 6.3 Composite SLAs (AZ-900 Add-on)

When an application depends on several services **in series** (all must work), the **composite SLA** is the **product** of the individual SLAs, so it is **lower** than any single one.

**Example:**
A web app (99.95 percent SLA) depends on a database (99.99 percent SLA).
Composite SLA = 0.9995 x 0.9999 = 0.99940005, which is approximately **99.94 percent**.

When the same service is deployed **redundantly**, so that either copy can serve requests, the combined availability is **higher**:
Combined = 1 - (1 - 0.999) x (1 - 0.999) = 0.999999, which is **99.9999 percent**.

**Exam Tip:** More dependent services in series lower the composite SLA. Adding redundant copies, for example across Availability Zones, raises it.

### 6.4 Service Lifecycle: Preview and General Availability (AZ-900 Add-on)

| Stage | Description | SLA |
|---|---|---|
| **Private preview** | Limited to selected customers by invitation | Not covered |
| **Public preview** | Available to all customers to try, for testing and feedback; features can change | Generally **not** covered and not recommended for production |
| **General Availability (GA)** | Released for production use | Covered by the service's SLA |

**Example:**
A team wants to use a new Azure feature that is in public preview. It works in testing, but because preview services typically carry no SLA, the team waits until General Availability before using it in production, and follows Azure Updates to track the release.

---

# PART B — AZURE MANAGEMENT AND DEPLOYMENT TOOLS

## 7. Azure Portal

The **Azure Portal** (portal.azure.com) is a **web-based graphical interface** for creating, configuring, and managing Azure resources.

**Key characteristics:**
- Works in a browser, with nothing to install.
- Provides a visual, guided way to create resources (wizards with dropdowns, descriptions, and validation).
- Has customizable **dashboards** for pinning resource views, and shows resource health, metrics, and cost summaries.
- Provides access to every Azure service, including Cloud Shell (Section 10) from inside the Portal.
- An **Azure mobile app** exists for checking the status and performing basic actions on resources from a phone (AZ-900 Add-on).

**Strengths and limits:**

| Strengths | Limits |
|---|---|
| Easy to learn and explore | Slow for repetitive work (many clicks) |
| Good for one-off tasks and for understanding options | Hard to repeat exactly the same way each time |
| Visual overview of resources | Not suited to automation |

**Example:**
A student creates a resource group, a virtual network, and a VM by following the Portal wizards (Experiments 1, 3, and 4). The Portal is ideal here because the student is learning what each option does.

---

## 8. Azure CLI

The **Azure Command-Line Interface (Azure CLI)** is a **cross-platform command-line tool** for managing Azure resources using commands that start with `az`.

**Key characteristics:**
- Runs on Windows, macOS, and Linux, and is available pre-installed in Cloud Shell.
- Commands follow a consistent pattern: `az <service> <action> <parameters>`.
- Can be used interactively or placed in **scripts** to automate repeated tasks.
- Output can be formatted as JSON (default), table, YAML, or plain text, using `--output`.
- Commonly preferred by users who are comfortable with Bash-style scripting.

**Common commands:**

| Task | Command |
|---|---|
| Sign in | `az login` |
| Choose the subscription | `az account set --subscription "<name or id>"` |
| Create a resource group | `az group create --name RG-Demo --location centralindia` |
| Create a storage account | `az storage account create --name <uniquename> --resource-group RG-Demo --location centralindia --sku Standard_LRS` |
| List resources in a group | `az resource list --resource-group RG-Demo --output table` |
| Delete a resource group | `az group delete --name RG-Demo --yes --no-wait` |

**Note:** Storage account names must be 3 to 24 characters, using only lowercase letters and numbers, and must be globally unique.

---

## 9. Azure PowerShell

**Azure PowerShell** is a set of **PowerShell modules (the Az module)** with cmdlets for managing Azure resources. PowerShell is also **cross-platform** (Windows, macOS, Linux).

**Key characteristics:**
- Cmdlets follow a **Verb-Noun** pattern with an `Az` prefix, such as `New-AzResourceGroup`.
- PowerShell works with **objects**, not just text, which makes it strong for filtering and processing results in scripts.
- Commonly preferred by administrators who already use PowerShell for Windows management.

**Equivalent commands:**

| Task | Command |
|---|---|
| Sign in | `Connect-AzAccount` |
| Choose the subscription | `Set-AzContext -Subscription "<name or id>"` |
| Create a resource group | `New-AzResourceGroup -Name RG-Demo -Location centralindia` |
| Create a storage account | `New-AzStorageAccount -ResourceGroupName RG-Demo -Name <uniquename> -Location centralindia -SkuName Standard_LRS` |
| List resources in a group | `Get-AzResource -ResourceGroupName RG-Demo` |
| Delete a resource group | `Remove-AzResourceGroup -Name RG-Demo -Force` |

### 9.1 Azure CLI vs Azure PowerShell (Exam Comparison)

| Feature | Azure CLI | Azure PowerShell |
|---|---|---|
| Command style | `az service action` | `Verb-AzNoun` cmdlets |
| Works with | Text, JSON output | Objects |
| Platforms | Windows, macOS, Linux | Windows, macOS, Linux |
| Typical user | Bash/Linux-oriented users | Windows/PowerShell-oriented users |
| Result in Azure | Identical: both call the same Azure Resource Manager API | Identical |

**Exam Tip:** Neither tool is "more powerful." Both can manage the same resources. The choice depends on the user's preference and existing skills.

---

## 10. Azure Cloud Shell

**Azure Cloud Shell** is a **browser-based, authenticated command-line environment** hosted in Azure. It offers a choice of **Bash** or **PowerShell**.

**Key characteristics:**
- Opens from the Portal toolbar or from shell.azure.com, with no local installation.
- The user is **already signed in** with their Azure account.
- Comes with commonly used tools pre-installed, including Azure CLI, Azure PowerShell, and editors, and the tools are kept up to date by Microsoft.
- Needs a storage account (an **Azure Files** share, Unit 3, Section 7) to keep files between sessions. The first time it is used, Azure offers to create one.
- Sessions time out after a period of inactivity (about 20 minutes).

**Cloud Shell vs local installation:**

| Feature | Cloud Shell | Azure CLI or PowerShell on the user's computer |
|---|---|---|
| Installation | None | Must be installed and updated |
| Authentication | Automatic | `az login` or `Connect-AzAccount` |
| Works from | Any device with a browser | The computer where it is installed |
| Persistent files | Stored in an Azure Files share | On the local disk |

**Example:**
A student working on a college lab computer without permission to install software opens Cloud Shell from the Portal, selects Bash, and runs Azure CLI commands immediately, with no setup.

### 10.1 Practical Link (Experiment 10: Deploy a resource using Azure CLI or Cloud Shell and verify deployment)

1. Open Cloud Shell from the Portal and select **Bash**. Accept the creation of the storage account when asked.
2. Create a resource group:
   `az group create --name RG-Lab10 --location centralindia`
3. Deploy a resource, for example a storage account with a globally unique name:
   `az storage account create --name <uniquename> --resource-group RG-Lab10 --location centralindia --sku Standard_LRS`
4. Verify the deployment from the command line:
   `az storage account show --name <uniquename> --resource-group RG-Lab10 --output table`
   `az resource list --resource-group RG-Lab10 --output table`
5. Verify in the Portal: open the resource group and confirm that the storage account appears.
6. Clean up to stop charges and avoid leftover resources:
   `az group delete --name RG-Lab10 --yes --no-wait`

The same lab can be repeated with PowerShell (`New-AzResourceGroup`, `New-AzStorageAccount`, `Get-AzResource`, `Remove-AzResourceGroup`) to show that both tools produce the same result.

---

## 11. Azure Resource Manager (ARM)

**Azure Resource Manager (ARM)** is the **deployment and management layer** of Azure. Every request to create, update, or delete a resource goes through ARM, whichever tool sent it (Portal, CLI, PowerShell, SDK, REST API, templates). ARM was introduced in Unit 2, Section 8.

### 11.1 How ARM Handles a Request

1. The user sends a request using any tool.
2. ARM **authenticates** the caller (Microsoft Entra ID) and **authorizes** the action (RBAC).
3. ARM checks **Azure Policy** and **resource locks** (Unit 4).
4. ARM sends the request to the correct **resource provider**, which creates or changes the resource.

Because every tool uses the same ARM API, results and rules are **consistent** regardless of the tool.

### 11.2 Resource Providers

A **resource provider** is the service that supplies a type of Azure resource. Each has a namespace.

| Resource provider | Resources it supplies |
|---|---|
| Microsoft.Compute | Virtual machines, VM Scale Sets |
| Microsoft.Storage | Storage accounts |
| Microsoft.Network | Virtual networks, NSGs, load balancers |
| Microsoft.Web | App Service |

A resource provider must be **registered** in a subscription before its resources can be used. Many are registered automatically.

### 11.3 Benefits of ARM

| Benefit | Meaning |
|---|---|
| **Group management** | Deploy, manage, and delete related resources together using resource groups |
| **Consistent management layer** | The same result whether the Portal, CLI, or PowerShell is used |
| **Access control** | RBAC is applied at every level of the hierarchy and flows down |
| **Governance** | Tags, locks, and Azure Policy are enforced for every deployment |
| **Dependency handling** | In a deployment, ARM orders the creation of resources that depend on each other |
| **Repeatable deployment** | Declarative templates deploy the same infrastructure each time |

### 11.4 ARM Templates (AZ-900 Add-on)

An **ARM template** is a **JSON file that describes the desired end-state** of Azure resources. It is **declarative**: it says what should exist, and ARM works out how to create it.

Main sections:

| Section | Purpose |
|---|---|
| `parameters` | Values supplied at deployment time, such as a name or region |
| `variables` | Values reused inside the template |
| `resources` | The resources to deploy |
| `outputs` | Values returned after deployment |

A minimal template for a storage account:

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "storageName": { "type": "string" }
  },
  "resources": [
    {
      "type": "Microsoft.Storage/storageAccounts",
      "apiVersion": "2023-01-01",
      "name": "[parameters('storageName')]",
      "location": "[resourceGroup().location]",
      "sku": { "name": "Standard_LRS" },
      "kind": "StorageV2"
    }
  ]
}
```

### 11.5 Deployment Modes (AZ-900 Add-on)

| Mode | Behavior |
|---|---|
| **Incremental** (default) | Adds or updates the resources in the template and leaves other existing resources in the group unchanged |
| **Complete** | Makes the resource group match the template exactly, **deleting** resources that are in the group but not in the template |

**Example:**
A team deploys the storage template above to a test subscription and then to a production subscription. Both get the same storage account configuration. When the team edits the template (for example, changes the SKU) and redeploys, ARM updates the existing account instead of creating a duplicate.

---

## 12. Infrastructure as Code (IaC) Principles

**Infrastructure as Code (IaC)** means **defining infrastructure in files (code) that are deployed by tools**, instead of creating and configuring resources by hand in the Portal.

### 12.1 Core Principles

| Principle | Meaning |
|---|---|
| **Declarative definition** | The file states the desired end-state (what should exist), not the individual steps |
| **Idempotency** | Deploying the same file again gives the same result. It does not create duplicates or fail because the resource already exists |
| **Consistency and repeatability** | The same file creates identical development, test, and production environments |
| **Version control** | The file is stored in a repository (such as Git), so changes are tracked, reviewed, and can be rolled back |
| **Automation** | Deployments run through scripts or pipelines, with no manual clicks |
| **Reduced configuration drift** | Environments do not slowly diverge through manual changes, because they are rebuilt from the same definition |
| **Documentation** | The file itself records exactly what is deployed |

### 12.2 Declarative vs Imperative

| Approach | Description | Example |
|---|---|---|
| **Declarative** | State **what** the final result should be; the tool decides how | ARM template, Bicep |
| **Imperative** | State **each step** to perform, in order | A script of `az` or PowerShell commands |

### 12.3 Benefits

- Faster, more reliable deployments, which supports agility (Unit 1, Section 14).
- Fewer human errors than manual setup.
- Easy to recreate an environment, for example after a disaster (Unit 1, Section 16).
- Policies, tags, and locks can be built into the template.

### 12.4 IaC Tools for Azure

| Tool | Description |
|---|---|
| **ARM templates** | JSON, declarative, native to Azure (Section 11.4) |
| **Bicep** (AZ-900 Add-on) | A simpler, more readable declarative language that is **compiled into an ARM template** before deployment |
| **Terraform** (AZ-900 Add-on) | A third-party, multi-cloud declarative IaC tool that can also deploy to Azure |
| **Azure CLI / PowerShell scripts** | Imperative automation, commonly used alongside the tools above |

The ARM template from Section 11.4 written in Bicep:

```bicep
param storageName string

resource sa 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: storageName
  location: resourceGroup().location
  sku: { name: 'Standard_LRS' }
  kind: 'StorageV2'
}
```

**Example:**
A team stores a Bicep file in a Git repository describing a resource group's virtual network and storage account. Deploying it to the test subscription and then the production subscription gives two identical environments. A teammate changes the storage SKU in the file through a reviewed change, and redeploying updates the existing account instead of duplicating it.

**Exam Tip:** "Deploy the same environment repeatedly and consistently" points to IaC, ARM templates, or Bicep, not to the Portal.

---

## 13. Azure Arc (AZ-900 Add-on)

**Azure Arc** extends Azure management and governance to resources that are **outside Azure**, such as servers in an on-premises datacenter, servers in other cloud providers, and Kubernetes clusters.

**How it works:**
- Arc projects the external resources into Azure Resource Manager, so they appear in the Portal like Azure resources.
- Familiar Azure tools can then be applied to them: tags, Azure Policy, RBAC, and monitoring.

**Connection to Unit 1:** Arc is a practical tool for **hybrid cloud** (Unit 1, Section 6.3), giving one management experience across the on-premises and cloud parts of an environment.

**Example:**
A company keeps 30 Windows servers in its own datacenter while running other workloads in Azure. By connecting the on-premises servers through Azure Arc, it assigns the same Azure Policy, tags, and RBAC to all servers, and sees them in the same Portal view as its Azure VMs.

---

# PART C — MONITORING TOOLS (AZ-900 Add-on)

## 14. Azure Advisor

**Azure Advisor** is a free, personalized recommendation service that **analyzes existing Azure resources and configuration and suggests improvements**.

**Recommendations are grouped into five categories:**

| Category | Typical recommendation |
|---|---|
| **Reliability** | Place a single critical VM in an Availability Zone or Availability Set |
| **Security** | Fix a security issue flagged by Microsoft Defender for Cloud (Unit 4, Section 1.4) |
| **Performance** | Resize an overloaded resource to a larger size |
| **Cost** | Resize or shut down underused VMs |
| **Operational Excellence** | Improve process, deployment, and management practices |

**Example:**
Advisor reports that a production VM has had very low CPU usage for weeks and recommends resizing it to a smaller size to lower the monthly cost. In the same view it recommends placing another critical single-instance VM in an Availability Zone for better reliability.

---

## 15. Azure Service Health

**Azure Service Health** informs users about the health of the Azure services, regions, and resources they depend on. It has three parts:

| Component | Scope | Purpose |
|---|---|---|
| **Azure Status** | Global, public | Shows the overall health of Azure services and regions worldwide |
| **Service Health** | Personalized to the user's subscriptions, regions, and services | Tracks service issues, planned maintenance, health advisories, and security advisories that affect the user's own environment |
| **Resource Health** | Individual resources | Shows whether a specific resource (such as one VM) is available, unavailable, or degraded, and why |

**Key point:** Service Health reports on problems in the **Azure platform**. It does not diagnose problems inside the customer's own application.

**Example:**
An application running in an Azure region becomes slow. The operations team checks Resource Health for their VM and sees it is available. They check Service Health and find an ongoing service issue in that region. Instead of spending hours debugging their application, they know the cause is a platform issue and inform users.

---

## 16. Azure Monitor

**Azure Monitor** is a platform that **collects, analyzes, and acts on telemetry** from Azure resources, applications, and on-premises environments.

| Component | Purpose |
|---|---|
| **Metrics** | Numerical measurements collected at regular intervals, such as CPU percentage or request count; suited to near-real-time monitoring |
| **Logs (Log Analytics)** | Detailed event and diagnostic data stored in a Log Analytics workspace and queried with a query language called KQL |
| **Alerts** | Notify people or trigger automated action when a condition is met, using **action groups** to define who is notified and what happens |
| **Application Insights** | Application performance monitoring for web applications: response times, failures, dependencies |
| **Dashboards and workbooks** | Visualize metrics and logs together |

**Connection to earlier units:** Azure Autoscale (Unit 1, Section 11; VM Scale Sets in Unit 2) makes its scaling decisions from Azure Monitor metrics such as average CPU usage. The action groups used for budget alerts (Section 5) are also an Azure Monitor feature.

**Azure Monitor vs Service Health vs Advisor (exam comparison):**

| Tool | Focus |
|---|---|
| Azure Monitor | Performance and behavior of the **customer's** resources and applications |
| Azure Service Health | Health of the **Azure platform** itself |
| Azure Advisor | **Recommendations** to improve reliability, security, performance, cost, and operations |

**Example:**
A company's App Service web app shows occasional slow responses. The team uses Azure Monitor metrics and sees response time rising whenever CPU use passes 80 percent. They create an alert that emails the team through an action group at 80 percent CPU, use Application Insights to find the slow requests, and later enable autoscale using the same CPU metric.

---

## Unit 5 Summary (Quick Revision)

**Pricing and Cost Management**
- **Pricing factors:** resource type, consumption, maintenance (idle resources), region, outbound bandwidth (inbound is generally free), subscription type, Marketplace.
- **Cost-saving options:** Reservations (1 or 3 years), Savings Plan, Spot VMs (can be evicted), Azure Hybrid Benefit (reuse existing licenses).
- **Pricing Calculator:** estimates the cost of **new Azure workloads**. **TCO Calculator:** compares **on-premises vs Azure** cost to show savings. **Cost Management:** analyzes **actual spending** after deployment.
- **Budgets and alerts:** budget alerts, credit alerts, anomaly alerts. A budget **does not stop spending** by default; it notifies.
- **SLA:** uptime percentage; service credits are the remedy; depends on configuration; free and preview services usually have no SLA; **composite SLA = product** (lower); redundancy raises availability.
- **Lifecycle:** Private preview, Public preview (usually no SLA), General Availability (SLA applies).

**Management and Deployment Tools**
- **Portal:** graphical, browser-based, best for learning and one-off tasks.
- **Azure CLI:** `az` commands, cross-platform. **Azure PowerShell:** `Verb-AzNoun` cmdlets, cross-platform. Both call the same ARM API and give identical results.
- **Cloud Shell:** browser-based, pre-authenticated Bash or PowerShell, needs an Azure Files share for persistence, no local installation.
- **ARM:** the deployment and management layer behind every tool; checks RBAC, Policy, and locks, then passes the request to the resource provider; supports declarative templates; deployment modes Incremental (default) and Complete.
- **IaC principles:** declarative definition, idempotency, consistency, version control, automation, reduced configuration drift. Tools: ARM templates (JSON), **Bicep** (compiles to ARM), Terraform (third party).
- **Azure Arc:** projects on-premises and other-cloud servers and Kubernetes into Azure for unified management.

**Monitoring**
- **Azure Advisor:** recommendations in five categories (Reliability, Security, Performance, Cost, Operational Excellence).
- **Azure Service Health:** Azure Status (global), Service Health (your subscriptions), Resource Health (single resource).
- **Azure Monitor:** metrics, logs (Log Analytics), alerts with action groups, Application Insights; feeds Autoscale.

---

## Practice Questions (Self-Check)

1. List four factors that affect the cost of an Azure resource and give an example of each.
2. Why does moving data out of Azure cost money while moving data in generally does not?
3. What is the difference between the Pricing Calculator and the TCO Calculator? Which would a company use first when deciding whether to migrate, and which afterward?
4. A department's budget in Cost Management reaches 100 percent. Are its resources stopped automatically? Explain.
5. Name the three alert types in Cost Management and explain what an action group can add to a budget alert.
6. Explain Azure Reservations, Spot VMs, and Azure Hybrid Benefit, and give a workload suited to each.
7. A VM configuration has a 99.9 percent SLA. How much downtime per year does that allow, and how does placing two VMs in different Availability Zones change the SLA?
8. A web app with a 99.95 percent SLA depends on a database with a 99.99 percent SLA. Calculate the composite SLA. Why is it lower than either individual SLA?
9. Why should a production workload not depend on a service that is in public preview?
10. Compare the Azure Portal, Azure CLI, and Azure PowerShell. When is the Portal a poor choice?
11. Both Azure CLI and Azure PowerShell create a storage account. Does the resulting resource differ? Explain using ARM.
12. What is Azure Cloud Shell, and why does it need a storage account?
13. Write the Azure CLI commands to create a resource group and a storage account and then verify the deployment (Experiment 10).
14. Describe the path of a request through Azure Resource Manager, naming the checks that happen before the resource provider acts.
15. Explain the difference between the Incremental and Complete deployment modes. Which one can delete resources?
16. What does "idempotent" mean for an IaC deployment, and why is it useful?
17. Explain the difference between declarative and imperative approaches, and give one Azure tool for each.
18. What is the relationship between an ARM template and a Bicep file?
19. Explain what Azure Arc does and how it relates to the hybrid cloud deployment model.
20. Distinguish Azure Monitor, Azure Service Health, and Azure Advisor using the scenario of a slow application.

*(Answers to be discussed in class. Practical sessions map to Experiment 8 (Azure Pricing Calculator estimate for a web application) and Experiment 10 (deploy a resource using Azure CLI or Cloud Shell and verify).)*
