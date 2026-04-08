# Procore Analytics 2.0: Getting Started Overview

This overview is based on Procore Support documentation from `v2.support.procore.com`, centered on:
- **Getting Started With Analytics 2.0**
- **About Analytics 2.0**
- **Analytics Company Tutorials** (Power BI, Databricks, credentials, data explorer, migration, and operations)

---

## 1) What is Procore Analytics 2.0?

Procore Analytics 2.0 is Procore's modern analytics and data-sharing framework for exposing Procore data to reporting and data platforms.  
At its core is the **Analytics Cloud Connector**, which uses the **Delta Sharing** open protocol.

In practical terms, Analytics 2.0 lets companies:
- Access Procore data in BI tools like **Power BI** and **Tableau**
- Connect data to platforms such as **Databricks**, **Snowflake**, **Amazon S3**, **Azure**, and **SQL Server**
- Build automated/programmatic pipelines using Python/Spark and other connectors
- Use prebuilt guidance and code to reduce setup complexity

### Value proposition from the docs

Procore frames Analytics 2.0 around three pillars:
1. **User-friendly experience** (guided onboarding, integrated in Procore, self-service administration)
2. **All your data** (broad data availability, purpose-built reporting model, cloud sharing, bulk extract patterns)
3. **Business intelligence included** (Power BI report content, KPIs/measures, and predictive/intelligence-oriented fields)

---

## 2) Who uses it?

The docs repeatedly point to usage by both business stakeholders and technical users. Typical user groups:

### A) Procore company admins / Analytics admins
- Enable and administer Analytics access at the company level
- Generate and rotate credentials/tokens
- Configure settings (for example, custom budget/forecast views for data sync)

### B) BI and data professionals
- Connect data sources in **Power BI Desktop**
- Set up **Databricks** sharing identifiers/catalogs
- Use scripts (Python/PySpark/SSIS patterns) to move data into storage or databases
- Migrate and maintain existing reports as schemas evolve

### C) Report owners and analytics consumers
- Download prebuilt/out-of-the-box Analytics reports
- Upload and schedule refreshes in Power BI Service
- Consume dashboards and insights for project performance and operations

### D) Security/governance stakeholders
- Implement row-level security (RLS) so users only see project data they are authorized to view
- Manage privacy settings and service refresh monitoring

---

## 3) Key workflows (end-to-end)

Below are the key workflows implied by "Getting Started" and companion tutorials.

## Workflow 1: Initial enablement and access
1. Confirm your organization has the Analytics tool enabled at company level.
2. Ensure the user generating credentials has **Admin** access to Analytics.
3. Contact Procore point of contact / Analytics Support when onboarding assistance is needed.

## Workflow 2: Generate credentials (critical first step)
Procore supports two credential paths:
- **Databricks direct connection** (sharing identifier)
- **Delta Share Token** (token with expiration)

Important operational behavior documented by Procore:
- Token details should be copied immediately; Procore does not retain them for user retrieval.
- Token display can disappear after one hour or if you leave the page.
- Initial data visibility can take up to ~24 hours; avoid regenerating token during this processing window.

## Workflow 3: Connect data to Power BI Desktop
1. Open Power BI Desktop and use the **Delta Sharing** connector.
2. Enter Delta Sharing server URL and bearer token.
3. Select/load required tables (initial load can be long for large accounts).
4. Use either:
   - New connection flow, or
   - Existing template flow (edit credentials and refresh)

This is one of the most common "getting started" paths in the docs.

## Workflow 4: Publish and operate in Power BI Service
1. Upload report/model to a workspace.
2. Configure data source credentials (token as key).
3. Set privacy level and refresh schedule.
4. Validate successful refresh and troubleshoot warnings.
5. Repeat per report as needed.

## Workflow 5: Connect to Databricks and/or custom pipelines
1. In Databricks, gather sharing identifier.
2. Add identifier in Procore profile Analytics settings.
3. Wait for provider visibility; create shared catalog.
4. Query/use shared tables in Databricks.

