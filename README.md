# UBL E-Invoice Parsing & Tax Computation Engine (Case Study)

## 1. Problem Context

In Türkiye, electronic invoices (e-Fatura) are represented using the UBL (Universal Business Language) standard.  
The goal of this project was to:

- Parse raw UBL XML invoices
- Map them into a clean, relational domain model
- Compute multiple tax and refund reports from the same data
- Generate accounting-friendly tables and summaries for accountants and advisors

This repository documents the architecture and approach I used to design and implement that system.

*(Note: The full production implementation is private due to commercial reasons.  
This repo focuses on the design, domain modeling, and processing patterns.)*

---

## 2. UBL → Domain Model Mapping

### 2.1 UBL Structures

High-level UBL XML concepts used:

- Supplier / Customer
- Invoice Header
- Invoice Line Items
- Tax Subtotals
- MonETary Totals
- Additional Document References, etc.

### 2.2 Domain Model

I designed a layered domain model that mirrors the UBL structure but is optimized for querying and reporting:

- `Party` (supplier, customer)
- `Invoice`
- `InvoiceLine`
- `TaxDetail`
- `TaxSummary`
- `MonetaryTotal`
- Supporting reference tables (currencies, tax codes, etc.)

The key design goals were:

- Make reporting and aggregation straightforward
- Preserve original UBL structure for traceability
- Allow future use cases (e.g., invoice reconstruction, audit trails)

---

## 3. Data Pipeline

The pipeline for one invoice:

1. **Input** – raw UBL XML (uploaded or collected from provider)
2. **Parsing** – XML parsing into an intermediate object representation
3. **Mapping** – intermediate objects → normalized domain entities
4. **Persistence** – relational database storage (PostgreSQL)
5. **Computation** – rule-based tax and refund calculations
6. **Reporting** – generating multiple accounting / tax reports from the same data

This architecture was implemented so that adding a new report type is just:
- A new query layer + business rule set over the existing domain model.

---

## 4. Tax & Refund Computation

The system computes multiple tax-related views from the same invoice data, such as:

- Tax base and tax amounts per rate
- Refund-eligible totals
- Aggregated monthly/quarterly views
- Per-customer or per-supplier summaries

The logic is:

- Rule-based (not hardcoded to one case)
- Transparent (traceable from computed value back to source lines)
- Deterministic (same input → same output)

---

## 5. Reporting Layer

I implemented several report generators (11 in the production system), including:

- Detailed line-level reports for accountants
- Summary tax views for refund applications
- Aggregated views by tax code, date range, and counterparty

Reports were produced as:

- Tabular structures ready for HTML / Excel / PDF
- API responses for integration with other systems

---

## 6. Technology Stack

- Backend: Python / Django
- Parsing: XML → Python objects
- Storage: PostgreSQL
- Business Logic: Pure Python services layered on top of the domain model
- Reporting: Query + transformation services

---

## 7. My Role

I was responsible for:

- Reverse-engineering UBL XML structures and constraints
- Designing the complete domain model
- Implementing the XML → model mapping
- Writing the computation logic for tax/refund rules
- Implementing the report generators and data aggregation logic

In other words: from raw UBL XML to accountant-ready reports.

---

## 8. Notes on Code Availability

The full production codebase is part of a commercial product and lives in a private repository.

For serious collaborations or interviews, I can:

- Walk through the architecture in more detail
- Share isolated, anonymized code snippets
- Rebuild a simplified example of the pipeline using public sample UBL XML files
