<div align="center">

![Zaytouna — Sourcing & Tender Management](docs/readme/hero.svg)

**A connected procurement journey. From the first request to the final award.**

A role-based sourcing platform for Zaytouna Olive Oil Co., bringing departments, suppliers, evaluators and decision-makers into one structured tender cycle.

[![.NET 10](https://img.shields.io/badge/.NET-10-17402A?style=flat-square&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/download/dotnet/10.0)
[![ASP.NET Core MVC](https://img.shields.io/badge/ASP.NET_Core-MVC-17402A?style=flat-square)](#technology)
[![SQL Server](https://img.shields.io/badge/Database-SQL_Server-17402A?style=flat-square)](#getting-started)
[![Local AI](https://img.shields.io/badge/Local_AI-Ollama-4E6B2F?style=flat-square)](#local-ai)
[![Academic Project](https://img.shields.io/badge/Academic-Project-F0E4C2?style=flat-square&labelColor=10261A)](#project-and-license)

[Explore the demo](https://abdallahmdalalg-001-site1.itempurl.com/) · [Get started](#getting-started) · [Explore the workflow](#the-tender-journey) · [Project board](https://trello.com/b/02vDIF0Q/stms)

<sub>زيتونة · نظام إدارة التوريد والعطاءات</sub>

</div>

---

## Overview

Procurement moves through many hands. Zaytouna connects those handoffs: a department submits a purchase request, an officer prepares the tender, suppliers submit offers, committees evaluate and approve, and the winning supplier receives the final result.

Each workspace reflects its user's responsibilities. Tender progress, action counts, notifications and clarification threads help participants see what has happened and what needs attention next.

<table>
<tr>
<td width="33%" valign="top">

**01 · Coordinate**<br>
Move purchase requests, tender documents and supplier invitations through a shared process.

</td>
<td width="33%" valign="top">

**02 · Evaluate**<br>
Review compliance, agree evaluation weights and compare technical and financial results.

</td>
<td width="33%" valign="top">

**03 · Decide**<br>
Collect approvals, record committee votes and communicate the final award.

</td>
</tr>
</table>

**Explore** · [Capabilities](#capabilities) · [Workflow](#the-tender-journey) · [Workspaces](#workspaces) · [Technology](#technology) · [Setup](#getting-started) · [AI](#local-ai) · [Configuration](#configuration) · [Checks](#development-checks) · [Documentation](#documentation)

## Capabilities

| Area | What the platform supports |
| :--- | :--- |
| **Request management** | Department purchase requests, submission, review and conversion into tender drafts. |
| **Tender preparation** | Dates, terms, documents, supplier invitations and pre-publication weight review. |
| **Supplier portal** | Registration documents, invitation responses, offer submission, sample images, warranties and offer reports. |
| **Evaluation** | Compliance review, technical and financial weights, bid selection and manager/department acceptance. |
| **Final governance** | Top Committee voting, return-for-review decisions, video meetings and decision history. |
| **Communication** | Clarifications, messages and a shared notifications page with search and filters. |
| **Reporting** | Tender PDFs, QR-linked reports, Excel exports and CSV exports in supported workspaces. |
| **AI assistance** | Optional local chat, document retrieval and explanations of code-calculated bid rankings. |
| **Access and traceability** | ASP.NET Core Identity, role checks, two-factor authentication, biometric sign-in, private uploads and an audit log. |

<details>
<summary><strong>A closer look at supplier offers</strong></summary>

- Attach up to **eight sample images**: JPG, PNG or WebP, up to **3 MB each**, within the **30 MB** submission limit.
- New offers use **16% tax on the rounded line-item subtotal**. Fees, shipping, installation and maintenance are added separately; existing offers retain recorded values.
- Record bank guarantees, legal warranties or standard product/service warranties. Bank guarantees require a positive amount and a PDF of up to **5 MB**.
- Generate a **demonstration guarantee** with a QR-linked verification simulation. It uses the fictional **STMS Demo Bank** identity and has no financial or legal value.
- Keep offer extras in private `App_Data/OfferExtras` storage, with staff access subject to bid-opening restrictions.

</details>

## The tender journey

```mermaid
flowchart LR
    A["01 · Request"] --> B["02 · Prepare"]
    B --> C["03 · Agree weights"]
    C --> D["04 · Publish & bid"]
    D --> E["05 · Compliance"]
    E --> F["06 · Evaluate"]
    F --> G["07 · Approve & vote"]
    G --> H["08 · Announce result"]
    classDef stage fill:#FFFCF3,stroke:#4E6B2F,color:#17402A;
    classDef finish fill:#17402A,stroke:#17402A,color:#FBF3DF;
    class A,B,C,D,E,F,G stage;
    class H finish;
```

| Stage | Handoff |
| :--- | :--- |
| **Request** | A department requester submits a purchase request. |
| **Prepare** | The officer accepts the request, creates the tender draft, sets terms and dates, and invites suppliers. |
| **Agree weights** | Technical and financial members submit the evaluation weight split before publication. |
| **Publish & bid** | The officer publishes; invited suppliers accept and submit offers before the deadline. |
| **Compliance** | The officer closes bidding, reviews compliance and forwards the tender for evaluation. |
| **Evaluate** | Technical and financial representatives choose the same bid; the manager and department representative accept it. |
| **Approve & vote** | The officer forwards the report, the manager approves, the Top Committee votes, and the manager forwards the decision. |
| **Announce** | The officer announces the result and the winning supplier is notified. |

> **Human decisions remain central.** AI can explain and assist; it does not award tenders. A Top Committee return sends the tender back for review, while approval follows the committee voting rules.

## Workspaces

| Role | Responsibility |
| :--- | :--- |
| **Administrator** | Manage users, departments and categories; verify and approve suppliers. |
| **Department Requester** | Create and submit purchase requests. |
| **Department Representative** | Represent the requesting department during evaluation and acceptance. |
| **Sourcing Officer** | Prepare and publish tenders, review compliance, forward reports and announce results. |
| **Technical Representative** | Agree evaluation weights and select the preferred bid. |
| **Financial Representative** | Agree evaluation weights and select the preferred bid. |
| **Sourcing Manager** | Accept selections, approve reports and forward committee decisions. |
| **Top Committee** | Review the proposed award and record the final vote. |
| **Supplier** | Register, respond to invitations and submit offers. |

## Technology

| Layer | Tools |
| :--- | :--- |
| **Application** | C# · .NET 10 · ASP.NET Core MVC · Razor |
| **Data** | Entity Framework Core · SQL Server |
| **Identity** | ASP.NET Core Identity · role-based authorization |
| **Interface** | Bootstrap · JavaScript · workspace-specific styles |
| **Documents** | QuestPDF · ClosedXML · QRCoder · PdfPig |
| **Meetings** | Jitsi integration |
| **Optional intelligence** | Ollama · `qwen2.5:7b` · `nomic-embed-text` for document retrieval |

## Getting started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0).
- A running **SQL Server** instance with permission to create/update the database. The default connection uses Windows integrated authentication against `localhost`.
- **Entity Framework CLI 10.x**. The setup below pins it to the project's EF Core SQL Server version.
- Optional: [Ollama](https://ollama.com/) for AI features.

### 1. Clone and enter the application directory

```powershell
git clone https://github.com/STMS7/Sourcing-Tender-Management-System.git
cd Sourcing-Tender-Management-System
cd Sourcing-Tender-Management-System/Sourcing-Tender-Management-System
dotnet restore
```

You should now be beside `Program.cs` and `Sourcing-Tender-Management-System.csproj`. The repository contains two nested application folders with the same name.

### 2. Configure your database

Override `ConnectionStrings:DefaultConnection` using user secrets:

```powershell
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;Database=aspnet-Sourcing_Tender_Management_System;Trusted_Connection=True;MultipleActiveResultSets=true;TrustServerCertificate=True"
```

For Windows LocalDB, replace `Server=localhost` with `Server=(localdb)\MSSQLLocalDB`. Adapt authentication if your server uses SQL credentials.

### 3. Apply migrations

If `dotnet ef` is not installed:

```powershell
dotnet tool install --global dotnet-ef --version 10.0.12
```

If already installed, verify compatibility with EF Core 10. Apply the schema using the Development environment so EF reads your user secrets:

```powershell
dotnet ef database update -- --environment Development
```

### 4. Bootstrap the first administrator

```powershell
dotnet user-secrets set "AdminBootstrap:Email" "admin@example.com"
dotnet user-secrets set "AdminBootstrap:Password" "<your-strong-unique-password>"
dotnet user-secrets set "AdminBootstrap:FullName" "System Administrator"
```

Replace the password placeholder. Startup creates the first administrator only when none exists; migrations must already have created the `Admin` role.

### 5. Start the application

```powershell
dotnet dev-certs https --trust
dotnet run --launch-profile https --urls "https://localhost:7288;http://localhost:5192"
```

Open **[https://localhost:7288](https://localhost:7288)** and sign in with the administrator account. Explicit URLs override the additional hosted address in the checked-in launch profile for local development.

**First walkthrough:** create departments and categories → create staff accounts → register and approve a supplier → submit a department request → follow the tender journey.

## Local AI

The AI features use a local Ollama service. Procurement decisions remain with authorized users.

| Feature | How it works |
| :--- | :--- |
| **Staff assistant** | The model selects approved tools. C# checks permissions, retrieves data and calculates results; the model adds a summary. Suppliers cannot use this assistant. |
| **Bid analysis** | C# calculates rankings from technical and financial weights. The model explains the ranking without changing it. |
| **Document retrieval** | PDF retrieval uses local embeddings and identifies the source file and page. Access depends on the user's role. |

```powershell
ollama pull qwen2.5:7b
ollama pull nomic-embed-text
```

Keep Ollama running at `http://localhost:11434`. The second model is needed for document retrieval. See the [technical summary](AI-TECHNICAL-SUMMARY.md) for routing, scoring, permissions and limitations.

<details>
<summary><strong>Configuration and practical limits</strong></summary>

- `Ollama:Enabled` controls the optional bid-analysis integration. The separate staff chat also needs a reachable Ollama service; this flag is not a universal AI switch.
- Rankings are calculated in C#; currencies are **not converted** automatically.
- Model routing and generated wording can be wrong. Check the underlying records and reports.
- Documented chat limitations include evaluator access beyond assigned tenders, no per-user rate limit and no AI-question audit log.
- If Ollama is unavailable, staff chat reports an error; the core procurement workflow remains available.

</details>

## Configuration

Use **user secrets** for local overrides. Deployment environment variables use `__` between segments, for example `ConnectionStrings__DefaultConnection`.

| Setting | Purpose |
| :--- | :--- |
| `ConnectionStrings:DefaultConnection` | SQL Server connection string. |
| `AdminBootstrap:Email`, `Password`, `FullName` | First administrator setup. |
| `Ollama:Enabled`, `BaseUrl`, `Model` | Bid-analysis integration and model settings. |
| `Ollama:TimeoutSeconds`, `ContextTokens`, `Temperature` | Model request and generation settings. |
| `Meetings:Domain` | Video meeting host; defaults to `meet.jit.si`. |
| `StaffNetwork:AllowedIpRanges` | Staff network rules; Development allows IPv4/IPv6 loopback by default. |
| `SupplierPortal:AllowPendingInDevelopment` | Development-only supplier testing flag. Use `false` when testing approval requirements. |
| `GoogleMaps:*` | Map credentials and location settings. |

## Repository map

```text
Sourcing-Tender-Management-System/
├── README.md
├── AI-TECHNICAL-SUMMARY.md
├── Sourcing-Tender-Management-System/
│   ├── Sourcing-Tender-Management-System.slnx
│   └── Sourcing-Tender-Management-System/
│       ├── Controllers/       # Workspace endpoints
│       ├── Models/            # Entities and view models
│       ├── Data/              # DbContext, migrations and bootstrap
│       ├── Services/          # Workflow, scoring, AI and reporting
│       ├── Views/             # Razor views and shared layouts
│       ├── Areas/Identity/    # Account and authentication pages
│       ├── wwwroot/           # Public styles, scripts and media
│       └── Program.cs         # Services and HTTP pipeline
├── docs/                      # Workflow, brand and implementation guides
├── figma/                     # HTML design references
├── sample-documents/          # Example procurement PDFs
├── tests/                     # Feature checks and browser scripts
├── tools/                     # Supporting utilities
└── DBsourcing/                # Database assets
```

Private uploaded files are stored under the application's `App_Data/` directory at runtime.

## Development checks

Run these commands **from the repository root**, rather than the application directory used during setup:

```powershell
dotnet build Sourcing-Tender-Management-System/Sourcing-Tender-Management-System/Sourcing-Tender-Management-System.csproj
dotnet run --project tests/BidScoring.Checks/BidScoring.Checks.csproj
```

Additional integration checks need their database prerequisites:

```powershell
dotnet run --project tests/OfferExtras.Checks/OfferExtras.Checks.csproj
dotnet run --project tests/AiIntelligence.Checks/AiIntelligence.Checks.csproj
```

Offer extras checks create and remove a disposable database on local SQL Server and temporary upload storage. AI checks use a disposable **Windows LocalDB** database. Add `-- router` to the AI command for real-model routing checks while Ollama and the model are available.

Other check projects cover department sourcing, sourcing officers, evaluation committees and workspace navigation; inspect each project's prerequisites before running it.

## Documentation

| Guide | Start here for… |
| :--- | :--- |
| [Sourcing cycle](docs/sourcing-cycle-guide.md) | Process stages and handoffs. |
| [Sourcing officer](docs/sourcing-officer.md) | Officer responsibilities and workflow. |
| [Integration contract](docs/sourcing-integration-contract.md) | Workflow integration details. |
| [Workspace navigation](docs/workspace-navigation.md) | Navigation across workspaces. |
| [AI technical summary](AI-TECHNICAL-SUMMARY.md) | Architecture, permissions, scoring and limitations. |
| [Brand reference](docs/zaytouna-brand.md) | Palette, typography and identity. |
| [Sample documents](sample-documents/) | Tender terms, procurement policy and a technical offer. |

## Project and license

Developed by the **STMS project team** as an academic project for Zaytouna's sourcing and tender management workflow.

**All rights reserved by the project team.** No open-source license is included in this repository. Third-party dependencies retain their respective licenses.

---

<div align="center">

**ZAYTOUNA**<br>
<sub>Connected requests. Structured evaluation. Documented decisions.</sub>

[Back to top](#readme)

</div>
