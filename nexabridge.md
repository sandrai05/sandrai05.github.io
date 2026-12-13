---
layout: default
title: NexaBridge Financial
---

<style>
.nb-split {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 24px;
    margin: 24px 0;
}

.nb-split > div {
    flex: 1 1 260px;
    min-width: 0;
}

.nb-image {
    width: 100%;
    height: auto;
    border-radius: 10px;
}

.nb-grid {
    display: grid;
    gap: 15px;
    margin: 24px 0;
}

.nb-grid-4 {
    grid-template-columns: repeat(4, minmax(0, 1fr));
}

.nb-grid-3 {
    grid-template-columns: repeat(3, minmax(0, 1fr));
}

.nb-grid-auto {
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
}

.nb-stat {
    background: #092f43;
    color: #ffffff;
    padding: 22px 15px;
    border-radius: 10px;
    text-align: center;
    border-bottom: 4px solid #28b8bd;
}

.nb-stat strong {
    display: block;
    font-size: 27px;
    color: #79e3e6;
}

.nb-stat span {
    font-size: 14px;
    color: #e6eef2;
}

.nb-card {
    background: #f5f8fa;
    color: #243746;
    padding: 20px;
    border: 1px solid #dce5eb;
    border-radius: 10px;
    height: 100%;
    box-sizing: border-box;
}

.nb-card h3 {
    color: #092f43;
    margin-top: 0;
}

.nb-card p:last-child {
    margin-bottom: 0;
}

.nb-project-number {
    font-size: 13px;
    font-weight: bold;
    letter-spacing: 1.5px;
    color: #087e85;
}

.nb-caption {
    text-align: center;
    font-size: 13px;
    color: inherit;
    opacity: 0.8;
    margin: 8px 0 24px;
}

.nb-tag {
    display: inline-block;
    background: #e9f4f5;
    color: #075b63;
    border: 1px solid #bddde0;
    padding: 6px 12px;
    margin: 4px 2px;
    border-radius: 5px;
    font-size: 13px;
    font-weight: 600;
}

.nb-layer {
    padding: 20px;
    border-radius: 10px;
    color: #243746;
    height: 100%;
    box-sizing: border-box;
}

.nb-layer h3 {
    margin-top: 0;
    color: inherit;
}

.nb-bronze {
    background: #f5e5d8;
    border-top: 5px solid #b87333;
}

.nb-silver {
    background: #e8edf2;
    border-top: 5px solid #8395a7;
}

.nb-gold {
    background: #fff4d2;
    border-top: 5px solid #c69b35;
}

.nb-callout {
    background: #eaf5f6;
    color: #163c49;
    border-left: 5px solid #0b929a;
    padding: 20px;
    border-radius: 0 8px 8px 0;
    margin: 24px 0;
}

.nb-callout h3 {
    color: #092f43;
    margin-top: 0;
}

.nb-status {
    display: inline-block;
    font-size: 12px;
    font-weight: bold;
    padding: 5px 12px;
    border-radius: 15px;
    background: #fff1ce;
    color: #8a6200;
}

.nb-footer {
    margin-top: 35px;
    padding: 20px 0;
    border-top: 1px solid #dce5eb;
}

.nb-summary {
    max-width: 850px;
    margin: 24px auto;
}

.nb-navigation {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin: 20px 0;
}

.nb-navigation a {
    display: inline-block;
    background: #e9f4f5;
    color: #075b63;
    padding: 8px 14px;
    border: 1px solid #bddde0;
    border-radius: 6px;
    text-decoration: none;
    font-size: 13px;
    font-weight: 600;
}

.nb-navigation a:hover {
    background: #092f43;
    color: #ffffff;
}

.nb-hero {
    background: #092f43;
    color: #ffffff;
    border-radius: 12px;
    padding: 28px;
    margin-bottom: 24px;
    border-bottom: 5px solid #28b8bd;
}

.nb-hero h1,
.nb-hero h2 {
    color: #ffffff;
    border: none;
    margin-top: 0;
}

.nb-hero p {
    color: #dceef2;
}