For more custom data engineering needs, docs also describe:
- Config-based script approach (`config.share`, `config.yaml`)
- Python/PySpark-based ingestion patterns to ADLS or SQL Server
- "Bring your own method" via open Delta Sharing protocol

## Workflow 6: Govern, customize, and maintain
After initial connectivity, teams commonly:
- Use **Data Explorer** as a live data dictionary (table/field discovery, metadata)
- Add **custom budget/forecast views** so specific financial tables populate
- Configure **RLS** in Power BI (including table relationships + DAX role filters)
- Migrate legacy reports to Analytics 2.0 connector patterns
- Handle schema-change refresh issues by refreshing in Power BI Desktop and republishing
- Tune row limits when datasets exceed Power BI's default Delta Sharing pull size
- Handle non-US data zone parameterization and credentials setup

---

## 4) Most common tasks (from docs and tutorial emphasis)

The tutorial catalog and process guides suggest these are the highest-frequency tasks:

1. **Generate or renew access credentials**
   - Usually the first blocker for new setups.

2. **Connect Power BI to Procore data**
   - New data source setup, template reconnection, token updates.

3. **Download and deploy Analytics report templates**
   - Download from Procore Analytics tool, then upload to Power BI Service.

4. **Configure scheduled refresh and monitor failures**
   - Including fixing refresh breaks after upstream schema/database changes.

5. **Browse schema in Data Explorer**
   - Identify correct tables/fields when building or modifying reports.

6. **Set row-level security**
   - Ensure project-level access control in published reports.

7. **Customize financial reporting views**
   - Select budget and advanced forecasting views for synchronized tables.

8. **Handle growth/performance settings**
   - Increase row limit for large datasets and refresh after changes.

9. **Migrate legacy reports to Analytics 2.0**
   - Repoint queries to Delta Sharing sources and updated table/column names.

10. **Set up region-specific (non-US) report parameters**
    - Update Delta Share URL and credentials across desktop/service as needed.

---

## Quick orientation for a new team

If you are starting from zero, the docs imply this practical sequence:
1. Confirm Analytics enablement + admin permissions.
2. Generate credentials (token or Databricks ID).
3. Connect in Power BI Desktop (or Databricks).
4. Load required tables / open templates.
5. Publish to Power BI Service.
6. Configure refresh + credentials + security (RLS).
7. Use Data Explorer and customization tutorials for ongoing enhancement.

---

## Source pages reviewed

- https://v2.support.procore.com/process-guides/getting-started-with-analytics/
- https://v2.support.procore.com/process-guides/about-analytics/
- https://v2.support.procore.com/faq-how-do-i-get-started-with-procore-analytics/
- https://v2.support.procore.com/product-manuals/analytics-company/tutorials
- https://v2.support.procore.com/product-manuals/analytics-company/tutorials/generate-access-credentials/
- https://v2.support.procore.com/product-manuals/analytics-company/tutorials/connect-to-power-bi-desktop/
- https://v2.support.procore.com/product-manuals/analytics-company/tutorials/connect-your-procore-data-to-your-databricks-workspace/
- https://v2.support.procore.com/product-manuals/analytics-company/tutorials/about-data-explorer/
- https://v2.support.procore.com/product-manuals/analytics-company/tutorials/download-an-analytics-report/
- https://v2.support.procore.com/product-manuals/analytics-company/tutorials/upload-reports-to-the-power-bi-service/
- https://v2.support.procore.com/product-manuals/analytics-company/tutorials/add-custom-views-for-analytics/
- https://v2.support.procore.com/product-manuals/analytics-company/tutorials/migrate-an-existing-report-to-analytics/
- https://v2.support.procore.com/product-manuals/analytics-company/tutorials/set-up-row-level-security-for-analytics-2.0/
- https://v2.support.procore.com/product-manuals/analytics-company/tutorials/resolve-power-bi-service-refresh-errors-caused-by-database-updates/
- https://v2.support.procore.com/product-manuals/analytics-company/tutorials/connect-analytics-reports-for-non-us-data-zones/
- https://v2.support.procore.com/product-manuals/analytics-company/tutorials/update-the-row-limit-for-delta-sharing-in-power-bi-desktop/
