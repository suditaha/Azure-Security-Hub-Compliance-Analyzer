# Azure Defender for Cloud Multi-Framework Compliance Analyzer 🛡️💼
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Azure Functions](https://img.shields.io/badge/Azure_Functions-Serverless-0062AD?logo=azure-functions)
![Microsoft Defender](https://img.shields.io/badge/Microsoft_Defender_for_Cloud-0078D4?logo=microsoft)
![SOC 2](https://img.shields.io/badge/Compliance-SOC_2-blue)
![NIST 800--53](https://img.shields.io/badge/Compliance-NIST_800--53-green)
![Bicep](https://img.shields.io/badge/IaC-Bicep-4EAA25)

Welcome to this automated compliance assistant! This project is a serverless GRC (Governance, Risk, and Compliance) auditing and mapping engine designed to make cloud compliance a breeze. It connects directly to Microsoft Defender for Cloud, gathers your active security findings, and maps them directly to **SOC 2** Trust Services Criteria and **NIST 800-53** security controls.

We built this application to help cybersecurity teams, compliance officers, and cloud engineers save time. Instead of manually copying security alerts into giant audit spreadsheets, this tool automatically bridges the gap between raw cloud configurations and framework baselines, generating clear, audit-ready reports in seconds.

---

<img width="686" height="278" alt="Screenshot 2026-07-12 at 6 30 35 PM" src="https://github.com/user-attachments/assets/a27e9b54-fa64-4288-9004-6f0803b56c4a" />

## Features

* 🔍 **Smart Defender Ingestion:** Automatically finds and pulls active "Unhealthy" security assessments from your subscription.
* 🗺️ **Control-Level Mapping:** Translates technical issues (like open ports or missing encryption) into standard compliance clauses for SOC 2 and NIST 800-53.
* 🏷️ **Asset Mapping:** Resolves exact case-sensitive Azure Resource IDs so you can see exactly which VMs or databases are triggering a violation.
* ⚡ **On-Demand Serverless:** Runs as a lightweight Azure Function App (triggered via a simple HTTP call) that scales to zero when idle.
* 📊 **cATO Readiness Tracking:** Compiles overall NIST 800-53 control family statistics to help you monitor your path toward continuous Authorization to Operate.
* 💻 **Local Playground:** Includes an offline CLI runner script so you can test, audit, and play with mappings directly on your computer.
* 📝 **Audit-Ready Outputs:** Generates executive Markdown summaries (`.md`) and granular spreadsheets (`.csv`) for your auditors.

---

## Technologies Used

* **Runtime:** Python 3.10 / 3.14 (Virtual Environment configured)
* **Azure Services (Infrastructure as Code via Bicep):**
  * Azure Functions (Linux Consumption Plan - Y1 SKU)
  * Azure Blob Storage (For function releases and logs)
  * Azure Key Vault (Safe storage for configuration secrets)
  * Log Analytics & Application Insights (Telemetry and health checks)
* **SDKs & Libraries:**
  * `azure-mgmt-security` (To interface with Defender for Cloud)
  * `azure-identity` (For passwordless authentication)
  * `cryptography` & `pydantic` (For secure data parsing)

---

## System Architecture

### Azure Function Deployment

<p align="center">
  <a href="docs/screenshots/azure-function-overview.png">
    <img width="2804" height="1134" alt="image" src="https://github.com/user-attachments/assets/2e451302-4c52-4cb5-a017-b51ced2b656e" />
  </a>
</p>

<p align="center">
  <em>Azure Function App deployed on Linux with both HTTP-triggered and scheduled (timer) compliance analysis workflows.</em>
</p>

---

Here is a simple look at how data flows through the application:

<img width="461" height="588" alt="Screenshot 2026-07-12 at 6 26 49 PM" src="https://github.com/user-attachments/assets/1d627776-e9ef-4b02-a63d-617631555dbe" />


## How It Works

1. **The Trigger:** You start a scan either by running the local Python script on your machine, or by sending an HTTP request (like a `curl` call) to the Azure Function App.
2. **Passwordless Access:** The engine logs in using Azure's secure `DefaultAzureCredential`. Locally it uses your CLI session; in Azure, it uses a System-Assigned Managed Identity.
3. **Fetching the Data:** The tool queries Defender for Cloud to collect active, unhealthy configuration findings.
4. **Running the Mappers:** It processes the findings through our mapping engine, running keyword matching on titles and category patterns to match them to compliance controls.
5. **Compiling Mappings:** It aggregates finding counts, groups them by severity, and attaches framework descriptions.
6. **Generating Reports:** The system outputs the Markdown summary (`compliance_report.md`) and the spreadsheet (`compliance_report.csv`). Locally, these are saved in your workspace; in Azure, they are returned in the HTTP response.

---

## Security

* **System-Assigned Managed Identities:** The application uses passwordless authentication. By avoiding hardcoded Service Principal keys, we eliminate the risk of credential leakage.
* **Principle of Least Privilege:** The application identity is configured with a read-only **Security Reader** role at the subscription level, ensuring it can only read compliance data and cannot modify any cloud resources.
* **Secret-less Config:** Key Vault integrations utilize Managed Identity authorization, ensuring secret strings are never hardcoded, exposed in config files, or committed to version control.
* **Payload Validation:** The API trigger parses inputs using strict casting to protect the backend from parameter injection.
* **OWASP Alignment:** The project uses deterministic JSON mapping rules instead of unbounded LLM loops to translate findings, protecting the application from common prompt injection and tool-misuse vectors.

---

## Key Design Decisions

### Smart Fallback Resource Parsing
Azure's SDK can occasionally return generic `ResourceDetails` models if the resource source data is missing. The engine implements a multi-property lookup chain (`Id` -> `id` -> `ResourceId` -> `resourceId` -> `unknown`) to dynamically recover the absolute resource path, preventing empty fields in your audit spreadsheets.

### Standalone Local Runner
To support rapid development and offline audits, we decoupled the mapping logic from the serverless Function App host. The `run_compliance_report.py` runner script allows you to perform scans on your subscription directly from your local terminal.

### Serverless Infrastructure
Azure Functions Consumption plan is used to host the cloud API. Because compliance audits are typically run on-demand or on a scheduled timer, the serverless structure scales to zero when idle, resulting in near-zero hosting costs.

---

## Project Structure

```
├── README.md                      # Approachable overview and guide
├── GRC_USER_GUIDE.md              # Detailed user guide and architectural details
├── run_compliance_report.py       # Standalone local orchestrator
├── azure_grc_platform/
│   ├── infrastructure/
│   │   ├── main.bicep             # Restored Bicep template (App Service + Functions)
│   │   └── modules/
│   │       └── role_assignments.bicep # Azure RBAC role definitions
│   └── src/
│       ├── host.json              # Azure Functions host configurations
│       ├── requirements.txt       # Python package dependencies
│       ├── function_app.py        # HTTP Trigger routing
│       ├── analyzer.py            # Defender API parser & GRC mapping logic
│       ├── reporter.py            # CSV & Markdown generators
│       ├── mapper_factory.py      # Framework mapping loader
│       ├── utils.py               # Time formats and resource parsers
│       └── mappers/
│           ├── framework_mapper.py # Base class for framework translations
│           ├── nist_mapper.py     # NIST 800-53 mapping definitions
│           └── soc2_mapper.py     # SOC 2 mapping definitions
└── grc-reports/                   # Local output directory (CSV + Markdown)
```

---

## Installation

### Prerequisites
* Python 3.10 (Recommended)
* Azure CLI (`az`) installed on your computer

### Setup Steps
1. Navigate to the project directory:
   ```bash
   cd Azure_security-hub-compliance-analyzer-main
   ```
2. Set up and activate a Python virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```
3. Install the requirements:
   ```bash
   pip install -r azure_grc_platform/src/requirements.txt
   ```
4. Log in to your Azure account:
   ```bash
   az login
   az account set --subscription <your-subscription-id>
   ```

---

## Usage

### Local Command Line
Trigger the compliance analyzer locally:
```bash
python3 run_compliance_report.py
```
Check the newly generated files inside `./grc-reports/`:
* `compliance_report.md`: Open in a Markdown viewer.
* `compliance_report.csv`: Open in Excel or Numbers.

### Azure API Trigger
Trigger the live, serverless API from your terminal (replace with your values):
```bash
curl -i "https://<your-func-app>.azurewebsites.net/api/analyze?hours=24&code=<your-function-key>"
```

---

## Future Improvements

* 🔔 **Alert-Driven Scans:** Connect the function to Event Grid to trigger compliance checks immediately when a new high-severity alert is raised.
* 🌐 **Multi-Subscription Auditing:** Extend the engine to loop across an entire Azure Management Group to generate unified tenant-wide reports.
* 🛠️ **Remediation Script Generation:** Enhance the mappers to return pre-configured Azure CLI or Bicep snippets, allowing GRC professionals to hand mitigation code over to DevOps teams immediately.

---

## Skills Demonstrated

* **GRC System Design:** Creating automated, schema-driven translation engines to map cloud configurations to regulatory frameworks.
* **Identity and Access Management:** Configuring passwordless authentication using System-Assigned Managed Identities and Azure RBAC roles.
* **Python Engineering:** Refactoring Python code paths to support both local CLI running and serverless Azure Function execution.
* **Cloud Security Architecture:** Deploying secure, scalable cloud infrastructure using Bicep templates.
* **Technical Writing:** Creating friendly, clear, and comprehensive documentation to explain complex cloud workflows.