.nb-explore {
    border: 1px solid #dce5eb;
    border-left: 4px solid #087e85;
    border-radius: 8px;
    padding: 18px;
    margin: 12px 0;
}

.nb-explore h3 {
    margin-top: 0;
    margin-bottom: 8px;
}

.nb-explore p {
    margin-bottom: 0;
}

.nb-table-wrap {
    margin: 20px 0 28px;
    overflow-x: auto;
}

.nb-table {
    width: 100%;
    border-collapse: collapse;
    table-layout: fixed;
}

.nb-table th,
.nb-table td {
    border: 1px solid #dce5eb;
    padding: 14px 16px;
    vertical-align: top;
    text-align: left;
}

.nb-table th {
    background: #f5f8fa;
    color: #092f43;
    font-weight: 700;
}

.nb-table td strong {
    color: #092f43;
}

@media screen and (max-width: 900px) {
    .nb-grid-4 {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    .nb-grid-3 {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }
}

@media screen and (max-width: 600px) {
    .nb-split {
        flex-direction: column;
    }

    .nb-split > div {
        flex: 1 1 auto;
        width: 100%;
    }

    .nb-card,
    .nb-layer {
        padding: 15px;
    }

    .nb-hero {
        padding: 20px;
    }

    .nb-grid-4,
    .nb-grid-3,
    .nb-grid-auto {
        grid-template-columns: 1fr;
    }

    .nb-stat {
        padding: 16px 10px;
    }

    .nb-stat strong {
        font-size: 22px;
    }

    .nb-table {
        table-layout: auto;
    }
}
</style>

<!-- ======================================== -->
<!-- HERO SECTION                             -->
<!-- ======================================== -->

<div class="nb-hero">
    <h1>NexaBridge Financial</h1>
    <h2>End-to-End Financial Services Data Ecosystem</h2>
    <p>
        An integrated financial services data project spanning
        data engineering, analytics engineering, business
        intelligence, statistical modelling, predictive
        analytics and workflow automation.
    </p>
    <p>
        Personal Capstone | Data Science & Analytics |
        University of Calgary
    </p>
    <span class="nb-status">IN PROGRESS</span>
</div>

<div class="nb-navigation">
    <a href="#project-overview">Overview</a>
    <a href="#company-background">Company</a>
    <a href="#business-context">Business Context</a>
    <a href="#project-objectives">Objectives</a>
    <a href="#solution-architecture">Architecture</a>
    <a href="#project-scope">Project Scope</a>
    <a href="#technology-stack">Technologies</a>
    <a href="#explore-the-project">Explore the Project</a>
</div>

---

<!-- ======================================== -->
<!-- PROJECT OVERVIEW                         -->
<!-- ======================================== -->

## Project Overview

This personal capstone consolidates the knowledge and technical competencies developed during the first semester of my Master of Data Science and Analytics program at the University of Calgary.

The project brings together working with data and visualization, statistical data analysis, statistical modelling, and working with data at scale within a practical, industry-oriented environment.

The project establishes an interconnected data ecosystem in which the outputs of one functional area serve as inputs for another.

The implementation spans data engineering, analytics engineering, business intelligence, data science and workflow automation, covering the end-to-end data lifecycle from operational data collection to business insights and predictive analytics.

<div class="nb-grid nb-grid-4">
    <div class="nb-stat">
        <strong>4</strong>
        <span>Interconnected Technical Projects</span>
    </div>
    <div class="nb-stat">
        <strong>3</strong>
        <span>Primary Data Source Types</span>
    </div>
    <div class="nb-stat">
        <strong>10</strong>
        <span>Business Departments</span>
    </div>
    <div class="nb-stat">
        <strong>24</strong>
        <span>Months of Simulated Activity</span>
    </div>
</div>

### Project at a Glance

<div class="nb-table-wrap">
    <table class="nb-table">
        <thead>
            <tr>
                <th style="width: 28%;">Attribute</th>
                <th>Details</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td><strong>Industry</strong></td>
                <td>Financial Services &amp; FinTech</td>
            </tr>
            <tr>
                <td><strong>Project Type</strong></td>
                <td>Personal Capstone</td>
            </tr>
            <tr>
                <td><strong>Academic Program</strong></td>
                <td>Master of Data Science and Analytics</td>
            </tr>
            <tr>
                <td><strong>Specialization</strong></td>
                <td>Data Science</td>
            </tr>
            <tr>
                <td><strong>Implementation</strong></td>
                <td>End-to-End Data Ecosystem</td>
            </tr>
            <tr>
                <td><strong>Data Sources</strong></td>
                <td>Relational Databases, REST APIs and Files</td>
            </tr>
            <tr>
                <td><strong>Data Classification</strong></td>
                <td>Synthetic Business Data</td>
            </tr>
            <tr>
                <td><strong>Project Start</strong></td>
                <td>December 2026</td>
            </tr>
        </tbody>
    </table>
</div>

---

<!-- ======================================== -->
<!-- COMPANY BACKGROUND                       -->
<!-- ======================================== -->

## Company Background

<div class="nb-split">
    <div>
        <p>
            NexaBridge Financial is a fictional Canadian financial
            technology company specializing in digital payment
            processing, merchant services and consumer lending.
        </p>
        <p>
            The company facilitates financial transactions between
            consumers and merchants, provides installment-based
            financing, and generates revenue through transaction
            processing fees, merchant service fees and lending interest.
        </p>
        <p>
            Its business model generates financial, operational
            and customer data across multiple systems, creating
            opportunities for integrated analytics and
            data-driven decision-making.
        </p>
    </div>
    <div>
        <img class="nb-image"
             src="https://raw.githubusercontent.com/sandrai05/sandrai05.github.io/main/assets/nexabridge_images/Connected%20Fintech%20Ecosystem.png"
             alt="NexaBridge digital payments, merchant services and consumer lending ecosystem"
             loading="lazy">
    </div>
</div>

### Company at a Glance

The following figures describe the target scale of the business scenario; implementation volumes are determined by the project scope and available infrastructure.

<div class="nb-grid nb-grid-4">
    <div class="nb-stat">
        <strong>50,000</strong>
        <span>Customers</span>
    </div>
    <div class="nb-stat">
        <strong>2,500</strong>
        <span>Merchant Accounts</span>
    </div>
    <div class="nb-stat">
        <strong>1M+</strong>
        <span>Payment Transactions</span>
    </div>
    <div class="nb-stat">
        <strong>100,000</strong>
        <span>Consumer Loans</span>
    </div>
    <div class="nb-stat">
        <strong>800,000+</strong>
        <span>Loan Repayment Records</span>
    </div>
    <div class="nb-stat">
        <strong>75,000</strong>
        <span>Customer Support Tickets</span>
    </div>
    <div class="nb-stat">
        <strong>250</strong>
        <span>Marketing Campaigns</span>
    </div>
    <div class="nb-stat">
        <strong>24 Months</strong>
        <span>Historical Business Activity</span>
    </div>
</div>

---

<!-- ======================================== -->
<!-- BUSINESS CONTEXT                         -->
<!-- ======================================== -->

## Business Context

<div class="nb-split">
    <div>
        <img class="nb-image"
             src="https://raw.githubusercontent.com/sandrai05/sandrai05.github.io/main/assets/nexabridge_images/Fintech%20Data%20Ecosystem%20Hub.png"
             alt="Interconnected business departments supported by a centralized data ecosystem"
             loading="lazy">
    </div>
    <div>
        <p>
            Following a period of rapid expansion, NexaBridge
            Financial faces increasing challenges associated
            with fragmented data sources, manual reporting
            processes, inconsistent business metrics and
            limited predictive capabilities.
        </p>
        <p>
            These challenges affect multiple functional areas
            across the organization, creating a need for
            integrated and reliable data infrastructure.
        </p>
        <p>
            A centralized analytical ecosystem provides the
            foundation for addressing these challenges and
            improving collaboration across departments.
        </p>
    </div>
</div>

### Departmental Business Challenges

These challenges describe the broader organization. The current capstone addresses the selected analytical domains defined in the Project Scope section.

<div class="nb-table-wrap">
    <table class="nb-table">
        <thead>
            <tr>
                <th style="width: 26%;">Department</th>
                <th>Business Challenge</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td><strong>Finance</strong></td>
                <td>Revenue reporting, reconciliation and profitability analysis</td>
            </tr>
            <tr>
                <td><strong>Risk Management</strong></td>
                <td>Loan delinquency monitoring and predictive risk assessment</td>
            </tr>
            <tr>
                <td><strong>Operations</strong></td>
                <td>Transaction failures, processing performance and operational efficiency</td>
            </tr>
            <tr>
                <td><strong>Customer Success</strong></td>
                <td>Customer satisfaction, service efficiency and retention</td>
            </tr>
            <tr>
                <td><strong>Marketing</strong></td>
                <td>Customer acquisition, campaign effectiveness and return on investment</td>
            </tr>
            <tr>
                <td><strong>Technology &amp; Data</strong></td>
                <td>Data integration, infrastructure, automation and data quality</td>
            </tr>
            <tr>
                <td><strong>Sales &amp; Partnerships</strong></td>
                <td>Merchant acquisition, commercial relationships and sales performance</td>
            </tr>
            <tr>
                <td><strong>Legal &amp; Compliance</strong></td>
                <td>Customer verification, privacy and compliance monitoring</td>
            </tr>
            <tr>
                <td><strong>Human Resources</strong></td>
                <td>Workforce planning, compensation, benefits and employee performance</td>
            </tr>
            <tr>
                <td><strong>Executive Leadership</strong></td>
                <td>Consolidated performance monitoring and strategic decision-making</td>
            </tr>
        </tbody>
    </table>
</div>

<div class="nb-callout">
    <h3>Strategic Initiative</h3>
    <strong>Data Modernization and Decision Intelligence Initiative</strong>
    <p>
        Establish an integrated analytical ecosystem that improves
        data reliability, operational visibility, predictive
        capabilities and evidence-based business decision-making
        across the organization.
    </p>
</div>

---

<!-- ======================================== -->
<!-- PROJECT OBJECTIVES                       -->
<!-- ======================================== -->

## Project Objectives

<div class="nb-grid nb-grid-3">
    <div class="nb-card">
        <h3>Integrated Data Foundation</h3>
        <p>
            Centralize relational, API-based and file-based
            data within a unified analytical environment.
        </p>
    </div>
    <div class="nb-card">
        <h3>Scalable Data Processing</h3>
        <p>
            Develop reliable data pipelines capable of
            processing and transforming growing business datasets.
        </p>
    </div>
    <div class="nb-card">
        <h3>Data Quality &amp; Consistency</h3>
        <p>
            Establish validation processes, reusable analytical
            models and consistent business metric definitions.
        </p>
    </div>
    <div class="nb-card">
        <h3>Business Intelligence</h3>
        <p>
            Apply statistical analysis and visualization
            to deliver actionable business insights.
        </p>
    </div>
    <div class="nb-card">
        <h3>Predictive Analytics</h3>
        <p>
            Develop and evaluate statistical models to
            identify potential consumer lending risks.
        </p>
    </div>
    <div class="nb-card">
        <h3>Workflow Automation</h3>
        <p>
            Automate data workflows, quality monitoring,
            operational notifications and reporting processes.
        </p>
    </div>
</div>

---

<!-- ======================================== -->
<!-- SOLUTION ARCHITECTURE                    -->
<!-- ======================================== -->

## Solution Architecture

The solution architecture positions Databricks as the central analytical lakehouse, integrating data from operational databases, REST APIs and CSV files.

The architecture connects data ingestion, transformation, analytical modelling, statistical analysis, business intelligence, predictive modelling and workflow orchestration within a unified data ecosystem.

Operational data originates from multiple source systems and progresses through successive stages of processing, validation and business transformation before becoming available for analytical consumption.

<a href="https://raw.githubusercontent.com/sandrai05/sandrai05.github.io/main/assets/nexabridge_images/NexaBridge%20End-to-End%20Data%20Ecosystem.png"
   target="_blank"
   rel="noopener noreferrer">
    <img class="nb-image"
         src="https://raw.githubusercontent.com/sandrai05/sandrai05.github.io/main/assets/nexabridge_images/NexaBridge%20End-to-End%20Data%20Ecosystem.png"
         alt="NexaBridge architecture connecting data sources, Databricks Bronze Silver and Gold layers, business intelligence, data science and workflow automation"
         loading="lazy">
</a>

<p class="nb-caption">
    Figure 1: End-to-end financial services data ecosystem.
    Click the image to view the full-size architecture.
</p>

### Medallion Architecture

The analytical lakehouse follows a Medallion Architecture, organizing data into three progressive layers according to its quality, processing stage and intended business use.

Each layer serves a distinct purpose in transforming raw operational records into reliable, business-ready information.

<div class="nb-grid nb-grid-3">
    <div class="nb-layer nb-bronze">
        <h3>Bronze Layer</h3>
        <strong>Raw Data</strong>
        <p>
            Preserves original records extracted from
            operational databases, REST APIs and files.
            This layer maintains source-level information
            for traceability and reprocessing.
        </p>
        <strong>Business Example:</strong>
        <p>
            Original payment transactions, customer
            records and loan repayment events.
        </p>
    </div>
    <div class="nb-layer nb-silver">
        <h3>Silver Layer</h3>
        <strong>Validated Data</strong>
        <p>
            Contains cleaned, standardized, deduplicated
            and validated business records with
            consistent schemas and relationships.
        </p>
        <strong>Business Example:</strong>
        <p>
            Standardized transactions with consistent
            dates, currencies and payment statuses.
        </p>
    </div>
    <div class="nb-layer nb-gold">
        <h3>Gold Layer</h3>
        <strong>Business-Ready Data</strong>
        <p>
            Contains curated analytical models, business
            metrics and datasets structured for reporting,
            statistical analysis and predictive modelling.
        </p>
        <strong>Business Example:</strong>
        <p>
            Merchant revenue metrics, customer spending
            patterns and loan delinquency features.
        </p>
    </div>
</div>

### Data Transformation

The analytics engineering workstream uses dbt Core and SQL as its transformation framework, converting validated Silver-layer records into reusable Gold-layer analytical models.

### Data Consumption

Business intelligence and data science workstreams use curated analytical datasets to investigate business performance, identify operational challenges and support predictive decision-making.

### Workflow Orchestration

n8n serves as the workflow automation framework, supporting data movement, execution monitoring, quality checks and operational notifications across the ecosystem.

---

<!-- ======================================== -->
<!-- PROJECT SCOPE                            -->
<!-- ======================================== -->

## Project Scope

NexaBridge Financial provides the organizational context for an end-to-end data ecosystem spanning payment processing, merchant services and consumer lending.

### Business Scope

The capstone focuses on three interconnected analytical domains:

<div class="nb-grid nb-grid-3">
    <div class="nb-card">
        <span class="nb-project-number">DOMAIN 01</span>
        <h3>Payment Operations &amp; Financial Performance</h3>
        <p>Transaction volumes, payment failures, processing revenue, costs and profitability.</p>
        <p><strong>Stakeholders:</strong> Operations and Finance.</p>
    </div>
    <div class="nb-card">
        <span class="nb-project-number">DOMAIN 02</span>
        <h3>Merchant Growth &amp; Commercial Performance</h3>
        <p>Merchant acquisition, merchant revenue, sales performance and marketing effectiveness.</p>
        <p><strong>Stakeholders:</strong> Sales &amp; Partnerships, Marketing and Finance.</p>
    </div>
    <div class="nb-card">
        <span class="nb-project-number">DOMAIN 03</span>
        <h3>Consumer Lending &amp; Risk Analytics</h3>
        <p>Loan portfolio performance, repayment behaviour, delinquency and predictive risk assessment.</p>
        <p><strong>Stakeholders:</strong> Risk Management and Finance.</p>
    </div>
</div>

These domains establish the business requirements for implementing integrated data pipelines, centralized analytical storage, dimensional data models, statistical investigations, business intelligence reporting, predictive modelling and workflow automation.

The selected business areas build on my professional background in banking operations, payment services, merchant support and financial information processing, while providing a practical environment for consolidating my graduate-level technical competencies.

### Technical Scope

The implementation consists of four interconnected technical projects, supported by shared automation and monitoring infrastructure.

Each project represents a distinct professional role within the organization and contributes to the development of the overall data ecosystem.

<div class="nb-grid nb-grid-auto">
    <div class="nb-card">
        <span class="nb-project-number">PROJECT 01</span>
        <h3>Data Engineering</h3>
        <p>
            Establish data ingestion pipelines, integrate
            multiple data sources and implement scalable
            data processing within the Bronze and Silver
            layers of the analytical lakehouse.
        </p>
        <p><strong>Technical Deliverables</strong></p>
        <ul>
            <li>Multi-source data ingestion pipelines</li>
            <li>Bronze and Silver Delta tables</li>
            <li>Data cleaning and validation processes</li>
            <li>Data quality checks</li>
            <li>Engineering documentation</li>
        </ul>
    </div>
    <div class="nb-card">
        <span class="nb-project-number">PROJECT 02</span>
        <h3>Analytics Engineering</h3>
        <p>
            Transform validated data into documented,
            reusable analytical models, fact tables,
            dimensions and consistent business metrics.
        </p>
        <p><strong>Technical Deliverables</strong></p>
        <ul>
            <li>dbt transformation models</li>
            <li>Fact and dimension tables</li>
            <li>Gold-layer analytical datasets</li>
            <li>Data quality and relationship tests</li>
            <li>Metric definitions and data lineage</li>
        </ul>
    </div>
    <div class="nb-card">
        <span class="nb-project-number">PROJECT 03</span>
        <h3>Business Analytics &amp; Intelligence</h3>
        <p>
            Apply exploratory data analysis, statistical
            inference, visualization and business intelligence
            to investigate organizational performance.
        </p>
        <p><strong>Technical Deliverables</strong></p>
        <ul>
            <li>Business KPI definitions</li>
            <li>Exploratory data analysis</li>
            <li>Statistical investigations</li>
            <li>Interactive Power BI dashboards</li>
            <li>Evidence-based business recommendations</li>
        </ul>
    </div>
    <div class="nb-card">
        <span class="nb-project-number">PROJECT 04</span>
        <h3>Data Science &amp; Predictive Analytics</h3>
        <p>
            Apply statistical modelling, feature engineering,
            classification and model evaluation to support
            proactive consumer lending risk management.
        </p>
        <p><strong>Technical Deliverables</strong></p>
        <ul>
            <li>Feature engineering pipeline</li>
            <li>Statistical and predictive models</li>
            <li>Model evaluation and interpretation</li>
            <li>Classification threshold analysis</li>
            <li>Consumer lending risk predictions</li>
        </ul>
    </div>
</div>

<div class="nb-callout">
    <h3>Shared Infrastructure — Automation &amp; Integration</h3>
    <p>
        Workflow orchestration, data quality monitoring,
        error handling, scheduled execution and automated
        business notifications across the four technical
        projects.
    </p>
    <p><strong>Core Components</strong></p>
    <ul>
        <li>Workflow automation using n8n</li>
        <li>Data pipeline execution monitoring</li>
        <li>Data quality alerts</li>
        <li>Automated business notifications</li>
        <li>End-to-end integration testing</li>
    </ul>
</div>

### Scope Boundaries

The broader organizational structure establishes a foundation for future analytical initiatives without extending the current implementation beyond its defined objectives. Dedicated workforce, compliance and customer support analytics, advanced fraud detection and enterprise-wide reporting are outside the current scope. Supporting information may be incorporated where needed for the three selected domains.

<a href="https://raw.githubusercontent.com/sandrai05/sandrai05.github.io/main/assets/nexabridge_images/NexaBridge%20Financial_%20Integrated%20Data%20Ecosystem.png"
   target="_blank"
   rel="noopener noreferrer">
    <img class="nb-image"
         src="https://raw.githubusercontent.com/sandrai05/sandrai05.github.io/main/assets/nexabridge_images/NexaBridge%20Financial_%20Integrated%20Data%20Ecosystem.png"
         alt="NexaBridge business context, solution architecture and interconnected project workstreams"
         loading="lazy">
</a>

<p class="nb-caption">
    Figure 2: Integrated business and technical project workstreams.
    Click the image to view the full-size illustration.
</p>

---

<!-- ======================================== -->
<!-- TECHNOLOGY STACK                         -->
<!-- ======================================== -->

## Technology Stack

The project's technology stack combines programming, statistical analysis, database management, distributed data processing, analytical modelling, business intelligence and workflow automation.

### Programming & Statistical Analysis

<div>
    <span class="nb-tag">Python</span>
    <span class="nb-tag">R</span>
    <span class="nb-tag">SQL</span>
    <span class="nb-tag">PySpark</span>
    <span class="nb-tag">Scikit-learn</span>
</div>

### Data Infrastructure & Storage

<div>
    <span class="nb-tag">PostgreSQL</span>
    <span class="nb-tag">Supabase</span>
    <span class="nb-tag">Databricks</span>
    <span class="nb-tag">Delta Lake</span>
    <span class="nb-tag">REST APIs</span>
    <span class="nb-tag">JSON</span>
    <span class="nb-tag">CSV</span>
</div>

### Data Transformation & Modelling

<div>
    <span class="nb-tag">dbt Core</span>
    <span class="nb-tag">Dimensional Modelling</span>
    <span class="nb-tag">SQL Transformations</span>
    <span class="nb-tag">Data Quality Testing</span>
</div>

### Business Intelligence & Visualization

<div>
    <span class="nb-tag">Power BI</span>
    <span class="nb-tag">Microsoft Excel</span>
    <span class="nb-tag">Power Query</span>
    <span class="nb-tag">Matplotlib</span>
    <span class="nb-tag">ggplot2</span>
</div>

### Automation & Development

<div>
    <span class="nb-tag">n8n</span>
    <span class="nb-tag">Docker</span>
    <span class="nb-tag">Git</span>
    <span class="nb-tag">GitHub</span>
    <span class="nb-tag">GitHub Pages</span>
</div>

*Individual technology implementations, integration methods and technical decisions are documented within the corresponding project sections.*

---

<!-- ======================================== -->
<!-- BUSINESS VALUE                           -->
<!-- ======================================== -->

## Business Value

The ecosystem is designed to demonstrate how different data professionals contribute to a shared organizational data strategy and how technical capabilities translate into measurable business value.

<div class="nb-grid nb-grid-auto">
    <div class="nb-card">
        <h3>Reliable Data Infrastructure</h3>
        <ul>
            <li>Centralized access to business data</li>
            <li>Reduced data fragmentation</li>
            <li>Consistent data quality standards</li>
            <li>Reusable analytical datasets</li>
        </ul>
    </div>
    <div class="nb-card">
        <h3>Improved Business Visibility</h3>
        <ul>
            <li>Consistent performance metrics</li>
            <li>Financial and operational reporting</li>
            <li>Customer behaviour insights</li>
            <li>Evidence-based decision-making</li>
        </ul>
    </div>
    <div class="nb-card">
        <h3>Proactive Risk Management</h3>
        <ul>
            <li>Loan delinquency risk assessment</li>
            <li>Early identification of risk indicators</li>
            <li>Interpretable risk predictions</li>
            <li>Data-driven intervention strategies</li>
        </ul>
    </div>
    <div class="nb-card">
        <h3>Operational Efficiency</h3>
        <ul>
            <li>Reduced manual data processing</li>
            <li>Automated pipeline monitoring</li>
            <li>Timely operational notifications</li>
            <li>Improved cross-functional collaboration</li>
        </ul>
    </div>
</div>

---

<!-- ======================================== -->
<!-- VISUAL PROJECT SUMMARY                   -->
<!-- ======================================== -->

## Integrated Project Summary

The following illustration provides a consolidated visual overview of the NexaBridge Financial data ecosystem, connecting its business context, technical architecture, technology stack and business objectives.

<div class="nb-summary">
    <a href="https://raw.githubusercontent.com/sandrai05/sandrai05.github.io/main/assets/nexabridge_images/NexaBridge%20Financial%20Data%20Ecosystem.png"
       target="_blank"
       rel="noopener noreferrer">
        <img class="nb-image"
             src="https://raw.githubusercontent.com/sandrai05/sandrai05.github.io/main/assets/nexabridge_images/NexaBridge%20Financial%20Data%20Ecosystem.png"
             alt="Integrated visual summary of the NexaBridge Financial capstone project"
             loading="lazy">
    </a>
    <p class="nb-caption">
        Figure 3: Integrated NexaBridge Financial project overview.
        Click the image to view the full-size illustration.
    </p>
</div>

---

<!-- ======================================== -->
<!-- EXPLORE THE PROJECT                      -->
<!-- ======================================== -->

## Explore the Project

The capstone is organized into interconnected sections covering the complete data project lifecycle, from business requirements and architectural design to technical implementation and evaluation.

<div class="nb-explore">
    <span class="nb-project-number">FOUNDATION</span>
    <h3><a href="./nexabridge-planning.html">Project Planning &amp; Architecture</a></h3>
    <p>
        Business requirements, stakeholder needs, system
        architecture, technology selection, data source
        inventory, data modelling and technical design.
    </p>
</div>

<div class="nb-explore">
    <span class="nb-project-number">PROJECT 01</span>
    <h3>Data Engineering</h3>
    <p>
        Operational data sources, synthetic data generation,
        database and API integration, data ingestion,
        distributed processing, Bronze and Silver layers,
        and data quality validation.
    </p>
</div>

<div class="nb-explore">
    <span class="nb-project-number">PROJECT 02</span>
    <h3>Analytics Engineering</h3>
    <p>
        Dimensional data modelling, dbt transformations,
        fact and dimension tables, Gold-layer analytical
        models, metric definitions and data quality testing.
    </p>
</div>

<div class="nb-explore">
    <span class="nb-project-number">PROJECT 03</span>
    <h3>Business Analytics &amp; Intelligence</h3>
    <p>
        Business performance analysis, exploratory data
        analysis, statistical inference, hypothesis testing,
        regression analysis, interactive dashboards and
        business recommendations.
    </p>
</div>

<div class="nb-explore">
    <span class="nb-project-number">PROJECT 04</span>
    <h3>Data Science &amp; Predictive Analytics</h3>
    <p>
        Feature engineering, statistical modelling,
        classification, model evaluation, risk scoring
        and predictive consumer lending analytics.
    </p>
</div>

<div class="nb-explore">
    <span class="nb-project-number">SHARED INFRASTRUCTURE</span>
    <h3>Automation &amp; Integration</h3>
    <p>
        Workflow orchestration, pipeline monitoring,
        error handling, operational notifications
        and end-to-end system integration.
    </p>
</div>

<div class="nb-explore">
    <span class="nb-project-number">FINAL EVALUATION</span>
    <h3>Project Completion &amp; Evaluation</h3>
    <p>
        Implementation results, technical performance,
        business findings, challenges and resolutions,
        knowledge consolidation and future improvements.
    </p>
</div>

---

<!-- ======================================== -->
<!-- ABOUT THE AUTHOR                         -->
<!-- ======================================== -->

## About the Author

**Sandra Igboanugo**

Master of Data Science and Analytics  
Data Science Specialization  
University of Calgary

This personal capstone forms part of my ongoing professional development in data science, data engineering, analytics and business decision intelligence, with an emphasis on applying academic knowledge to realistic organizational challenges.

<div class="nb-footer">
    <a href="https://sandrai05.github.io/">
        ← Return to Portfolio Homepage
    </a>
</div>
