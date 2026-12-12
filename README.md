# Awesome-SAAS-Observability-Management

# Top SaaS Observability & Management Ecosystem

**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  
*Focused on SaaS Management Platforms (SMP), Shadow IT Discovery, SaaS Spend & License Optimization, Automated Onboarding/Offboarding, Identity Governance & SaaS Security Posture (SSPM)*  
**Last updated: December 2026**

This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **SaaS Observability & Management**. These systems discover unsanctioned Shadow IT applications, monitor SaaS license utilization and spend, automate employee app provisioning and deprovisioning, audit OAuth grants and permissions (SSPM), and track SaaS renewal lifecycles.

**Examples** include Dynatrace SaaS Management, Zluri, Torii, BetterCloud, Josys, Productiv, Trelica (1Password), Lumos, Rippling App Management, and Okta (the category leaders).

**Open-source emphasis**: Dedicated commercial SaaS Management Platforms (SMPs) rely heavily on proprietary vendor API connectors, so this section is heavily expanded with every major active open-source project for IT asset & software license management, Identity Governance & Administration (IGA), SSO & OAuth app discovery, SaaS API security posture scanners (SSPM), cloud/SaaS SQL ingestion engines, and zero-touch onboarding/offboarding automation — ideal for IT administrators, FinOps/Procurement teams, SecOps engineers, and CIOs.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace SaaS Management & Observability](https://dynatrace.com)**  
  Enterprise observability and SaaS governance platform delivering end-to-end digital experience monitoring, API availability tracking, and Davis AI root-cause analytics across cloud and SaaS estates.

- **[Zluri](https://zluri.com)**  
  Comprehensive SaaS Management Platform (SMP) and Identity Governance solution automating Shadow IT discovery, license optimization, renewal calendars, and zero-touch onboarding/offboarding.

- **[Torii](https://toriihq.com)**  
  Distributed SaaS management platform discovering sanctioned and unsanctioned apps via browser extensions, SSO, and ERP data with no-code license reclamation workflows.

- **[BetterCloud](https://bettercloud.com)**  
  Leading SaaS Operations (SaaSOps) platform automating user lifecycle workflows, file-sharing security policies, and license management across Google Workspace, Microsoft 365, Slack, and Okta.

- **[Josys](https://josys.com)**  
  Unified IT device and SaaS management platform centralizing software license tracking, Shadow IT discovery, employee onboarding/offboarding, and hardware inventory.

- **[Productiv](https://productiv.com)**  
  SaaS Intelligence platform combining feature-level engagement analytics, contract metadata, and AI insights to optimize enterprise software renewals and spend.

- **[Trelica (by 1Password)](https://trelica.com)**  
  SaaS management and access governance solution uniting app discovery, license optimization, vendor risk reviews, and automated provisioning workflows.

- **[Lumos](https://lumos.com)**  
  Autonomous Identity and AppStore platform combining SaaS spend optimization, self-service app request catalogs, and automated user access reviews.

- **[Rippling App Management](https://rippling.com)**  
  Workforce-driven IT and SaaS management suite automating app provisioning, role-based permissions, license assignment, and instant offboarding from HRIS triggers.

- **[Okta (Lifecycle Management & Identity Governance)](https://okta.com)**  
  Enterprise Identity Cloud centralizing SaaS SSO authentication, SCIM user provisioning, OAuth app visibility, and periodic access certifications.

## Open-Source GitHub Projects

- **[Snipe-IT (`grokability/snipe-it`)](https://github.com)**  
  Leading open-source IT Asset Management (ITAM) platform tracking software licenses, seat assignments, expiration/renewal dates, vendor contracts, and employee hardware in one place.

- **[GLPI (`glpi-project/glpi`)](https://github.com)**  
  Enterprise-grade open-source ITSM and IT Asset Management suite featuring software inventory, license compliance auditing, contract management, and self-service request catalogs.

- **[MidPoint (`Evolveum/midpoint`)](https://github.com)**  
  Enterprise open-source Identity Governance and Administration (IGA) platform automating cross-app user provisioning, role-based entitlements, and periodic access reviews.

- **[Apache Syncope (`apache/syncope`)](https://github.com)**  
  Mature Apache top-level open-source identity management and governance system orchestrating user lifecycles, SaaS connectors, and compliance audits.

- **[Keycloak (`keycloak/keycloak`)](https://github.com)**  
  CNCF incubating open-source Identity and Access Management server providing centralized SaaS SSO, active session monitoring, client app inventories, and admin audit logs.

- **[authentik (`goauthentik/authentik`)](https://github.com)**  
  Modern, flexible open-source Identity Provider offering an application launchpad portal, SAML/OIDC/SCIM provisioning, and granular access policies across internal and SaaS tools.

- **[ZITADEL (`zitadel/zitadel`)](https://github.com)**  
  Cloud-native open-source identity infrastructure with immutable event-sourced audit trails, delegated org administration, and OIDC/SAML app governance.

- **[Steampipe (`turbot/steampipe`)](https://github.com)**  
  Open-source zero-ETL SQL query engine enabling IT and security teams to inspect live configurations, users, and permissions across 140+ SaaS and cloud APIs (GitHub, Slack, Okta, AWS, Google Workspace).

- **[CloudQuery (`cloudquery/cloudquery`)](https://github.com)**  
  High-performance open-source ELT framework written in Go that syncs SaaS and cloud configurations into SQL warehouses for continuous license, user, and posture analytics.

- **[Prowler (`prowler-cloud/prowler`)](https://github.com)**  
  Flagship open-source security posture scanner expanding into SaaS Security Posture Management (SSPM) with automated compliance and misconfiguration checks for Microsoft 365 and Google Workspace.

- **[Cartography (`cartography-cncf/cartography`)](https://github.com)**  
  CNCF open-source asset and identity graph tool consolidating SaaS identities (Okta, Google Workspace, GitHub) and cloud resources into Neo4j to visualize access relationships.

- **[osquery (`osquery/osquery`) & Fleet (`fleetdm/fleet`)](https://github.com)**  
  SQL-powered endpoint instrumentation framework and fleet manager used to discover Shadow IT desktop apps, browser extensions, and local SaaS tokens across employee laptops.

- **[Nango (`NangoHQ/nango`)](https://github.com)**  
  Open-source unified OAuth and API integration infrastructure supporting 250+ SaaS providers—ideal for building custom SaaS user sync, license auditing, and provisioning workflows.

- **[n8n (`n8n-io/n8n`)](https://github.com)**  
  Fair-code/open-source workflow automation platform (BetterCloud/Torii workflow alternative) with 400+ SaaS nodes for automating onboarding, license reclamation, and renewal alerts.

- **[CISO Assistant (`intuitem/ciso-assistant-community`)](https://github.com)**  
  Modern open-source GRC platform featuring third-party vendor risk management, SaaS compliance tracking (SOC 2, ISO 27001, GDPR), and periodic access review workflows.

- **[Grist (`gristlabs/grist-core`) & NocoDB (`nocodb/nocodb`)](https://github.com)**  
  Open-source relational databases and Python-powered spreadsheets ideal for building collaborative SaaS spend ledgers, contract renewal trackers, and department chargeback models.

- **[OpenCost (`opencost/opencost`) & Komiser (`tailwarden/komiser`)](https://github.com)**  
  Open-source FinOps and cloud/SaaS asset governance tools providing unified cost visibility, resource tagging, and spend optimization dashboards.

- **[Apache Superset (`apache/superset`) & Metabase (`metabase/metabase`)](https://github.com)**  
  Open-source business intelligence platforms connecting to Steampipe, CloudQuery, or ERP databases to visualize SaaS spend trends, unused seats, and Shadow IT metrics.

- **[Uptime Kuma (`louislam/uptime-kuma`) & Gatus (`TwiN/gatus`)](https://github.com)**  
  Self-hosted open-source availability and synthetic endpoint monitors used to track real-time uptime, API latency, and SLA compliance of critical external SaaS vendors.

- **[Appsmith (`appsmithorg/appsmith`) & Budibase (`Budibase/budibase`)](https://github.com)**  
  Open-source internal tool builders used to assemble Lumos-style self-service employee AppStores, software request portals, and manager approval queues.

### Additional Strong Open-Source Options

- **[iTop (`Combodo/iTop`)](https://github.com)** for an ITIL-compliant open-source CMDB and IT service management system tracking SaaS business services, dependencies, and vendor SLAs.
- **[Ralph (`allegro/ralph`)](https://github.com)** for an open-source asset management and DCIM/CMDB system supporting software license tracking and organizational cost-center mapping.
